# Deploying Audiobookshelf on K3s with Ansible

Audiobookshelf runs as a single-replica StatefulSet. Its SQLite configuration
and metadata use a dedicated Synology iSCSI claim. The audiobook library is
mounted from a separate claim on Emby's NFS export. Traefik provides HTTPS ingress and, by
default, restricts the web interface to the configured LAN CIDRs.

## Requirements and storage design

Run cluster bootstrap first. The role requires the Synology iSCSI StorageClass,
the NFS CSI driver, Traefik, cert-manager, and the `letsencrypt-production`
ClusterIssuer.

The official image stores its SQLite database in `/config`, while metadata,
artwork and backups go in `/metadata`. The role uses one app-specific iSCSI
claim and mounts separate directories from that volume at those paths. This
keeps the SQLite database on block storage and allows Audiobookshelf to move
between eligible worker nodes. The claim’s PV is set to `Retain`; after the
first deploy, pin its PV name in Ansible vars so a deleted claim can be
reattached.

The library is a separate static NFS CSI volume. It mounts read-only at `/audiobooks`; create an Audiobookshelf library using `/audiobooks` or an audiobook subdirectory in the export. Store its share path in the encrypted `audiobookshelf_library_nfs_share` Vault variable. The NFS server defaults to `synology_csi_dsm_host`, so the NFS and iSCSI connections use the same NAS. Ensure all eligible workers can reach the Synology NFS service and that the export grants them read access.

The web UI hostname defaults to `audiobookshelf.<your-domain>`. The Ingress
uses Traefik and a cert-manager certificate. LAN-only access is enabled by
default. Point local DNS for the hostname to the Traefik service address. The
certificate uses DNS-01 validation, so no public DNS record is required for a
LAN-only deployment. Set `audiobookshelf_lan_only: false` only if you intend
the interface to be reachable from outside the LAN.

## Configure the role

The role defaults pin the official Audiobookshelf release and set the
namespace, hostname, iSCSI size, NFS mount path, and allowed LAN CIDRs. Review
`roles/audiobookshelf/defaults/main.yml`.

Set `audiobookshelf_library_nfs_share` in the encrypted
`inventory/group_vars/all/vault.yml` file to the Audiobookshelf NFS export path.
Kubernetes makes a PV's NFS source immutable. If changing this path on an
existing deployment, stop the Audiobookshelf StatefulSet, delete its library
PVC and old library PV, then rerun the playbook. This removes only the
Kubernetes storage objects; it does not delete the NFS export. The role checks
for this mismatch and stops with instructions rather than trying an invalid
in-place update.

After the first deployment, save the PV name printed by the role in
`inventory/group_vars/all/vars.yml`:

```yaml
audiobookshelf_data_pv: "<persistent-volume-name>"
```

## Deploy Audiobookshelf

From the `ansible/` directory:

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook playbooks/applications/audiobookshelf.yml --syntax-check
ansible-playbook playbooks/applications/audiobookshelf.yml
```

The role checks the cluster prerequisites and storage drivers, creates the
namespace and claims, prepares the Traefik middleware, Ingress and certificate,
then deploys the StatefulSet. It waits for the TLS certificate, iSCSI claim and
current StatefulSet revision.

After deployment, open `https://audiobookshelf.<your-domain>` from an allowed
LAN. Complete first-run setup and create the first administrator account. Add
audiobook libraries using paths under `/audiobooks`. The role mounts the
library read-only so app edits and uploads do not alter the NAS originals.

## Verify and maintain

```bash
kubectl get statefulset,pods,pvc,svc,ingress -n audiobookshelf
kubectl get certificate,middleware -n audiobookshelf
kubectl logs -n audiobookshelf audiobookshelf-0
```

Keep one replica because Audiobookshelf uses a single SQLite database claim.
Back up the iSCSI volume and NAS export; `Retain` prevents automatic PV
reclamation when the claim is deleted but does not replace backups.
