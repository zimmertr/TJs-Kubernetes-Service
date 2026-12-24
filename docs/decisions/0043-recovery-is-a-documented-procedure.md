# 0043. Recovery after a Proxmox reinstall is a documented procedure, done by hand on the host

- Status: Accepted
- Date: 2026-12-23
- Decider: TJ
- Issues and PRs: #PRNUMBER

## Context

On 2026-12-21 TJ reinstalled Proxmox VE on `earth`. The new install had no VM definitions, resource pools, PCI mappings, users or image files. The nodes' disks on `FlashPool` and the Terraform state in HCP Terraform were intact.

TKS had no answer for this. Terraform would have created nine new VMs from the image on new disks, which loses etcd and with it everything that exists only in the cluster. `bin/tks` cannot help either, because it has no access to the host ([0037](0037-tks-helper.md)).

## Decision

- [`docs/RECOVERY.md`](../RECOVERY.md) describes the recovery. The VMs are created again on the host with `qm create`, each around its existing volumes, so that the Terraform state matches the host again and no state is edited.
- The page is the one place in `docs/` that gives host commands. [0004](0004-ready-hypervisor.md) still holds: TKS itself changes nothing on the host, and the procedure is run by hand.
- No code is added. There is no `tks recover` and no Terraform resource for it.

## Evidence

All on `earth`, Proxmox VE 9.3.1, on 2026-12-23:

- `qm create` with existing volumes for `efidisk0`, `scsi0` and `ide2` adopted them unchanged. `guid`, `referenced` and `volsize` of all 27 node volumes were the same before and after, and `written` stayed at 0.
- `test` (one control plane, one worker) answered on its virtual IP about a minute after its VMs started. `stable` (three control planes, three workers) came back with etcd healthy, its Node objects at their original age, and all of its Secrets.
- After the nine VMs matched the state, `terraform plan` on both workspaces showed start on boot as the only difference on any VM, and nothing to replace.
- The cloud controller manager deleted the Node object of the GPU node, which had not booted yet, as soon as its new token worked: `does not match SystemUUID`. The node registered again on boot with its label, taint and GPU.
- 14 `VolumeAttachment` objects still said attached while no VM had a volume attached. Deleting them made the Proxmox CSI plugin attach all 14 again.
- `terraform plan` in `bootstrap/` with an API token of `root@pam` failed with `403 Permission check failed` while reading the tokens of the deleted users. Applying with `-target=proxmox_acl.this` first, then without, worked.
- `-target` on the worker VMs pulled a pending Talos upgrade of the control planes into the plan, through `wait_for`. Setting `talos_version` and `kubernetes_version` to the running versions gave a plan with no upgrade.

## Alternatives rejected

- **Let Terraform create the VMs again.** New disks mean empty nodes, while the state says etcd was bootstrapped. Every Secret made by hand would be gone.
- **Remove the VMs from the state and import them.** More steps and an edited state, for the same result as VMs that already match it.
- **A `tks recover` command.** It would need SSH and root on the host, which [0025](0025-destroy-does-not-reset.md) and [0037](0037-tks-helper.md) keep out of TKS, for an event that has happened once.

## Consequences

- A change to how `modules/node` defines a VM (its disks, its controller, its firmware) must be carried into the `qm create` command in `docs/RECOVERY.md`. Nothing tests that page.
- The procedure depends on the state surviving. Without it there are no MAC addresses and no machine secrets to recover with.
