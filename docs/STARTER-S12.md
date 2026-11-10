# S12 starter increment — `starter-s12-v1.0.0`

**Ref:** `starter-s12-v1.0.0` (current: `starter-s12-v1.2.0`, below) (annotated tag, descendant of `starter-s10-v1.2.0`). Immutable:
fixes ship as a new tag, never by moving this one.

## Import

Import the current tag, `starter-s12-v1.2.0`, one command per line:

```bash
git fetch upstream --tags
git merge starter-s12-v1.2.0 -m "chore: import S12 starter"
git push origin main
```

A push to `main`, not a `deploy-*` tag: nothing is released yet.

An ordinary merge. It **adds** the retrieval corpus, ingestion, evaluator and release helpers,
and it **updates** three instructor files:
- the chart `charts/ai-workbench` 0.2.1 → 0.3.0 (the `search_docs` extension, default off);
- `scripts/deploy.sh` (receipt gate, alias promotion, smoke test, compensation);
- `course-artifacts.yaml` (records appended; nothing earlier changes).

Your `my-values.yaml`, `.github/workflows/deploy.yml`, `JOURNAL.md`, `evidence/**`, `infra/`,
Compose, `pi-config/` and S10 dashboard/homework files are untouched.
Retained-file check (instructor): `esade-devops scripts/check-starter-inventory.py --retained-check <repo> <before> <after>`.

`scripts/smoke_release.py` asks the deployed agent with the provider/model from **your deployed**
`models.json`. A `my-values.yaml` written against chart 0.2.0 (`modelsJson.provider: litellm`) is
honoured as-is, so you do not need to edit it.

The live corpus is never touched by the import. The Qdrant alias `study_guides` only changes
when you promote an evaluated candidate (manual mode) or a `deploy-*` release passes its gate.

## Provided (instructor-owned)

| Path | What |
|---|---|
| `docs/study-guides/session-01..12-*.md`, `docs/CORPUS.md` | the versioned corpus (12 guides, 163 chunks, corpus hash `f166e67c…`) and its rules |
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

## You author in S12 (never shipped)

- `extensions.search_docs.enabled: true` (and the `topK` homework) in **your** `my-values.yaml`.
- The `ingest → retrieval-eval → deploy` jobs in **your** `.github/workflows/deploy.yml`
  (RAG_RELEASE.md §10 gives the contract and a complete skeleton).
- Your five appended golden questions (`docs/CORPUS.md`, keep q01–q10).
- `docs/study-guides/session-13-defense-faq.md` in the stale-index drill (§12). The decoy
  `rag-settings.yaml` edit (§11) is reverted in a new commit.
- Evidence under `evidence/s12/` and your journal.

## v1.0.1 — `starter-s12-v1.0.1`

- **Release smoke retries gateway rate limits.** If the smoke's agent run fails only because the
  course gateway answered HTTP 429 (your ingestion has just used the key's per-minute quota), it waits
  for the key's window to reset and tries again, up to 3 times. Any other failure is still final.
  See `docs/RAG_RELEASE.md` §8.
- **operations-0.3.0 infra inputs** (from `starter-s08/s09/s10-v1.3.0`): `root_volume_gb`,
  `web_ingress_cidrs`, `web_ingress_self`. See `infra/MODULE_PROVENANCE.md`.

Import, one command per line:

```bash
git fetch upstream --tags
git merge starter-s12-v1.0.1
```

Nothing else changes, and `starter-s12-v1.0.0` stays published.

## M12 HTTPS candidate (not yet an immutable classroom release)

The cumulative M12 branch merges the S09/S10 HTTPS changes into this S12 increment.
Use its reviewed full commit SHA for qualification; do not use the historical imports above
as an HTTPS-compatible release. TASK-186 must pass before TASK-187 publishes the new tag.

Keep the assigned `wb.<student-id>.dbai24.i40sys.com` hostname, the existing TLS Secret,
and BasicAuth enabled. The instructor owns cert-manager, the issuer, the scoped DNS credential,
and TLS Secret lifecycle; Helm and corpus rollback must preserve them. Terraform must allow
TCP443 as well as the HTTP-to-HTTPS redirect on80. The release smoke now checks HTTPS with
normal hostname/chain validation, then exercises the same gated retrieval path as before.

Qualification uses k3s1.34.12+k3s1 with cert-manager1.21.3; this is instructor preparation,
not a student upgrade exercise. Explicit staging CA trust is allowed only for instructor
qualification (`CURL_CA_BUNDLE`); classroom use requires a publicly trusted certificate.
Do not disable certificate verification or replace the named ingress with an IP address.

## v1.1.1 — `starter-s12-v1.1.1` (docs only)

A documentation fix of `starter-s12-v1.1.0`. No file in `docs/study-guides/`, `ingestion/*.py`,
`rag-settings.yaml`, `evals/`, the chart or the scripts changes, so the corpus hash `8626868a…`, the
ingestion bundle and the qualification stay valid.

- Every command in this file, `ingestion/README.md` and `docs/RAG_RELEASE.md` §9 is one plain
  command per line: no `&`, no `&&`, no line continuations. The Qdrant port-forward runs in its
  own SSH session.
- Part A names the plain evaluation first:
  `QDRANT_COLLECTION=study_guides_manual uv run --project ingestion --locked pytest evals/ -v`
  and `echo $?`. `scripts/run-eval.sh` writes the receipt in Part B.
- `ingestion/README.md` describes `ingest.py` as a readable pipeline.
- `docs/RAG_RELEASE.md` §10 gains a complete three-job workflow skeleton with the Session 9
  host-key `fingerprint:` pin.

`starter-s12-v1.0.0`, `v1.0.1` and `v1.1.0` stay published.

## v1.2.0 — `starter-s12-v1.2.0` (corpus change)

A content change of one study guide, so a MINOR tag: the corpus is part of the release, and a new
corpus hash is a new corpus. Only `docs/study-guides/session-12-llmops-rag.md` changes:

- `ingest.py` is described as readable (no line count).
- Part A evaluates with plain `pytest evals/ -v` and `echo $?`; `scripts/run-eval.sh --manual`
  writes the receipt before a promotion.
- It names this tag, `starter-s12-v1.2.0`.

Corpus: 12 guides → 163 chunks (unchanged), corpus hash `8626868a…` → `f166e67c…`. With the
published Session 13 FAQ: 13 guides → 165 chunks. Ingestion source, settings, golden set, chart,
scripts and the ingestion image are unchanged. The golden set (`course-embed`) and the decoy
drill re-qualify the new corpus on a course VM; the course repository records the result.

Import it as shown at the top of this file. `starter-s12-v1.1.1` stays published.
