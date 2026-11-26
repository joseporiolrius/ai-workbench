# ai-workbench

DBAI course project workbench — the student's own repository that accumulates
coursework across the sessions: the application, its Docker/Compose and
`pi-config`, release workflow, journals and evidence.

> **Distribution:** the immutable per-phase starter history is published by the
> course starter tasks (M04). This repository holds the canonical content those
> starters are cut from.

## `infra/` — S6 Terraform adoption (RECOVERY-03)

[`infra/`](./infra/) is the S6 increment: a reviewable Terraform root that adopts
the controller's workspace at the **same** module, provider and resource
addresses, so adoption is a zero-change plan (doc-18 §4). It is **additive** —
it does not modify or remove the app, Compose, `pi-config`, journals or evidence
authored in earlier sessions, and it does **not** introduce the S7-only
`k3s_enabled`. See [`infra/README.md`](./infra/README.md) and
[`infra/EQUIVALENCE.md`](./infra/EQUIVALENCE.md).

Controller-owned state, credentials and private keys are never committed here
(see [`.gitignore`](./.gitignore)).

## S8 — Helm chart and CD helpers (`starter-s08-v2.0.0`)

`charts/ai-workbench/` (course chart, consumed), `scripts/with-release.sh` + `scripts/deploy.sh`
(exact-SHA release + atomic deploy with receipt) and `course-artifacts.yaml`. You author
`my-values.yaml` and `.github/workflows/deploy.yml`. See [`docs/STARTER-S08.md`](./docs/STARTER-S08.md).

## S9 — monitoring (`starter-s09-v2.0.0`)

Prometheus + blackbox exporter + Grafana as three Helm releases installed with plain
`helm install` commands (images fixed inline in the values files), the authenticated HTTPS
`workbench-probe`, the `WorkbenchDown` rule and a synthetic Qdrant workload. You add the Qdrant
annotations, build and export the dashboard, and add the node-saturation panel. See
[`docs/STARTER-S09.md`](./docs/STARTER-S09.md) and [`monitoring/README.md`](./monitoring/README.md).

## S11 — retrieval and gated corpus release (`starter-s11-v2.0.0`)

The study-guide corpus, readable ingestion/search, the retrieval evaluator, the chart's
`search_docs` extension (0.3.0, off by default) and the release helpers that make a corpus change
reach the live `study_guides` alias only through `ingest → retrieval-eval → deploy`. See
[`docs/STARTER-S11.md`](./docs/STARTER-S11.md) and [`docs/RAG_RELEASE.md`](./docs/RAG_RELEASE.md).
