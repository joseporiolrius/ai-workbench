# Vendored module provenance

`infra/modules/workspace/` is a **pinned, verbatim copy** of the shared course
workspace module (RECOVERY-01), so this student root is self-contained and
reviewable without fetching a private repository during `terraform init`.

| Field | Value |
|---|---|
| Source repo | `oriolrius/ec2-console` |
| Source path | `dbai/terraform/modules/workspace/` |
| Pinned revision | `78281ae5d438c6aa50b6aa542d4976f03c9b9772` (main) |
| Provider | `hashicorp/aws ~> 5.0` (locked to 5.100.0 in `.terraform.lock.hcl`) |

Because the module code and the `module "workspace"` block name match the
controller root exactly, every resource keeps the same address
(`module.workspace.aws_*`) — the basis for the zero-change adoption plan.

**Session numbers (decision-15).** The Terraform code is exactly the pinned revision. Only
comment lines and `README.md` text that name a session use the DBAI 26/27 numbers, the same
text as ec2-console v1.16.2.

**Do not edit the vendored module here.** A module change is a course-wide
concern: it is made in `ec2-console`, re-pinned, and re-vendored. The
`k3s_enabled` input is intentionally absent from this pre-S7 interface.

`infra/cloud-init.yaml` is likewise byte-identical to the controller's
containers-profile bootstrap template
(`ec2-console dbai/profiles/containers/cloud-init.yaml.tftpl`):

    sha256(infra/cloud-init.yaml) = a00cc6691208ce9fa370015e3fd1ce9b1990791815df11ca14b705f9b4c2bff2
