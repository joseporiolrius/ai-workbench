# S10 monitoring — runbook

Three **independent** Helm releases in namespace `monitoring` watch your S9 workbench
(`workbench` namespace: pi-web-ui + Qdrant behind Traefik basic-auth and HTTPS):

| Release | Chart and version | What it does |
|---|---|---|
| `prometheus` | prometheus-community/prometheus **29.33.0** (Prometheus v3.14.0) | scrapes kubelet/cAdvisor, node-exporter, kube-state-metrics, annotated pods (Qdrant) and the `workbench-probe` job; holds the `WorkbenchDown` rule; 7d retention on an 8Gi PVC |
| `blackbox` | prometheus-community/prometheus-blackbox-exporter **11.18.0** (v0.28.0) | module `workbench_authenticated`: calls your HTTPS workbench URL **through Traefik with the basic-auth user** |
| `grafana` | grafana-community/grafana **13.2.5** (Grafana 13.2.2) | dashboards; datasource `http://prometheus-server.monitoring.svc.cluster.local`; 1Gi PVC; 768Mi memory limit |

Not installed, on purpose: Prometheus Operator / `ServiceMonitor` CRDs, Alertmanager (no
notification routing), Pushgateway, Loki. `kube-prometheus-stack` is **not** used.

Every image is written inside the three values files as a `ghcr.io/oriolrius/*` mirror fixed by
tag **and** digest. Do not change those lines: they are why every student runs the same software.

Related handouts: [METRICS.md](METRICS.md) (every metric and how to debug an empty panel),
[DASHBOARD_HANDOUT.md](DASHBOARD_HANDOUT.md) (the panels you build), [COST.md](COST.md) (gateway
spend, AWS cost, Budget), [DNS_TLS.md](DNS_TLS.md) (HTTPS and certificate diagnostics).

Run everything on the VM, from the root of your ai-workbench repository, unless a step says
**laptop**. Grafana and Prometheus each need their own terminal: their port-forward runs in the
foreground until you press Ctrl+C. The Qdrant port-forward runs in the background of your work
terminal (`&`).

---

## Block A — install, connect, discover

### 1. Probe credentials (first)

The probe logs in with the **same** user as your S9 ingress. Create the namespace and the probe
Secret. `read -s` keeps the password off the screen and out of your shell history. The hidden
input prints no line break, so the plain `echo` after it only starts a new line:

```bash
kubectl create namespace monitoring
read -rp "Workbench username: " WB_USER
read -rsp "Workbench password: " WB_PASSWORD
echo
kubectl -n monitoring create secret generic workbench-probe-auth --from-literal=username="$WB_USER" --from-literal=password="$WB_PASSWORD"
```

| Secret | Keys | Read by |
|---|---|---|
| `workbench/workbench-basic-auth` (from S9) | `users` (bcrypt htpasswd) | Traefik |
| `monitoring/workbench-probe-auth` | `username`, `password` | blackbox, mounted read-only at `/etc/blackbox/auth/` |

`monitoring/blackbox-values.yaml` contains **file paths only** (`username_file`/`password_file`),
never the values. Keep `WB_USER`/`WB_PASSWORD` in this shell: the UI load in the LOAD FEST
reuses them.

### 2. Tell Prometheus your workbench URL

```bash
nano monitoring/prometheus-values.yaml      # workbenchProbe.url: your https://wb.aNNN.dbai24.i40sys.com/
```

Replace `aNNN` with your own id (the host of your S9 Ingress). It must be `https://`: the probe
never sends your password over plain HTTP. The URL is not a secret; you may commit this change.

### 3. Install the three releases

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo update
helm install prometheus prometheus-community/prometheus --version 29.33.0 --namespace monitoring --values monitoring/prometheus-values.yaml --wait --timeout 5m
helm install blackbox prometheus-community/prometheus-blackbox-exporter --version 11.18.0 --namespace monitoring --values monitoring/blackbox-values.yaml --wait --timeout 5m
helm install grafana grafana-community/grafana --version 13.2.5 --namespace monitoring --values monitoring/grafana-values.yaml --wait --timeout 5m
```

`--wait` makes Helm fail if a pod does not become ready within the timeout.

- **Repeat, recover or change a value**: run the same command with `helm upgrade` instead of
  `helm install`. A `failed` release becomes a new `deployed` revision; nothing needs deleting.
  A slow first image pull may need `--timeout 10m`.
- Forgot the probe URL? Prometheus refuses to render
  (`workbenchProbe.url is required`) only if the line is empty; a URL still containing `aNNN`
  installs but the probe reports 0. Fix the file and run the `helm upgrade` form.

### 4. Verify

```bash
helm -n monitoring list
kubectl -n monitoring get pods
```

Expected: `prometheus`, `blackbox`, `grafana` all `deployed`; five pods `Running`
(prometheus-server, kube-state-metrics, node-exporter, blackbox, grafana).

### 5. Grafana — private access

```bash
kubectl -n monitoring port-forward svc/grafana 3000:80
```

On the **laptop**:

```bash
ssh -i dbai.pem -L 3000:localhost:3000 ubuntu@<IP>
```

Browse `http://localhost:3000`, user `admin`. The chart generates the password into Secret
`monitoring/grafana` and keeps it across upgrades. Send it straight to the clipboard of your
**laptop**: it is never on the screen, in a file you commit, in a screenshot or in your journal.
The machine reads and decodes the Secret; the laptop pipes the answer into its clipboard tool.
Use the line of your system:

```bash
ssh -i dbai.pem ubuntu@<IP> "kubectl -n monitoring get secret grafana -o jsonpath='{.data.admin-password}' | base64 -d" | pbcopy                      # macOS
ssh -i dbai.pem ubuntu@<IP> "kubectl -n monitoring get secret grafana -o jsonpath='{.data.admin-password}' | base64 -d" | clip                        # Windows
ssh -i dbai.pem ubuntu@<IP> "kubectl -n monitoring get secret grafana -o jsonpath='{.data.admin-password}' | base64 -d" | xclip -selection clipboard  # Linux
```

Paste it in the login form, and save it in your password manager.

The Service is `ClusterIP`: there is no public Grafana port. Do not paste `helm get manifest
grafana` or Secret YAML into evidence: both contain the password (base64 is not encryption).

### 6. Look at Qdrant's own metrics, then let Prometheus find them

Qdrant serves Prometheus metrics natively on port **6333, path `/metrics`**. Look first:

```bash
kubectl -n workbench port-forward svc/workbench-qdrant 6333:6333 &
curl -s localhost:6333/metrics | head -20
curl -s localhost:6333/metrics | grep '^# TYPE'
```

The `&` keeps the port-forward running in the background of this terminal (`jobs` lists it,
`kill %1` stops it). The first 20 lines show the format: each metric has a `# HELP` line, a
`# TYPE` line and a value. The `grep` keeps only the type lines: every metric name with its type.
You see `collections_vector_total` and the other gauges. The `rest_responses_*` families are
**not there yet**: Qdrant only creates them after the first counted request to a collection
(step 8 takes care of that).

Now tell Prometheus to scrape the pod. In **your** `my-values.yaml`:

```yaml
qdrant:
  podAnnotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "6333"
    prometheus.io/path: "/metrics"
```

Apply it with the **one-writer upgrade**:

```bash
kubectl -n workbench scale deploy/workbench-qdrant --replicas=0
kubectl -n workbench wait --for=delete pod -l app=workbench-qdrant --timeout=90s
helm upgrade workbench ./charts/ai-workbench -n workbench -f my-values.yaml --wait --timeout=180s
kubectl -n workbench rollout status deploy/workbench-qdrant
```

Why not a plain `helm upgrade`? Changing pod annotations changes the pod template, so Kubernetes
rolls the Deployment: by default it starts the **new** Qdrant pod before stopping the old one.
Both would open the same volume, and only **one** Qdrant process may open a populated volume.
Scaling to 0 first and waiting until the old pod is gone guarantees one writer at a time.
Your data is on the PVC, not in the pod, so it survives; `helm upgrade` brings the replica back
to 1.

The port-forward from above does **not** end with the old pod. It keeps port 6333 and points at a
pod that is gone. Stop it, then start a new one:

```bash
kill %1
kubectl -n workbench port-forward svc/workbench-qdrant 6333:6333 &
```

Press Enter one more time: the shell says `Terminated` for job 1, and `jobs` lists only the new
forward. Without the `kill`, the second forward answers `Unable to listen on port 6333 … address
already in use` and exits, and the seed of step 8 fails with `Qdrant unreachable`. If `kill %1`
answers `no such job`, the old forward has ended already: start the new one.

### 7. Targets

Open Prometheus privately, the same way as Grafana, on port 9090. On the VM, in its own terminal:

```bash
kubectl -n monitoring port-forward svc/prometheus-server 9090:80
```

On the **laptop**:

```bash
ssh -i dbai.pem -L 9090:localhost:9090 ubuntu@<IP>
```

Browse `http://localhost:9090` → **Status → Target health** (the page that Prometheus 2 called
"Targets"): the `workbench-probe` job and the Qdrant pod (job `kubernetes-pods`) are **UP**
(Qdrant appears within about 30 s). On the **Query** page, `probe_success{job="workbench-probe"}`
is `1`. Take `evidence/s10/01-targets-up.png`.

Symptoms of a broken annotation (the app keeps answering: `/healthz` 200 in both cases):

| Fault | Target health page |
|---|---|
| port changed to `6334` (Qdrant's gRPC port) | Qdrant target **DOWN**, `net/http: HTTP/1.x transport connection broken` |
| annotation removed | Qdrant target **absent**; the dashboard goes flat |

> **Image note.** The course uses Qdrant **v1.15.5**. v1.15.0 (the S4–S8 Compose image) panics
> on `GET /metrics` while its store is empty, so the target would show DOWN with `EOF`. Fixed
> upstream in 1.15.1; same storage format, so the PVC data is kept.

### 8. Seed the demo collection (end of block A)

With the new Qdrant port-forward of step 6 running (`jobs` lists it):

```bash
uv run --project monitoring --locked python scripts/qdrant-load.py --seed
```

`ERROR: Qdrant unreachable` means that no forward points at the running pod: do the `kill %1` and
the port-forward line of step 6 again, then run the seed again.

It (re)creates **only** the collection `monitoring_demo` (500 deterministic 4-d points, seed 1010)
and touches nothing else. Two effects: points stored rises, and the first counted requests make
Qdrant create its `rest_responses_*` families, so the dashboard queries have something to find.
Those families are lost on **every** Qdrant restart (including the one-writer upgrade above);
that is why the seed runs last. If Qdrant restarts later, run `--seed` again.

---

## Block B — dashboard, load, alert, logs, cost

### 9. Build the dashboard

Follow [DASHBOARD_HANDOUT.md](DASHBOARD_HANDOUT.md): five panels, units, and two "why" questions.
Check every metric name against [METRICS.md](METRICS.md) and your own `/metrics`.

### 10. LOAD FEST: make each signal explainable

Three kinds of traffic reach three different places. One of them moves no panel, and that is an
answer too. Run them one at a time and label which one
moved each panel (`evidence/s10/02-dashboard-under-load.png`).

**Synthetic Qdrant** (Qdrant port-forward running):

```bash
uv run --project monitoring --locked python scripts/qdrant-load.py --queries 120
```

**UI HTTP** (HTTPS only; reuses `WB_USER`/`WB_PASSWORD` from step 1, so nothing lands in your
shell history; replace `aNNN`):

```bash
for i in $(seq 60); do curl -s -o /dev/null -w "%{http_code}\n" -u "$WB_USER:$WB_PASSWORD" https://wb.aNNN.dbai24.i40sys.com/; done | sort | uniq -c
```

Expect `60 200`. A `401` means wrong credentials; a `503` means that the application has no
running pod; a `404` means that the route is gone (step 12).

**Real chat**: send one chat turn in the workbench UI.

| Workload | Goes through | Moves | Does NOT move |
|---|---|---|---|
| `qdrant-load.py --queries 120` | Qdrant REST only (240 calls) | Qdrant requests/min, Qdrant response time, Qdrant CPU | points stored (read-only), pi-web-ui CPU, probe, gateway spend |
| `curl` loop | Traefik HTTPS + basic-auth → pi-web-ui `GET /` | no panel: 60 short requests end in about 5 s, too light for the 5-minute CPU rate (measured: pi-web-ui stayed at about 0.003 cores) | pi-web-ui CPU, Qdrant panels (0 Qdrant calls), the probe (it times its own request, one every 15 s), gateway spend (0 chat, 0 tokens) |
| real chat | pi-web-ui → **professor's central gateway** | your key's spend on the gateway (projected by the professor) | Qdrant before S12 (no retrieval yet); nothing in your Prometheus shows tokens |

`qdrant-load.py` snapshots every other collection and alias (e.g. S12's `study_guides`) before
and after and fails if any changed. Unreachable Qdrant → exit 3 with a port-forward hint; missing
demo collection → exit 1 (run `--seed`). `--cleanup` deletes only `monitoring_demo`.

### 11. The alert: `WorkbenchDown`

```yaml
alert: WorkbenchDown
expr: probe_success{job="workbench-probe"} == 0
for: 2m
labels: { severity: page }
```

**No notification route exists** (no Alertmanager). `severity: page` is only a label: the alert
becomes `pending` and then `firing` on Prometheus's **Alerts** page and pages nobody.

Start following the app's log **before** you break it (the `&` keeps it running in the background):

```bash
kubectl -n workbench logs deploy/workbench-pi-web-ui -f --timestamps > /tmp/app.log &
kubectl -n workbench scale deploy/workbench-pi-web-ui --replicas=0
```

What happens (15 s scrape and evaluation):

- ~15 s: `probe_success` 1 → 0 (Traefik answers `503 no available server`: the route exists, no
  pod is behind it); `up{job="workbench-probe"}` stays 1.
- next evaluation: `WorkbenchDown` **pending**.
- 2 minutes later: **firing**. Take `evidence/s10/03-workbench-down-firing.png`.

Restore:

```bash
kubectl -n workbench scale deploy/workbench-pi-web-ui --replicas=1
```

~25 s later `probe_success` is back to 1 and the alert goes inactive at the next evaluation.

- An outage shorter than 2 minutes goes `pending` and back to `inactive`; it never fires.
- `up{job="workbench-probe"}` = 1 only proves Prometheus reached the blackbox exporter. The
  application verdict is `probe_success`. A 401 (wrong or rotated probe credential) is also 0.

**Why did the probe fail?** Ask blackbox directly (replace `aNNN`):

```bash
kubectl -n monitoring port-forward svc/blackbox-prometheus-blackbox-exporter 9115:9115
```

```bash
curl -s "localhost:9115/probe?module=workbench_authenticated&debug=true&target=https://wb.aNNN.dbai24.i40sys.com/" | grep -E 'status_code|probe_success '
```

`status_code=401` → credential mismatch (see Rotation); `503` → no running pod behind the route;
`404` → the route itself is gone (for example a missing basic-auth Secret, step 12).

### 12. Logs

```bash
cat /tmp/app.log
kubectl -n workbench logs deploy/workbench-pi-web-ui --since=10m
kubectl -n workbench logs deploy/workbench-pi-web-ui -f
kubectl -n workbench logs deploy/workbench-pi-web-ui --previous
kubectl -n kube-system logs deploy/traefik --since=5m
```

- `/tmp/app.log` ends with the old pod's `shutting down…` line. The follow reads **one** pod and
  ends by itself when that pod is gone: there is nothing to stop, and the file does not get the
  lines of the new pod (its startup banner `bind : 0.0.0.0:8787` is in `--since=10m`). While
  scaled to 0, `kubectl logs deploy/…` has **no pod to read**: that is why the follow started
  first.
- `--previous` shows the log of the container's previous run (after a crash/restart); it errors
  if the container never restarted.
- Traefik is the front door. While the app was at 0 replicas, Traefik answered
  `503 no available server` (the probe's `probe_http_status_code` reads 503): the request reached
  Traefik, which had nowhere to send it, and Traefik writes no log line for it. Traefik writes an error to its own log
  (`kubectl -n kube-system logs deploy/traefik --since=5m`) when its configuration breaks, e.g.
  `Error while reading basic auth middleware … secret 'workbench/workbench-basic-auth' not found`;
  then the route is dropped and users get `404`. Keep the three codes apart: `401` the password,
  `503` no pod behind the route, `404` no route.

### 13. Cost

Read [COST.md](COST.md): your gateway spend (projected by the professor), a $25 Budget with an
80 % ACTUAL alert, and your month-to-date AWS cost in Cost Explorer. Take
`evidence/s10/04-budget.png`. An alert is not a brake: stop the VM when you finish.

### 14. Homework

See [DASHBOARD_HANDOUT.md](DASHBOARD_HANDOUT.md): the node saturation panel
(`evidence/s10/05-node-panel.png`) and the dashboard export `monitoring/dashboards/workbench.json`.

---

## Rotation: change the workbench password

Ingress and probe must change **together**. Recreate both Secrets in place
(`--dry-run=client -o yaml | kubectl apply -f -` turns "create" into "create or replace"):

```bash
read -rp "Workbench username: " WB_USER
read -rsp "New workbench password: " WB_PASSWORD
echo
umask 077
auth_dir=$(mktemp -d)
htpasswd -ciB "$auth_dir/users" "$WB_USER" <<< "$WB_PASSWORD"
kubectl -n workbench create secret generic workbench-basic-auth --from-file=users="$auth_dir/users" --dry-run=client -o yaml | kubectl apply -f -
rm -rf "$auth_dir"
kubectl -n monitoring create secret generic workbench-probe-auth --from-literal=username="$WB_USER" --from-literal=password="$WB_PASSWORD" --dry-run=client -o yaml | kubectl apply -f -
```

This is the S9 htpasswd procedure (`-B` = bcrypt; `-i` reads the password from standard input
instead of prompting). Traefik switches immediately. The probe follows when the kubelet refreshes
the mounted Secret (about 60 s, during which `probe_success` is 0: the probe still sends the old
password and gets a 401). Then the old password returns 401 and the new one 200.

## Optional extension: Grafana behind authenticated HTTPS

Grafana stays private by default, including for homework and assessment. Attempt public exposure
only after the instructor allocates a separate hostname and an already-issued matching TLS Secret.
The workbench certificate covers only its own hostname; this extension must not trigger another
certificate issuance as an experiment.

Write your own `monitoring/grafana-route-values.yaml` that layers on `grafana-values.yaml`
(Ingress with `ingressClassName: traefik`, the `websecure` entrypoint, the approved hostname and
TLS Secret; a Traefik basic-auth `Middleware` through the chart's `extraObjects`). A Middleware
can only read a Secret **in its own namespace**, so create a copy of your htpasswd there (same
`umask`/`mktemp`/`htpasswd` lines as in Rotation):

```bash
kubectl -n monitoring create secret generic grafana-basic-auth --from-file=users="$auth_dir/users" --dry-run=client -o yaml | kubectl apply -f -
helm upgrade grafana grafana-community/grafana --version 13.2.5 --namespace monitoring --values monitoring/grafana-values.yaml --values monitoring/grafana-route-values.yaml --wait --timeout 5m
```

Grafana has its own login: make Traefik strip the Basic header after checking it (`removeHeader`).
Prove it: no or wrong basic-auth → 401; with it → Grafana login page; dashboard and datasource
work with every port-forward stopped. Rollback = the same `helm upgrade` without the second
`--values`. Do not add images or change the pins in your route file.

---

## Maintaining the pins (instructor)

The pins live in two places that must agree: inline in `monitoring/*-values.yaml` (what students
install) and in `course-artifacts.yaml` (`image_overrides` records the value key path of each pin).
`python3 scripts/monitoring-inventory.py check` is the gate: it compares every recorded key path
with the values file, pulls each chart at its pinned version (cached under
`~/.cache/ai-workbench/charts/`, `.tgz` sha256 verified), renders it with the committed values
only, and checks **every** container and init container (subcharts included). An unpinned or
unapproved image, a drifted inline pin or a re-enabled optional workload (Alertmanager,
Pushgateway, Grafana sidecar/init images …) fails.

1. Pick new chart versions; `helm pull` them and record `chart_version` + `chart_digest`.
2. Run `check` to list every rendered image. Mirror each one with
   `docker buildx imagetools create --tag ghcr.io/oriolrius/<name>:<tag> <upstream>`
   (digest-identical), make the GHCR package **public**, and record `image_ref`, `digest`,
   `upstream_*`, `platforms`.
3. Write the same tag/digest inline in the values files (Grafana: `image.sha` **without** the
   `sha256:` prefix; kube-state-metrics: `image.sha` **with** it). Update the chart version in the
   values-file headers and in this runbook. Re-run `check` until PASS; keep optional workloads
   disabled rather than mirroring them.
4. Requalify on a clean operations-profile cluster: the three installs above,
   `python3 scripts/monitoring-inventory.py evidence` (pulled digests == pins), probe 1→0→1,
   alert drill, Grafana with the full dashboard under load inside its memory limit, node memory
   below ≈80 % of 8 GiB.
