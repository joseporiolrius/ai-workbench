# S11 starter increment — `starter-s11-v2.0.2`

**Ref:** `starter-s11-v2.0.2` (annotated tag, descendant of `starter-s09-v2.0.0`). It carries the
DBAI 26/27 session numbers (decision-15). Immutable: fixes ship as a new tag, never by moving this one.

## Import

Import the current tag, `starter-s11-v2.0.2`, one command per line:

```bash
git fetch upstream --tags
git merge starter-s11-v2.0.2 -m "chore: import S11 starter"
git push origin main
```

A push to `main`, not a `deploy-*` tag: nothing is released yet.

An ordinary merge. It **adds** the retrieval corpus, ingestion, evaluator and release helpers,
and it **updates** three instructor files:
- the chart `charts/ai-workbench` 0.2.1 → 0.3.0 (the `search_docs` extension, default off);
- `scripts/deploy.sh` (receipt gate, alias promotion, smoke test, compensation);
- `course-artifacts.yaml` (records appended; nothing earlier changes).

Your `my-values.yaml`, `.github/workflows/deploy.yml`, `JOURNAL.md`, `evidence/**`, `infra/`,
Compose, `pi-config/` and S9 dashboard/homework files are untouched.
Retained-file check (instructor): `esade-devops scripts/check-starter-inventory.py --retained-check <repo> <before> <after>`.

`scripts/smoke_release.py` asks the deployed agent with the provider/model from **your deployed**
`models.json`. A `my-values.yaml` written against chart 0.2.0 (`modelsJson.provider: litellm`) is
honoured as-is, so you do not need to edit it.

The live corpus is never touched by the import. The Qdrant alias `study_guides` only changes
when you promote an evaluated candidate (manual mode) or a `deploy-*` release passes its gate.

## Provided (instructor-owned)

| Path | What |
|---|---|
| `docs/study-guides/session-01..11-*.md` + `midterm-exam.md`, `docs/CORPUS.md` | the versioned corpus (12 guides, 162 chunks, corpus hash `f147e899…`) and its rules |
| `evals/golden_set.yaml`, `evals/test_retrieval.py`, `evals/conftest.py`, `evals/QUALIFICATION.md` | the ten professor questions, the hit@3 ≥ 0.8 gate, the qualification record |
| `ingestion/` (`ingest.py`, `search.py`, `rag.py`, `corpus.py`, tests, `pyproject.toml`, `uv.lock`, `.python-version`, `Dockerfile`, `entrypoint.sh`, `IMAGE.md`, `README.md`) | readable, locked ingestion/search; source of the pinned ingestion image |
| `rag-settings.yaml` | chunking and the **ingestion** alias (`course-embed`) |
| `k8s/ingest-job.yaml`, `scripts/ingest_bundle.py`, `scripts/run-ingestion.sh` | the exact-SHA candidate ingestion Job |
| `scripts/run-eval.sh`, `scripts/receipt.py` | evaluation + receipt bound to SHA/corpus/settings/image |
| `scripts/promote-corpus.sh`, `scripts/corpus_alias.py`, `scripts/production-lock.sh`, `scripts/recover-production.sh`, `scripts/qdrant-forward.sh` | atomic alias promotion/restore under one production lock |
| `scripts/deploy.sh` (updated), `scripts/smoke_release.py` | one recoverable release: receipt gate → Helm → alias → smoke (the agent must cite this SHA's corpus) |
| `charts/ai-workbench` 0.3.0 | adds `extensions.search_docs.{enabled,collection,topK}` (off by default) |
| `docs/RAG_RELEASE.md`, `docs/SEARCH_DOCS.md` | the runbook (§1–12) and the extension contract |
| `course-artifacts.yaml` | appends the ingestion image, `search_docs` extension and embedding-alias records plus the `retrieval:` contract |

Input revisions (qualified before this tag):
- ingestion image `ghcr.io/oriolrius/workbench-ingestion:0.1.0@sha256:9ffe55ae…` (amd64);
- `search_docs` extension `index.ts` sha256 `d9a9d838…` in chart 0.3.0;
- gateway aliases `course-chat` (nan.builders deepseek-v4-flash), `course-embed` and `course-embed-decoy` (nan.builders qwen3-embedding, 4096-d, `nan-split` route);
- GATEWAY-10 fixture results: good 10/10, decoy 2/10;
- Qdrant `v1.15.5`, pi-web-ui `1.0.0`, ec2-console `operations-0.2.0` (t3.large, k3s v1.30.5+k3s1).

## You author in S11 (never shipped)

- `extensions.search_docs.enabled: true` (and the `topK` homework) in **your** `my-values.yaml`.
- The `ingest → retrieval-eval → deploy` jobs in **your** `.github/workflows/deploy.yml`
  (RAG_RELEASE.md §10 gives the contract and a complete skeleton).
- Your five appended golden questions (`docs/CORPUS.md`, keep q01–q10).
- `docs/study-guides/session-12-defense-faq.md` in the stale-index drill (§12). The decoy
  `rag-settings.yaml` edit (§11) is reverted in a new commit.
- Evidence under `evidence/s11/` and your journal.

## Notes on this increment

- **Release smoke retries gateway rate limits.** If the smoke's agent run fails only because the
  course gateway answered HTTP 429 (your ingestion has just used the key's per-minute quota), it waits
  for the key's window to reset and tries again, up to 3 times. Any other failure is still final.
  See `docs/RAG_RELEASE.md` §8.
- **operations-0.3.0 infra inputs:** `root_volume_gb`, `web_ingress_cidrs`, `web_ingress_self`
  (`infra/MODULE_PROVENANCE.md`).
- **HTTPS.** Keep the assigned `wb.<student-id>.dbai24.i40sys.com` hostname, the existing TLS
  Secret and BasicAuth. The instructor owns cert-manager, the issuer, the scoped DNS credential and
  the TLS Secret lifecycle; Helm and corpus rollback preserve them. Terraform allows TCP 443 and the
  HTTP-to-HTTPS redirect on 80. The release smoke checks HTTPS with normal hostname and chain
  validation, then exercises the gated retrieval path. Staging CA trust (`CURL_CA_BUNDLE`) is only
  for instructor qualification; never disable certificate verification.
- **One command per line** in this file, `ingestion/README.md` and `docs/RAG_RELEASE.md` §9: no `&`,
  no `&&`, no line continuations. The Qdrant port-forward runs in its own SSH session.
- **Corpus:** 12 study guides (13 with your Session 12 FAQ). The corpus hash and its retrieval
  qualification are recorded in `course-artifacts.yaml` and `evals/QUALIFICATION.md`.
