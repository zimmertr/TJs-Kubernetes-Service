# Recovery

This page covers one case: Proxmox VE was reinstalled, or its VM definitions were lost, but the datastore holding the nodes' disks survived and so did the Terraform state. The clusters can be brought back as they were, with etcd and everything in it. [0043](decisions/0043-recovery-is-a-documented-procedure.md)

## What is lost and what survives

| Lost with the Proxmox install | Survives on the datastore and in state |
| --- | --- |
| The VM definitions | Each node's disks: Talos, its machine configuration and, on a control plane, etcd |
| The resource pool and the GPU's PCI resource mappings | The Terraform state of each cluster and of `bootstrap/` |
| The Proxmox users, roles and API tokens | Volumes created by a CSI plugin |
| The Talos image files | |

`terraform apply` cannot do this recovery. Terraform would find the VMs gone and create new ones from the Talos image on new disks. Those nodes would be empty, and the state would still say that etcd was bootstrapped. So the VMs are created again by hand around the existing disks, after which the state matches the host and Terraform carries on as before.

This is the one procedure that needs a root shell on the Proxmox host.

## Before starting

- Add the datastore back to Proxmox under the ID it had before, and make sure the bridge the nodes use exists.
- Do not run `terraform apply` or `terraform destroy` in a cluster's workspace until step 7.
- Never run `qm destroy` on a VM created in step 4. It deletes the VM's disks. To undo one, delete `/etc/pve/qemu-server/<vmid>.conf` and leave the volumes alone.
- Confirm that every node still has its three volumes:

  ```bash
  pvesm list FlashPool | grep -E 'vm-(4011|4012|4013)-'
  ```

  | Volume | Holds |
  | --- | --- |
  | `vm-<vmid>-disk-0` | The UEFI variables, with the SecureBoot keys Talos enrolled |
  | `vm-<vmid>-disk-1` | Talos, and etcd on a control plane |
  | `vm-<vmid>-cloudinit` | The cloud-init drive. Proxmox writes it again on every start |

## 1. Snapshot the node disks

Take a snapshot of every node volume first, so that a failed boot can be rolled back. On ZFS:

```bash
for volume in $(zfs list -H -o name -t volume | grep -E '^FlashPool/vm-40[0-9]{2}-'); do
  zfs snapshot "$volume@pre-recovery"
done
```

## 2. Read each VM's settings from the state

Most of a VM's settings are in the cluster's tfvars file. Its MAC address is only in the state. This command reads the state and does not contact Proxmox:

```bash
terraform workspace select tks-stable
terraform state show 'module.controlplanes.proxmox_virtual_environment_vm.this["k8s-cp-1"]'
```

Worker nodes are under `module.workers`, and GPU nodes under `module.gpu_workers[0].module.node`. Note `mac_address`, `cores`, `dedicated` (the memory), `tags` and the cloud-init `address` for each node.

## 3. Create the resource pool

The comment is the one TKS sets, so that Terraform finds nothing to change:

```bash
pvesh create /pools --poolid Kubernetes-Stable --comment "TKS cluster stable"
```

## 4. Create each VM around its disks

Run this on the host once per node, with the node's own values. Naming existing volumes makes `qm create` adopt them as they are.

```bash
qm create 4011 --name k8s-cp-1 --pool Kubernetes-Stable --machine q35 --bios ovmf --ostype l26 \
  --cpu host --cores 4 --memory 8192 --balloon 0 --scsihw virtio-scsi-single \
  --efidisk0 'FlashPool:vm-4011-disk-0,efitype=4m,pre-enrolled-keys=0' \
  --scsi0 'FlashPool:vm-4011-disk-1,discard=on,iothread=1,ssd=1' \
  --ide2 'FlashPool:vm-4011-cloudinit,media=cdrom' \
  --net0 'virtio=BC:24:11:0E:1F:6B,bridge=vmbr0,tag=40,firewall=0' \
  --ipconfig0 'ip=192.168.40.11/24,gw=192.168.40.1' --nameserver 192.168.40.1 \
  --agent 'enabled=1' --boot 'order=scsi0;net0' --onboot 0 \
  --tags 'app-kubernetes;clusterid-stable;type-controlplane'
```

| Option | Comes from |
| --- | --- |
| The VMID, `--name`, `--ipconfig0`, `--cores`, `--memory`, `--tags` | The node's entry in the tfvars file, and its pool's `defaults` |
| `--pool` | `proxmox.resource_pool` |
| `--net0` | `mac_address` from the state, `network.bridge` and `network.vlan_id`. Leave `tag` out without a VLAN |
| `--ipconfig0`, `--nameserver` | `network.cidr`, `network.gateway` and `network.dns_servers`. Leave `--nameserver` out if `dns_servers` is unset |
| Everything else | Fixed by `modules/node`, and the same for every node |

- **GPU nodes** are created the same way, without their GPU. Leave them stopped. Terraform attaches the GPU and starts them in step 7.
- **Start on boot** stays off until step 7, so that a host reboot during the recovery does not start every node at once.
- **The hardware UUID** of each VM is new. Talos and Kubernetes do not depend on it, apart from the cloud controller manager described in step 6.

Check that creating the VMs changed no volume. `written` counts from the snapshot taken in step 1, so every line must report `0`:

```bash
zfs list -H -o name,written -t volume | grep -E 'vm-40[0-9]{2}-'
```

Start the control planes, wait for the API to answer, then start the workers:

```bash
for vmid in 4011 4012 4013; do qm start "$vmid"; done
kubectl get nodes
for vmid in 4021 4022 4023; do qm start "$vmid"; done
```

The nodes come back under their old names and ages. Pods that use CSI volumes stay stuck until step 6.

## 5. Create the Proxmox users again

Apply the [bootstrap](../bootstrap) root as step 1 of the README's Instructions describes, with root's password. Its state still lists the old users, so the apply creates them again with new API tokens.

Authenticate with the password and not with an API token of root. With a token, Proxmox answers `403 Permission check failed` when Terraform reads the tokens of users that no longer exist. If that happens, create the users first and the tokens second:

```bash
terraform apply -var-file=../vars/bootstrap.tfvars -target=proxmox_acl.this
terraform apply -var-file=../vars/bootstrap.tfvars
```

Then put the new token of the TKS user in `vars/config.env`:

```bash
./bin/tks token tks@pve
```

## 6. Update what runs in the cluster

Anything in the cluster that calls the Proxmox API still holds a token that no longer exists.

- **The cloud controller manager and the CSI plugin.** Put each one's new token (`./bin/tks token kubernetes-ccm@pve`) in its Secret and restart its pods.
- **Nodes that are still stopped.** Once a cloud controller manager can reach Proxmox again, it deletes the Node object of any node that has not booted since step 4, because the new VM's hardware UUID no longer matches the one Kubernetes recorded. This affects GPU nodes. The node registers again when it boots, with the label and taint from its machine configuration, but labels and annotations that were added by hand are gone.
- **CSI volumes.** Kubernetes still records each volume as attached, while the new VMs have none attached. Delete the stale attachments and the plugin attaches the volumes again. The pods recover within a few minutes:

  ```bash
  kubectl get volumeattachments
  kubectl delete volumeattachment csi-0123456789abcdef
  ```

## 7. Bring Terraform back in line

Source `vars/config.env` and plan the cluster's workspace:

```bash
terraform plan --var-file="vars/stable.tfvars"
```

The plan should hold only these changes:

- The Talos image files are created.
- Start on boot is turned on for every VM.
- Each GPU's PCI resource mapping is created and attached, and the GPU node is started.

Stop if the plan creates or replaces a VM. That means a VM from step 4 does not match the state, usually because of a wrong VMID or name.

If the tfvars file carries a Talos or Kubernetes version that was never applied, the plan holds that upgrade too. `-target` cannot leave it out, because the workers depend on the control planes. To recover first and upgrade later, set `talos_version` and `kubernetes_version` to the versions the nodes run for this one apply.

Apply the plan, then check the cluster:

```bash
terraform apply --var-file="vars/stable.tfvars"
./bin/tks doctor
```

## 8. Clean up

Once the cluster has run normally for a while, delete the snapshots from step 1:

```bash
for snapshot in $(zfs list -H -o name -t snapshot | grep '@pre-recovery$'); do
  zfs destroy "$snapshot"
done
```
