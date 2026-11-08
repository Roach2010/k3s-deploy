# Deploying Headscale on K3s

This role runs Headscale with an NGINX HTTPS sidecar and a dedicated MetalLB
service IP, using a certificate from `letsencrypt-production`. It is an
application deployment, separate from `playbooks/bootstrap-cluster.yml`.

## 1. Storage and Cluster Requirements

Run cluster bootstrap first. MetalLB and cert-manager must be ready, and the
Let's Encrypt production ClusterIssuer must be working. Headscale's service IP
must be reserved outside DHCP and available on the worker-node LAN.

Headscale uses SQLite and one replica. Its data claim uses the same Synology
iSCSI StorageClass as Emby's config claim, so the disk can detach from a failed
worker and attach to another worker. Synology iSCSI is block storage; SQLite's
database and WAL files are not stored on NFS.

SQLite WAL files must not be stored on an NFS share. The role checks that the
configured class is backed by Synology CSI with the iSCSI protocol. After the
first successful deployment, the role
sets the PV reclaim policy to `Retain` and prints its name. Save that name in
`headscale_data_pv` so the role can reattach the same data volume if its claim
is deleted. Retention protects the volume from claim deletion; it does not
replace backups.

One replica with `Recreate` avoids overlapping application instances during
normal updates. Node failure recovery still takes time for failure detection,
safe disk detachment and reattachment, and pod startup. Storage fencing must
prevent the old node and its replacement from writing simultaneously. Do not
force-delete a pod on a partitioned node without ensuring the old writer is stopped.

## 2. DNS and External Access

The default endpoint is `https://headscale.compvirt.com`, derived from `domain`.

1. Create a public DNS record for `headscale.compvirt.com` pointing to your
   public IP. In Cloudflare, use **DNS only**, not the orange-cloud proxy.
   Cloudflare Proxy and Tunnel do not support Headscale's control protocol.
2. Forward TCP 443 from the router to the worker-LAN address configured as
   `headscale_service_ip`. MetalLB advertises that address from the worker with
   the ready Headscale pod. The kube-vip address in this repository manages the
   Kubernetes API only.
3. If your router does not support NAT loopback, create a LAN DNS override for
   the same hostname pointing to `headscale_service_ip`.

If the ISP uses CGNAT and you cannot accept inbound connections, a public
forwarding endpoint or another ingress arrangement is required first.

NGINX terminates TLS inside the Headscale pod, then forwards HTTP to Headscale
over the pod's loopback interface on port 8080. The MetalLB Service uses
`externalTrafficPolicy: Local`, so client traffic reaches the worker with the
pod and does not traverse a control-plane node. The pod can move between
eligible workers; MetalLB then advertises the same service IP from its new
worker. Do not add browser authentication middleware in front of the client
control endpoint. Metrics and the remote admin gRPC listener remain bound to
loopback inside the Headscale container.

Headplane runs as another container in the same pod and is available at
`https://headscale.compvirt.com/admin/` through the existing NGINX proxy and
TLS certificate. It adds no LoadBalancer address or public port. NGINX allows
only `headscale_lan_cidrs` to access `/admin/`, `/api/v1/`, `/health/`,
`/healthz/` and `/version/`. The root Headscale control endpoint remains public
for remote devices. Sign in with an expiring Headscale API key; API-key
sessions have full Headplane access, so keep the key private. The Headscale
configuration and policy files are mounted read-only, so Ansible remains their
source of truth; edit those through the repository and redeploy instead of
changing them in Headplane.

The embedded DERP server is disabled. Clients use the public Tailscale DERP map,
so this setup does not need inbound UDP 3478 for a Headscale-hosted relay. The
pod must be able to download the map and clients must be able to reach its relays.

## 3. Configuration

Put the reserved service address in encrypted
`inventory/group_vars/all/vault.yml`:

```yaml
headscale_service_ip: "<reserved-worker-lan-ip>"
```

| Variable | Default | Description |
| :--- | :--- | :--- |
| `headscale_hostname` | `headscale.{{ domain }}` | Public control-server hostname. |
| `headscale_version` | `0.29.4` | Pinned image release. |
| `headscale_storage_class` | `synology-iscsi-storage` | Synology CSI iSCSI block-storage class. |
| `headscale_data_pv` | Empty on first deployment | Pin the PV name printed by the first successful run to enable reattachment after claim deletion. |
| `headscale_service_ip` | Empty; required in Vault | Reserved LAN IP advertised by MetalLB. |
| `headscale_proxy_version` | `1.28.3-alpine` | Pinned NGINX sidecar image tag. |
| `headscale_lan_cidrs` | `[x.x.x.x/x]` | LAN networks allowed to reach Headplane, management API and status endpoints. Includes the client LAN and K3s node subnet so health probes continue to work. |
| `headscale_storage_size` | `1Gi` | Requested database/key volume capacity. |
| `headscale_magic_dns_domain` | `tailnet.{{ domain }}` | Separate domain for device names. |
| `headscale_dns_override_local` | `false` | Preserve clients' existing DNS resolvers. |
| `headscale_dns_nameservers` | `[]` | Optional global resolvers for clients. |
| `headscale_dns_split` | `{}` | Optional domain-specific DNS resolvers. |
| `headscale_node_expiry` | `180d` | Default personal-device key lifetime. |
| `headscale_wait_timeout` | `300` | Readiness timeout in seconds. |
| `headplane_version` | `0.8.1` | Pinned Headplane image release. |
| `headplane_cookie_secret` | Empty; required in Vault | 32-character key used to protect Headplane browser sessions. |

The default policy allows personal devices owned by the **same Headscale user**
to communicate. It does not grant cross-user access, tagged-device access,
subnet routes, or exit-node use. Override `headscale_policy` when those are needed.

Headscale coordinates Tailscale clients; deploying it does not automatically
give remote clients access to the LAN or Kubernetes networks. That requires
a separately configured subnet router and an appropriate policy.

## 4. Flint 4 as a Headscale Subnet Router

The first network to expose is the Homelab VLAN, `192.168.60.0/24`. The
Headscale policy grants users `roach@` and `minij@` access to this subnet; it
does not grant access to the other LAN ranges. Keep this grant narrow when
adding users to the tailnet. Headscale route advertisement and route approval
are separate from this policy grant.

The Flint 4 supports Tailscale, but its documented web setup joins Tailscale's
hosted control service and does not expose a custom Headscale server field.
Joining this Headscale instance requires the Tailscale CLI and custom
`--login-server=https://headscale.compvirt.com` configuration. Check the
router firmware and Tailscale version before changing its configuration; the
custom-server setup is outside the normal GL.iNet web workflow and may need
reapplying after firmware or Tailscale changes.

Current router pre-check: Flint 4 firmware `4.9.2`; Tailscale `1.92.5-1`
is enabled and waiting for the bind step. Do not use the bind link, which is
the documented enrollment flow for Tailscale's hosted service. The live
`/usr/bin/gl_tailscale` contains the expected standard `tailscale up` command.
GL.iNet's community UCI extension for custom control servers was verified on
Flint 2 firmware `4.9.0` with the same Tailscale client version, not this Flint
4 firmware. The read-only checks against `/rom/usr/bin/gl_tailscale` found
exactly one expected command and one insertion point, so the community
installer's structural preflight passed on this router. After installing the
extension, verify its shell syntax and that both helper functions and the
replacement call are present:

```bash
sh -n /usr/bin/gl_tailscale
grep -n -E '^run_tailscale_(command|up)\(\)|run_tailscale_up \$param' /usr/bin/gl_tailscale
```

With no existing custom arguments, persist only the Headscale URL and router
hostname in UCI. Keep the one-time auth key out of UCI:

```sh
uci -q delete tailscale.settings.extra_up_args
uci add_list tailscale.settings.extra_up_args='--login-server=https://headscale.compvirt.com'
uci add_list tailscale.settings.extra_up_args='--hostname=nimda-gw-flint4'
uci commit tailscale
uci show tailscale | grep extra_up_args
```

Register the router from its LAN SSH session. Read the one-time key without
echoing it into the terminal, use it only for this command, then unset it. The
key is not saved in the persistent UCI arguments:

```sh
printf 'Paste the one-time Headscale key: '
stty -echo
read -r HEADSCALE_AUTH_KEY
stty echo
printf '\n'
/usr/sbin/tailscale up --reset --accept-routes --accept-dns=false \\
  --login-server=https://headscale.compvirt.com \\
  --hostname=nimda-gw-flint4 \\
  --auth-key="$HEADSCALE_AUTH_KEY" --force-reauth --timeout=30s
unset HEADSCALE_AUTH_KEY
/usr/bin/gl_tailscale restart
sleep 5
tailscale status
```

After the Flint appears online in Headscale, advertise only the Homelab VLAN.
Persist the exact route as an extra `up` argument, restart the GL.iNet wrapper,
and inspect the route before approving it:

```sh
uci -q del_list tailscale.settings.extra_up_args='--advertise-routes=192.168.60.0/24'
uci add_list tailscale.settings.extra_up_args='--advertise-routes=192.168.60.0/24'
uci commit tailscale
/usr/bin/gl_tailscale restart
sleep 5
tailscale status
```

From the Ansible machine, check the route Headscale received:

```bash
kubectl exec -n headscale deployment/headscale -c headscale -- headscale nodes list-routes
```

Approve only `192.168.60.0/24` for the Flint node after confirming its identifier.
Headscale subnet routes require both advertisement by the router and approval
on the control server. Android, iOS, Windows and macOS clients accept approved
routes by default. Linux clients must enable route acceptance before use:

```bash
sudo tailscale set --accept-routes=true
ip route get 192.168.60.11
ping -c 3 192.168.60.11
```

```bash
kubectl exec -n headscale deployment/headscale -c headscale -- \\
  headscale nodes approve-routes --identifier <NODE_ID> --routes 192.168.60.0/24
kubectl exec -n headscale deployment/headscale -c headscale -- headscale nodes list-routes
```

This procedure is being verified step by step. The policy syntax check passed,
and the Flint wrapper syntax check passed after installing the UCI extension.
From the `ansible/` directory, deploy the grant before advertising or approving
the Homelab route:

```bash
ansible-playbook playbooks/applications/headscale.yml --syntax-check
ansible-playbook playbooks/applications/headscale.yml
```

Do not advertise or approve the Homelab route until the Flint is registered to
this Headscale server and the policy change has been deployed. When advertising
the route, approve only `192.168.60.0/24`; do not advertise the other VLANs or
an exit route unless those are separately intended.

Register the Flint as user `roach` with a single-use, one-hour pre-auth key.
First find the numeric user ID, then create the key; Headscale prints the secret
once, so keep it out of chat, logs and source control:

```bash
kubectl exec -n headscale deployment/headscale -c headscale -- headscale users list
kubectl exec -n headscale deployment/headscale -c headscale -- headscale preauthkeys create --user <USER_ID> --expiration 1h
```

## 5. Deployment and Verification

From the repository root, with the existing Ansible environment activated,
enter `ansible/`, generate a 32-character Headplane session secret, and save it
in encrypted `inventory/group_vars/all/vault.yml`:

```bash
cd ansible
openssl rand -hex 16
ansible-vault edit inventory/group_vars/all/vault.yml
```

```yaml
headplane_cookie_secret: "<paste-the-32-character-value>"
```

Create an expiring Headscale API key and use it to sign in at
`https://headscale.compvirt.com/admin/`:

```bash
kubectl exec -n headscale deployment/headscale -c headscale -- headscale apikeys create --expiration 90d
```

The API key is shown only once and grants full Headplane access. Keep it
private and expire or replace it when needed. The Headplane session cookie
secret remains in Vault. LAN-restricting `/api/v1/` means remote use of the
Headscale management CLI is blocked; standard Tailscale device traffic
continues through the public root endpoint.

Run the playbook from the current `ansible/` directory:

```bash
ansible-playbook playbooks/applications/headscale.yml --syntax-check
ansible-playbook playbooks/applications/headscale.yml
```

The role creates the namespace, MetalLB address pool and advertisement,
certificate, session Secret, configuration, PVC, Deployment and LoadBalancer
Service, then waits for the application and certificate. Configuration,
policy, proxy and Headplane checksums trigger a restart when those files or
the session secret change. Repeated runs with the same settings should leave
the resources unchanged. Check mode skips rollout and certificate waits; the
storage, MetalLB and issuer preflight reads still require a reachable cluster.

After the first deployment, copy the `headscale_data_pv` value printed by the
role into `inventory/group_vars/all/vars.yml`. The role then pins the PVC to
that PV on later runs. Headplane stores its own database under the same
persistent volume in `/var/lib/headscale/headplane`. If the namespace or claim
is deleted, wait until Kubernetes has finished deleting it, keep the PV pin,
and rerun the playbook;
the role reclaims the released PV for `headscale-data`. If the PV object itself
has also been deleted, this automatic reattachment cannot recover it.

```bash
kubectl get pod,pvc,svc,certificate -n headscale
kubectl get ipaddresspool,l2advertisement -n metallb-system headscale
kubectl logs -n headscale deployment/headscale
kubectl logs -n headscale deployment/headscale -c https-proxy
kubectl logs -n headscale deployment/headscale -c headplane
curl --fail https://headscale.compvirt.com/health
```

Create an expiring Headscale API key and use it to sign in at
`https://headscale.compvirt.com/admin/`:

```bash
kubectl exec -n headscale deployment/headscale -c headscale -- headscale apikeys create --expiration 90d
```

Headscale displays the key once. Keep it private and create a replacement when
it expires. Headplane's cookie secret is stored in Vault and applied as a
Kubernetes Secret; the generated API key is not stored by Ansible.

Test HTTPS from outside your LAN as well as inside. A valid certificate and
healthy pod do not by themselves prove public routing or client registration.

## 6. Registering Devices

Use Tailscale clients version 1.80.0 or newer. Create a user once, then list users:

```bash
kubectl exec -n headscale deployment/headscale -- headscale users create donald
kubectl exec -n headscale deployment/headscale -- headscale users list
```

On the client:

```bash
sudo tailscale up --login-server https://headscale.compvirt.com
```

Follow the displayed registration URL. Approve its Auth ID from the management
machine, replacing the placeholder with the ID shown on the registration page:

```bash
kubectl exec -n headscale deployment/headscale -- headscale auth register --user donald --auth-id YOUR_AUTH_ID
kubectl exec -n headscale deployment/headscale -- headscale nodes list
```

Register a second device under the same user and test communication between
their tailnet addresses. Users and auth keys are deliberately not recreated on
each Ansible run. Use the CLI through `kubectl exec`; no public admin UI is installed.

## 7. Backups and Recovery

Back up the complete `/var/lib/headscale` volume, including the SQLite database
and Noise private key, using a consistent database backup or a snapshot taken
while Headscale is stopped. Copying only the live `db.sqlite` file may omit
transactions in its WAL. Store backups outside the storage failure domain.
Keep the Ansible configuration and policy alongside your recovery documentation.

Replicated storage is not a backup. Test restore and node-loss recovery before
depending on the service. Headscale remains single-replica even when the storage
is replicated. Never increase the replica count to make SQLite highly available.

For image upgrades, follow Headscale's supported release-by-release upgrade
path and back up first; a database migration may prevent simply downgrading the
image. A deployment restart can interrupt coordination while clients reconnect.

References: [Headscale configuration](https://github.com/juanfont/headscale/blob/v0.29.4/config-example.yaml),
[reverse proxy requirements](https://headscale.net/stable/ref/integration/reverse-proxy/),
[device registration](https://headscale.net/stable/usage/getting-started/),
[SQLite WAL restrictions](https://www.sqlite.org/wal.html).
