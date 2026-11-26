# S07 vendored module provenance

Source: `oriolrius/ec2-console`, `dbai/terraform/modules/workspace/`, revision
`f0428d8` (M12 candidate, based on PR #43; immutable publication pending qualification).
Provider: hashicorp/aws ~> 5.0, locked by `.terraform.lock.hcl`.

The S07 overlay adds only a `k3s_enabled` boolean and forwards it into the
bootstrap template. All other module files match the pinned source. The student
root opts into `user_data_replace_on_change` when k3s is enabled. This makes the
S07 first-boot transition replace the VM deliberately, preserving the separately
managed EIP. False preserves the earlier containers-profile adoption.

The S07 bootstrap template installs k3s v1.30.5+k3s1 and Helm v3.15.4.
Use `instance_type = "t3.large"`, `root_volume_gb = 30` and
`web_ingress_self = true` for operations-0.3.0.

Qualification: earlier-profile native plan unchanged; S07 plan replaces the VM
and EIP association without destroying the address allocation. A real apply
finished cloud-init successfully and non-sudo kubectl showed a Ready node.
The complete deployment/scaling/failed-rollout/rollback rehearsal also passed.

Session numbers (decision-15): the Terraform code is the pinned source plus the S07 overlay.
Only comment lines and `README.md` text that name a session use the DBAI 26/27 numbers, the
same text as ec2-console v1.16.2.

Change the shared module upstream first, then re-pin and re-vendor; keep this
explicit S07 template overlay documented.

M12 adds `web_ingress_ports`, default `[80]` for unchanged earlier workspaces.
S08 selects `[80,443]` with the same explicit CIDRs and optional own-EIP access.
This changes only security-group rules; certificate tooling is installed in place,
without modifying populated-node bootstrap data or replacing the VM.
