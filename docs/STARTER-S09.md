# S09 starter: the workbench as a Helm release with DNS/HTTPS

**Current ref:** `starter-s09-v1.4.1`, a docs-only PATCH of `starter-s09-v1.4.0`
(`70be30e9b9ae9fa50e8663f59d6ccd0a2d20425b`). It adds `SECURITY.md` and corrects this
file. The chart, the scripts, `course-artifacts.yaml` and `infra/` are identical in both
tags. Tags are immutable: a fix is a new tag, and no tag moves.

## Import

Upstream is `https://github.com/joseporiolrius/ai-workbench.git`. Run the import in the
clone on your laptop (the Terraform controller needs this code for `web_ingress_ports`),
then pull on the VM. The session handout gives the full commit identifier of the tag:

```bash
git fetch upstream <full commit identifier from the handout>
git merge FETCH_HEAD -m "chore: import S9 starter"
git push origin main
```

On the VM:

```bash
cd ~/ai-workbench
git pull origin main
```

An ordinary merge: it adds files and never deletes or rewrites your `JOURNAL.md`,
`evidence/**`, `my-values.yaml`, `infra/terraform.tfvars`, Compose files or `pi-config/`.
After the merge, `terraform plan` in `infra/` reports no changes.

## What this increment provides (instructor-owned)

| Path | What |
|---|---|
| `charts/ai-workbench/` | the course Helm chart **0.3.0**: pi-web-ui + Qdrant (2Gi local-path PVC), models ConfigMap, HTTPS Ingress with an HTTP redirect and a mandatory Traefik basic-auth Middleware. **Consumed, not authored.** |
| `scripts/with-release.sh` | runs a command inside a clean detached checkout at an **exact commit SHA** (`~/releases/workbench/<sha>`); rejects dirty trees; never touches your interactive checkout |
| `scripts/deploy.sh` | `helm upgrade --install workbench … -f my-values.yaml --atomic --wait` and a release receipt (SHA, chart, values hash, running images, readiness) |
| `course-artifacts.yaml` | the tested inputs: UI images `ghcr.io/oriolrius/pi-web-ui:1.0.0` (label course-1.0.0) and `:1.1.0` (label course-1.1.0) with their digests, Qdrant, the gateway alias `course-chat` |
| `infra/` | the root input `web_ingress_ports` (default `[80]`, so the plan after the merge has no changes) |
| `SECURITY.md` | why the workbench is never public without authentication (pre-class reading) |

## What YOU author in S9 (never shipped in a starter)

- `my-values.yaml`: your overrides (image with its digest, models provider,
  `existingKeysSecret`, Qdrant size, and in Lab B the ingress host
  `wb.aNNN.dbai24.i40sys.com`, `ingress.tls.secretName` and basic-auth).
- `.github/workflows/deploy.yml`: your CD workflow (on `deploy-*` tags, SSH, then
  `./scripts/with-release.sh "$RELEASE_SHA" ./scripts/deploy.sh`).
- Cluster Secrets `workbench-keys` (your course virtual key) and `workbench-basic-auth`
  (your htpasswd file), and the Actions secrets `VM_HOST` / `VM_SSH_KEY`: **never in Git**.
- The `wb` A record in your assigned zone, the two Terraform values below, your journal
  and your evidence.

The VM bootstrap does not install `htpasswd`. Install it one time on the VM before Lab B:

```bash
sudo apt-get update
sudo apt-get install -y apache2-utils
```

Do not add the package to `infra/cloud-init.yaml`: a change of the boot file makes
Terraform plan a replacement of the VM, and the cluster data is on its disk.

In `infra/terraform.tfvars` on the laptop, set both values, then review the plan
(one security group changed in place, no replacement) and apply:

```hcl
web_ingress_cidrs = ["0.0.0.0/0"]
web_ingress_ports = [80, 443]
```

`web_ingress_cidrs` is the list of source addresses that can reach the web ports. The
course value is the whole internet, which is why HTTPS and basic-auth are mandatory. With
`web_ingress_ports` alone, port 443 opens only for the VM's own address and a request
from your laptop times out.

Release discipline: commit the workflow and the **image-only** change
(`ui.image` 1.0.0 → 1.1.0) **separately**, so a revert of the image never removes your
workflow.

## DNS/HTTPS rules

For the DNS/HTTPS increment, use the assigned `wb.aNNN.dbai24.i40sys.com` hostname,
enable basic-auth, and consume the instructor-provisioned TLS Secret through
`ingress.tls.secretName`. HTTP redirects to HTTPS.
Neither the chart nor CD owns the TLS key or ACME account state. A rollback uses a
compatible DNS/HTTPS revision; the cluster rejects a legacy HTTP-only Ingress.

The instructor prepares cert-manager and DNS credentials before class. Students
author only their values, DNS address record, workflow and evidence.

### Address changes and recovery

The certificate identifies the hostname, not the EC2 address. Keep the allocated
Elastic IP when stopping and starting the VM. For an intentional replacement,
verify the new VM and its external controller state first, recover the existing
TLS/ACME Secrets through the instructor's private recovery procedure, then update
only the assigned hostname's A record. Allow its 300-second TTL to expire and
verify both authoritative servers before releasing the old address. Never create
another certificate just to change an A record or to rerun a deployment.

Keep `ingress.host`, `ingress.tls.secretName` and `ingress.basicAuth` unchanged in
image-only commits and reverts. Use `helm history workbench -n workbench` to select
a compatible HTTPS revision for rollback. Re-running a pre-HTTPS starter is not a
supported downgrade: the instructor's admission policy rejects its plain-HTTP
Ingress. Do not remove that policy to make an old deployment succeed. Certificates,
the ACME account, TSIG credentials and application identity Secrets remain outside
the chart's ownership; do not delete them during rollback or import.

Qualification uses one short chat request with automatic retries disabled. Bound
the model's response tokens to the temporary gateway key's allowance; a 429 means
stop and diagnose the request, not raise a quota or start another retry loop.
Staging roots belong only in the isolated qualification client's CA file, never
the student's normal browser trust store.

## Historical S09 increments (before DNS/HTTPS)

The sections below describe the earlier immutable releases and their original
HTTP-only exercises: chart 0.2.x, a `wb.<PUBLIC_IP>.sslip.io` host, port 80 only and the
former upstream `oriolrius/ai-workbench`. They are a record. Do not follow them for the
course: use the sections above.

**Ref:** `starter-s09-v1.0.0` (annotated tag on the `starter-s09` lineage, a descendant of
`starter-s08-v1.1.0`). The tag is **immutable**: any fix is published as a new tag
(`starter-s09-v1.0.1`, `-v1.1.0` …), never by moving this one.

## Import (history already connected at S4)

```bash
git remote add upstream https://github.com/oriolrius/ai-workbench.git   # fresh clones only
git fetch upstream --tags
git merge starter-s09-v1.0.0 -m "chore: import S9 starter"
git push origin main
```

An ordinary merge: it **adds** files and never deletes or rewrites your `JOURNAL.md`,
`evidence/**`, `screenshots/**`, `my-values.yaml` (if you had started one), `infra/`, Compose
or `pi-config/`. Retained-file check (instructor): `esade-devops scripts/check-starter-inventory.py
--retained-check <repo> <before> <after>`.

## What this increment provides (instructor-owned)

| Path | What |
|---|---|
| `charts/ai-workbench/` | the course Helm chart **0.2.1**: pi-web-ui + Qdrant (2Gi local-path PVC), models ConfigMap, optional Ingress + Traefik basic-auth Middleware; `qdrant.podAnnotations` for S10. **Consumed, not authored.** |
| `scripts/with-release.sh` | runs a command inside a clean worktree at an **exact commit SHA** (`~/releases/workbench/<sha>`); rejects dirty trees; never touches your interactive checkout |
| `scripts/deploy.sh` | `helm upgrade --install workbench … -f my-values.yaml --atomic --wait` + a release receipt (SHA, chart, values hash, running images, readiness) |
| `scripts/RELEASE_WORKTREES.md` | how the two helpers fit together |
| `course-artifacts.yaml` | the tested inputs: UI images `ghcr.io/oriolrius/pi-web-ui:1.0.0` (label course-1.0.0) and `:1.1.0` (label course-1.1.0), Qdrant `ghcr.io/oriolrius/qdrant:v1.15.5`, gateway alias `course-chat` (nan.builders) — digests + evidence |

Input revisions this increment was qualified with: chart `0.2.0` (v1.0.0; v1.2.0 ships the 0.2.1 fix below); images as in
`course-artifacts.yaml`; ec2-console **operations** profile (`operations-0.2.0`: t3.large,
k3s v1.30.5+k3s1, kubectl v1.30.5, Helm v3.15.4); gateway `course-chat`.

## What YOU author in S9 (never shipped in a starter)

- `my-values.yaml`: your overrides (image, models provider, `existingKeysSecret`, Qdrant size,
  ingress host `wb.<PUBLIC_IP>.sslip.io` + basic-auth enable/secret name).
- `.github/workflows/deploy.yml`: your CD workflow (on `deploy-*` tags → SSH → `scripts/with-release.sh "$RELEASE_SHA" scripts/deploy.sh`).
- Cluster Secrets `workbench-keys` (your course virtual key) and `workbench-basic-auth`
  (your htpasswd), and the Actions secrets `VM_HOST` / `VM_SSH_KEY`: **never in Git**.
- The Terraform SG change that opens port 80, your journal and evidence.

Release discipline: commit workflow/helper changes and the **image-only** change
(`ui.image` 1.0.0 → 1.1.0) **separately**, so reverting the image never removes your workflow.

## v1.2.0 fix (2026-09-25)

Chart **0.2.1** renders `models.json` in the schema the pinned pi agent (0.85.1) actually reads,
`providers.course {baseUrl …/v1, api: openai-completions, apiKey: "$COURSE_VIRTUAL_KEY",
models: [course-chat]}`. It also mounts a writable `emptyDir` as the pi config dir, because pi
writes `auth.json` and `sessions/`, and it probes `/api/health`. Chart 0.2.0 rendered a
`{provider, baseUrl, model}` file that pi ignored, so the UI chat could not reply. Upgrading is
values-compatible: `helm upgrade workbench ./charts/ai-workbench -f my-values.yaml`.
Chat sessions live in the pod and do not survive a pod restart.

## v1.3.0 (operations-0.3.0)

- **Port 80 is now a Terraform input.** In `infra/terraform.tfvars` set
  `web_ingress_cidrs = ["0.0.0.0/0"]` (doc-11 Part B), then `terraform apply`: one SG rule added,
  nothing replaced.
- **Own-EIP rule.** VMs rebuilt at S8 with `operations-0.3.0` also allow port 80 from the VM's own
  address (`web_ingress_self = true`), so the S10 probe of `wb.<EIP>.sslip.io` reaches Traefik even
  when you later restrict `web_ingress_cidrs` to your laptop.
- **Disk.** The same profile has a 30 GB disk (`root_volume_gb = 30`).
- **Copy both values into `terraform.tfvars`** so your plan stays zero-change.
