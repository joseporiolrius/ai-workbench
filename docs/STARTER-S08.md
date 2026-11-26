# S08 starter: the workbench as a Helm release with DNS/HTTPS

**Current ref:** `starter-s08-v2.0.0`. It carries the DBAI 26/27 session numbers
(decision-15) and includes `SECURITY.md`. Tags are immutable: a fix is a new tag, and no tag
moves.

## Import

Upstream is `https://github.com/joseporiolrius/ai-workbench.git`. Run the import in the
clone on your laptop (the Terraform controller needs this code for `web_ingress_ports`),
then pull on the VM. The session handout gives the full commit identifier of the tag:

```bash
git fetch upstream <full commit identifier from the handout>
git merge FETCH_HEAD -m "chore: import S8 starter"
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

## What YOU author in S8 (never shipped in a starter)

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
