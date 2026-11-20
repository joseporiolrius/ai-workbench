# S10 starter increment — `starter-s10-v1.5.3`

**Ref:** `starter-s10-v1.5.3` (annotated tag, descendant of `starter-s10-v1.5.0` and of
`starter-s09-v1.4.1`). Immutable: fixes ship as a new tag, never by moving an existing one.
`starter-s10-v1.5.0`, `starter-s10-v1.5.1` and `starter-s10-v1.5.2` stay published (v1.5.1 is
v1.5.2 without the `grep '^# TYPE'` line of runbook step 6; v1.5.3 is v1.5.2 with the four
corrections below).

## Import

```bash
git fetch upstream --tags
git merge starter-s10-v1.5.3 -m "chore: import S10 starter"
git push origin main
```

An ordinary merge of monitoring files. Your `my-values.yaml`, `.github/workflows/deploy.yml`,
`JOURNAL.md`, `evidence/**`, `infra/`, chart, Compose and `pi-config/` are untouched. If you had
already edited `workbenchProbe.url` in `monitoring/prometheus-values.yaml`, Git may report a
conflict on that line: keep your own `https://wb.aNNN.dbai24.i40sys.com/` URL.

## What changed since `starter-s10-v1.5.0` (guides only)

No values file, chart, script, lock file or `course-artifacts.yaml` change: the installed software
is the same. A copy that already has v1.5.0, v1.5.1 or v1.5.2 takes v1.5.3 as an ordinary merge.

New in v1.5.3, from the lab as it runs on the course machine:

- **The Qdrant port-forward does not end with its pod.** Runbook step 6 now stops the old forward
  with `kill %1` before the new one; without it the new forward answers `address already in use`
  and the seed answers `Qdrant unreachable` (step 8 names the error).
- **The `curl` loop moves no panel** (60 short requests in about 5 s; pi-web-ui CPU stays flat).
  The LOAD FEST table says so.
- **Grafana 13.2 click path** in `DASHBOARD_HANDOUT.md`: New dashboard → Add → Panel → Configure
  visualization → Code → Run queries → Time series → Title → unit → Back; Refresh for two
  queries; Edit visualization in the side bar.
- **Three memory series for each pod** without `container!=""` (the container, the pod total and
  the pause container), in `DASHBOARD_HANDOUT.md` and `METRICS.md`.

Earlier, in v1.5.1 and v1.5.2:

- **History:** v1.5.1 contains `starter-s09-v1.4.1` (`SECURITY.md`, the corrected S9 notes).
- **Front-door codes** in `monitoring/README.md`: with the application at 0 replicas Traefik
  answers `503 no available server`; `404` is a missing route (the basic-auth Secret); `401` is
  the password.
- **The captured log** `/tmp/app.log` ends with the old pod's `shutting down…` line; the follow
  ends by itself.
- **`echo` after the hidden `read -rsp`**, so the next prompt starts on its own line.
- **Grafana password:** one command sends it from the Secret to the clipboard of the laptop
  (`pbcopy`, `clip`, `xclip`); it is never printed.
- **One form for each step:** Grafana before Prometheus; the Qdrant port-forward with `&` and
  `head -20`, then `grep '^# TYPE'` for every name with its type; Prometheus on port 9090 in step 7.
- **Menu names** of the installed versions: Prometheus **Status → Target health**; Grafana
  **Export → Export as code → Download file**.
- **LOAD FEST:** the `curl` loop does not move the probe; the real chat is one chat turn.

## What changed in `starter-s10-v1.5.0` (since `starter-s10-v1.4.0`)

- **Plain commands instead of helper scripts.** `scripts/install-monitoring.sh`,
  `scripts/loadgen.sh` and `scripts/set-workbench-credentials.sh` are removed. The runbook now
  shows every step as a visible command, one per line: `kubectl create secret` for the probe
  credentials, three `helm install` commands (`helm upgrade` to repeat, recover or change values),
  a `curl` loop for UI load, and `kubectl create secret ... --dry-run=client -o yaml | kubectl
  apply -f -` for password rotation.
- **Image pins are inline** in `monitoring/prometheus-values.yaml`, `blackbox-values.yaml` and
  `grafana-values.yaml` (same `ghcr.io/oriolrius` mirrors, same tags and digests as before), so a
  plain `helm install --values` installs exactly the course images. Do not change those lines.
- **`workbenchProbe.url`** defaults to the placeholder `https://wb.aNNN.dbai24.i40sys.com/`: you
  replace `aNNN` with your id before installing.
- **Grafana memory limit 768Mi** (was 384Mi, which was OOMKilled by the full dashboard).
- **Qdrant metrics:** METRICS.md documents the histogram `rest_responses_duration_seconds`
  (p95 with `histogram_quantile`) next to the average gauge, and explains that the
  `rest_responses_*` families exist only after the first counted request and vanish on every
  Qdrant restart.
- **Seed position:** `qdrant-load.py --seed` now runs at the end of block A, after the Qdrant
  annotations (applied with the one-writer upgrade: scale Qdrant to 0, wait, `helm upgrade`) and
  the Targets check. The LOAD FEST runs only `--queries`.
- **UI load over HTTPS only**, reusing the `WB_USER`/`WB_PASSWORD` shell variables, so the
  password never lands in shell history.
- **Student budget path:** you create the $25 / 80 % ACTUAL Budget in the AWS web console and read
  your month-to-date cost in Cost Explorer, then with `aws ce get-cost-and-usage`. Evidence is
  `evidence/s10/04-budget.png`.
- **Dashboard handout:** five panels with exact queries and units, two "why" questions, the
  homework node panel and the evidence file names.

## Provided (instructor-owned)

| Path | What |
|---|---|
| `monitoring/prometheus-values.yaml` | Prometheus (7d, 8Gi PVC, 15s scrape, node-exporter, kube-state-metrics, cAdvisor), the `workbench-probe` job, certificate scrape job and the **`WorkbenchDown`** rule (`probe_success == 0` for 2m, severity `page`; no Alertmanager); inline image pins |
| `monitoring/blackbox-values.yaml` | module `workbench_authenticated` (HTTPS, verified certificate, basic-auth **file paths** only); inline image pin |
| `monitoring/grafana-values.yaml` | Grafana, datasource `prometheus-server.monitoring.svc.cluster.local`, 1Gi PVC, ClusterIP only, 768Mi limit; inline image pin |
| `scripts/qdrant-load.py` + `monitoring/pyproject.toml` + `monitoring/uv.lock` | synthetic `monitoring_demo` workload (`--seed`, `--queries N`, `--cleanup`; no embeddings, no key) |
| `monitoring/README.md` | the lab runbook, in lab order |
| `monitoring/METRICS.md`, `DASHBOARD_HANDOUT.md`, `COST.md`, `DNS_TLS.md` | metric handout, dashboard recipes and evidence, cost and Budget, HTTPS diagnostics |
| `scripts/monitoring-inventory.py` | instructor gate: inline pins match `course-artifacts.yaml`, every rendered image is an approved mirror |
| `course-artifacts.yaml` | the `monitoring:` section + chart/image records |

Charts: prometheus-community/prometheus 29.33.0, prometheus-community/prometheus-blackbox-exporter
11.18.0, grafana-community/grafana 13.2.5; six `ghcr.io/oriolrius` mirrors fixed by tag and
digest; workbench chart 0.3.0 from S9 (Qdrant v1.15.5).

## You author in S10 (never shipped)

- The Qdrant scrape annotations in **your** `my-values.yaml` (`qdrant.podAnnotations`).
- Your probe URL in `monitoring/prometheus-values.yaml`.
- Your dashboard, exported to `monitoring/dashboards/workbench.json`, and the node-saturation panel.
- Evidence under `evidence/s10/` (exact names in `monitoring/DASHBOARD_HANDOUT.md`) and your journal.
- Optional: the public-Grafana route values (`monitoring/README.md`, optional extension).
