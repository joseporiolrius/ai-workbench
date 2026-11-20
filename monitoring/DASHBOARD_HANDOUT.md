# S10 dashboard handout — you build it

You build the **Workbench** dashboard yourself in Grafana. This handout gives the recipes and the
checks, not a finished dashboard. Confirm every metric name in [METRICS.md](./METRICS.md)
against your own `/metrics` first.

Before you start: Qdrant is annotated, its target is UP, and you ran
`qdrant-load.py --seed` (README, block A). Without the seed, panels 2 and 3 show "No data".

## Panels (one bingo square each)

Click path in the installed Grafana (13.2), first panel: **Dashboards → New → New dashboard**. In
the pane **Add**, click **Panel**, then **Configure visualization**. The data source `Prometheus`
is selected already. Then, for each panel:

1. Switch the query editor from **Builder** to **Code** and type the query.
2. Click **Run queries**.
3. Take the suggestion **Time series**.
4. Type the **Title**.
5. Type `unit` in **Search options**, and select the unit of the table (**Standard options → Unit**).
6. Click **Back**: you are on the dashboard again.

For the next panel: **Add → Panel → Configure visualization**. On a full dashboard the new panel is
under the visible part: the side bar has the button **Edit visualization** for it. In a panel with
two queries, **Add query** makes the second row; each row has its own **Run queries** button, and
**Refresh** at the top runs both. Older Grafana versions name these steps **Add visualization**
and **Apply**.

| # | Title | Query | Unit | Signal |
|---|---|---|---|---|
| 1 | Points stored in Qdrant | `sum(collections_vector_total)` | short | gauge, read it raw. RAG health, **not** a golden signal |
| 2 | Qdrant requests/min | `sum(rate(rest_responses_total[5m])) * 60` | short | Traffic |
| 3 | Qdrant response time | `max by (endpoint) (rest_responses_avg_duration_seconds)` | seconds (s) | Latency, white-box |
| 4 | Pod CPU / memory | CPU: `sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="workbench", container!=""}[5m]))` — memory: `sum by (pod) (container_memory_working_set_bytes{namespace="workbench", container!=""})` | CPU: short (cores) — memory: bytes(IEC) | Saturation |
| 5 | Workbench up + probe latency | `probe_success{job="workbench-probe"}` and `probe_duration_seconds{job="workbench-probe"}` | short (0/1) — seconds (s) | Errors + Latency, black-box |

Notes:

- **Panel 3** is a **gauge** (Qdrant's own running average): never wrap it in `rate()`.
  Optional second query, the real 95th percentile from Qdrant's histogram:
  `histogram_quantile(0.95, sum(rate(rest_responses_duration_seconds_bucket[5m])) by (le))`.
- **Panel 4**: put CPU and memory in two panels, or one panel with two queries and an override
  for the second unit.
- **Panel 5**: two queries in one panel (or two panels). `probe_success` 1 = an authenticated
  HTTPS request through Traefik got a 2xx.

Save the dashboard: **Save**, name **Workbench**, **Save**. To change it later: **Edit**, your
changes, **Save**, **Exit edit**.

Add certificate days-remaining and readiness panels using the queries in
[DNS_TLS.md](DNS_TLS.md). A healthy HTTPS probe validates the assigned hostname,
certificate chain and basic-auth; `up` alone is only exporter availability.

## Two "why" questions (answer them in your journal)

1. **Panel 4:** run `container_memory_working_set_bytes{namespace="workbench"}` **without**
   `container!=""`. You get **three** series for each pod. Why do two of them have an empty
   `container` label, and what would happen to your `sum by (pod)` if you kept them? (Hint:
   cAdvisor also reports the whole pod's cgroup, an aggregate of its containers, and the small
   pause container that holds the network of the pod.)
2. **Panel 3:** `max by (endpoint)` shows one line per REST endpoint. After the seed the legend
   has only `points` and `points/count`; a third line shows up with the LOAD FEST.
   **Which endpoint** carries the queries, and which one would you put on an alert? Why does a
   collection-listing endpoint tell you little about your users?

## Checks before you call a panel done

- It shows data (not "No data") over the last 15 minutes.
- Counters are inside `rate()`/`increase()`; the average-duration **gauge** is not.
- Each panel has the unit from the table.
- You can say which workload moves it, or that none does (see the LOAD FEST table in
  [README.md](./README.md)): `qdrant-load.py --queries 120` moves the Qdrant panels; the `curl`
  loop and a real chat move no panel.

## Evidence (commit exactly these paths)

| File | Shows |
|---|---|
| `evidence/s10/01-targets-up.png` | Prometheus **Status → Target health**: the Qdrant pod and `workbench-probe` UP |
| `evidence/s10/02-dashboard-under-load.png` | your dashboard during the LOAD FEST, each panel labeled with the workload that moved it |
| `evidence/s10/03-workbench-down-firing.png` | `WorkbenchDown` firing on the Alerts page |
| `evidence/s10/04-budget.png` | your $25 monthly Budget with the 80 % ACTUAL alert (see [COST.md](./COST.md)) |
| `evidence/s10/05-node-panel.png` | homework: the node saturation panel |
| `monitoring/dashboards/workbench.json` | homework: your exported dashboard |
| `JOURNAL.md` | S10 entry: the two "why" answers, AI mistakes caught and how you verified, your gateway spend + timestamp, your month-to-date AWS cost |

No passwords, tokens or keys in any screenshot or file.

## Homework

1. Add a **node saturation** panel next to the per-pod one, both with unit **percent (0.0-1.0)**
   (`percentunit`):
   - node CPU used: `1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))`
   - node memory available: `node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes`

   The CPU metric is a counter: it needs `rate()`. The two memory metrics are gauges: no `rate()`.

   Compare node headroom with the pods' usage. Screenshot: `evidence/s10/05-node-panel.png`.
2. **Export** the dashboard (the **Export** menu at the top of the dashboard → **Export as code**
   → **Download file**; older Grafana versions: Share → Export → Save to file) and commit it as
   `monitoring/dashboards/workbench.json`. Check it contains no credentials.
3. Keep Grafana private through SSH and port-forwarding. Public HTTPS is optional and requires the
   instructor's separate hostname and certificate allocation (README, optional extension).
