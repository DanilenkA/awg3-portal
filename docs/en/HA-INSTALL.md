# Installing the HA deployment from a bundle

[Русский](../HA-INSTALL.md) · English

Guide for the administrator who installs two portal nodes behind Angie with a shared PostgreSQL. For a single-node installation, see [INSTALL.md](INSTALL.md); it does not require `portal-agent`, keepalived or a VIP. For topology and boundaries, see [HA-TOPOLOGY.md](HA-TOPOLOGY.md); for operations, see [HA-RUNBOOK.md](HA-RUNBOOK.md).

Tested combination: Ubuntu 24.04, systemd, nftables, PostgreSQL 18, Angie/nginx-compatible config, keepalived 2.2. Other versions have not been tested.

## 1. What is in the HA bundle

`portalawg3-<version>-ha-bundle.tar.gz`, containing the directory `portalawg3-<version>-ha/`:

| Path | Purpose | Where to install |
| --- | --- | --- |
| `bin/portal`, `bin/approver` | the same binaries as in the single bundle | `/opt/portalawg3/releases/<version>/bin/` |
| `bin/amneziawg-go` | AmneziaWG userspace daemon | same place |
| `bin/portal-agent` | node privileged service | `/opt/portalawg3/releases/<version>/bin/` |
| `frontend/` | built SPA | `/opt/portalawg3/frontend/` |
| `deploy/env.example` | portal variables | template for `/etc/portalawg3/portal.env` |
| `deploy/portalawg3.service` | portal unit | `/etc/systemd/system/` |
| `deploy/portalawg3-approver.service` | bot unit | `/etc/systemd/system/` |
| `deploy/portalawg3-agent.service` | agent unit | `/etc/systemd/system/` |
| `deploy/portalawg3-update-check.*` | daily release source check | `/etc/systemd/system/` |
| `deploy/ha/` | keepalived, Angie, inventory, host-shim | `/usr/local/share/portalawg3/deploy/ha/` or next to the unpacked bundle |
| `deploy/telegram-bot.yaml`, `deploy/bot/avatar.png` | bot profile | `/usr/local/deploy/` |
| `docs/HA-*.md` | this documentation | `/usr/local/share/portalawg3/docs/` |

Not in the bundle: `secret.key`, `db.dsn`, the bot token, the release private key, certificates, PostgreSQL and IdP passwords. The administrator puts all of these on the node. `release-key.asc` sits next to the archive in `dist/`, not inside it.

## 2. Requirements

| Component | Requirement |
| --- | --- |
| Nodes | two VMs or bare-metal nodes, Ubuntu 24.04, systemd, nftables, `/dev/net/tun` |
| Portal | the same version and schema on both nodes |
| PostgreSQL | **HA PostgreSQL is required for production**: Patroni 3+ with etcd and an HAProxy writer on `:5432` (or a managed HA cluster). A single PostgreSQL is a test deployment only: it is a single point of failure. The portal receives only a DSN; backup, failover, quorum and DB monitoring are the customer's responsibility |
| PgBouncer | not supported: transaction pooling breaks `LISTEN` and session advisory locks; a direct DSN to PostgreSQL is required |
| `PORTAL_SECRET_KEY` | the same key on both nodes; if they differ, the node does not start |
| Schema | within the `RELEASE.json` range; `PORTAL_SCHEMA_MAX` not above the binary's ceiling. Bundle 1.6.2 requires schema 33: migration `00033` (`peers.extra_endpoint`, CHECK with approval) shipped in 1.6.0, and 1.6.2 has no new migrations; `portal migrate` raises `cluster_meta.schema.max` |
| NTP | both nodes synchronized; drift greater than TTL/3 gives red status |
| Control network | VRRP and `ip rule` over a separate interface, not the peer-facing one |
| Shared storage | one path to artifacts on both nodes (S3 later) |
| Power fence | IPMI/Proxmox at the customer; without it split-brain is not covered. Softdog is a local watchdog, not a replacement for fence (see §7) |
| NLB/DNS | web ingress is Angie/NLB with two upstreams or Cloudflare Tunnel (`cloudflared`); external and internal ingress can work simultaneously on one public hostname; the UDP path to the data VIP is port mapping, port forward or customer nftables. The portal does not check this path |

Ports: the portal's `8080/tcp` is internal network only; IP protocol 112 (VRRP) is control; interface UDP ports are exposed only through the data VIP; `5432/tcp` goes only to HAProxy, without PgBouncer.

## 3. Preparing both nodes

```bash
sudo useradd --system --home /var/lib/portalawg3 \
  --shell /usr/sbin/nologin portalawg3
sudo install -d -m 0750 -o root -g portalawg3 /etc/portalawg3
sudo install -d -m 0755 -o root -g root /opt/portalawg3/releases
sudo install -d -m 0755 -o root -g root /opt/portalawg3/frontend
sudo install -d -m 0755 -o root -g root /usr/local/deploy
sudo install -d -m 0755 -o root -g root /usr/local/lib/portalawg3
sudo install -d -m 0700 -o portalawg3 -g portalawg3 /var/lib/portalawg3
sudo install -d -m 0700 -o root -g root /var/lib/portalawg3-agent
sudo install -d -m 0750 -o root -g portalawg3 /run/portalawg3
```

Secrets are placed with mode `0600` and owner `portalawg3`:

```bash
sudo install -m 0600 -o portalawg3 -g portalawg3 db.dsn /etc/portalawg3/db.dsn
sudo install -m 0600 -o portalawg3 -g portalawg3 secret.key /etc/portalawg3/secret.key
sudo install -m 0600 -o portalawg3 -g portalawg3 telegram.token /etc/portalawg3/telegram.token
sudo install -m 0644 -o root -g root release-key.asc /etc/portalawg3/release-key.asc
```

`portal.env` and `approver.env` are `0600 root:root`: systemd reads them before dropping privileges. The portal itself reads the other secrets as `portalawg3`; `ReadSecretFile` requires mode `0600`, and the process cannot open a `root:root` file. `agent.env` is `0640 root:portalawg3` and contains no secrets.

`portal-agent` runs as root with a limited set of capabilities (`CAP_NET_ADMIN`, `CAP_NET_RAW`, `CAP_CHOWN`, `CAP_DAC_OVERRIDE`, `CAP_FOWNER`) and manages TUN, DNAT/SNAT, the nftables shim and routing. `portalawg3` has `CAP_NET_ADMIN`/`CAP_NET_RAW` for the firewall manager (nftables stage 2), but does not manage DNAT/SNAT or routes.

`secret.key` is generated once and copied to both nodes. Without it, peer private keys in the database cannot be read; a backup of the key is mandatory.

## 4. Installing binaries and units

```bash
tar -xzf portalawg3-<версия>-ha-bundle.tar.gz
cd portalawg3-<версия>-ha
sha256sum -c SHA256SUMS
bin/portal -version
bin/portal-agent -version
```

One version is expected in both outputs and `protocol 1` from the agent. The signature is verified against `SHA256SUMS.sig` and `release-key.asc` from `dist/`:

```bash
gpg --import /path/to/dist/release-key.asc
gpg --verify /path/to/dist/SHA256SUMS.sig /path/to/dist/SHA256SUMS
```

Layout:

```bash
VER=<версия>
sudo install -d -m 0755 /opt/portalawg3/releases/$VER/bin
sudo install -m 0755 bin/portal bin/approver bin/amneziawg-go bin/portal-agent \
  /opt/portalawg3/releases/$VER/bin/
sudo rm -rf /opt/portalawg3/frontend/*
sudo cp -a frontend/. /opt/portalawg3/frontend/
sudo find /opt/portalawg3/frontend -type d -exec chmod 0755 {} +
sudo find /opt/portalawg3/frontend -type f -exec chmod 0644 {} +

sudo install -m 0644 deploy/portalawg3.service deploy/portalawg3-approver.service \
  deploy/portalawg3-agent.service deploy/portalawg3-update-check.service \
  deploy/portalawg3-update-check.timer /etc/systemd/system/
sudo install -d -m 0755 /usr/local/share/portalawg3
sudo cp -a deploy /usr/local/share/portalawg3/deploy
sudo cp -a docs /usr/local/share/portalawg3/docs

sudo ln -sfn /opt/portalawg3/releases/$VER/bin/portal /usr/local/bin/portal
sudo ln -sfn /opt/portalawg3/releases/$VER/bin/approver /usr/local/bin/approver
sudo ln -sfn /opt/portalawg3/releases/$VER/bin/amneziawg-go /usr/local/bin/amneziawg-go
sudo ln -sfn /opt/portalawg3/releases/$VER/bin/portal-agent /usr/local/bin/portal-agent
sudo systemctl daemon-reload
```

The `portal-agent` symlink is mandatory: the unit starts `/usr/local/bin/portal-agent`, not the file in the release directory.

## 5. Portal configuration

`/etc/portalawg3/portal.env` is assembled from `deploy/env.example`. Minimum for HA node A:

```dotenv
PORTAL_HTTP_ADDR=192.0.2.11:8080
PORTAL_METRICS_ADDR=127.0.0.1:9090
PORTAL_DB_DSN_FILE=/etc/portalawg3/db.dsn
PORTAL_SECRET_KEY_FILE=/etc/portalawg3/secret.key
PORTAL_SPA_DIR=/opt/portalawg3/frontend

PORTAL_HA_ENABLED=true
PORTAL_WEB_INGRESS=vip
PORTAL_NODE_ID=node-a
PORTAL_HA_PEERS=node-b
PORTAL_HA_LEASE_TTL=30s
PORTAL_HA_RENEW_INTERVAL=10s
PORTAL_HA_STATUS_STALE_AFTER=30s
PORTAL_HA_DRAIN_DELAY=15s
PORTAL_HA_AGENT_SOCKET=/run/portalawg3/agent.sock
PORTAL_HA_HEALTH_DIR=/run/portalawg3/health
PORTAL_HA_VIP_WEB=192.0.2.10
PORTAL_HA_VIP_DATA=198.51.100.10
PORTAL_SCHEMA_MAX=32
PORTAL_UPDATE_URL=
```

On node B, change `PORTAL_HTTP_ADDR`, `PORTAL_NODE_ID=node-b` and `PORTAL_HA_PEERS=node-a`. Everything else matches. `PORTAL_HA_VIP_DATA` is the internal data plane VIP; the customer provides the path to it. `PORTAL_HA_STATUS_STALE_AFTER` is the age of the published runtime after which other nodes show `stale`; the value must be greater than `PORTAL_HA_RENEW_INTERVAL`.

### Web ingress modes

`PORTAL_WEB_INGRESS` selects how clients enter the panel:

| Mode | Requirements | Behavior |
| --- | --- | --- |
| `vip` (default) | `PORTAL_HA_VIP_WEB` is required | keepalived moves the VIP, the portal shows the address on the "Cluster" screen |
| `nlb` | web VIP is not needed; if set, it is the NLB address | the external load balancer goes to the node addresses, the portal shows the mode and ingress address |
| `cloudflared` | `PORTAL_HTTP_ADDR` is loopback only; web VIP is empty | the panel listens on loopback, only the tunnel connector goes outside |
| `loopback` | `PORTAL_HTTP_ADDR` is loopback only; web VIP is empty | the panel listens on loopback, there is no external ingress |

Without the variable, `vip` applies: a 1.2.0 installation continues to work without changes. In `cloudflared` and `loopback`, the portal does not start with `0.0.0.0` or a node address in `PORTAL_HTTP_ADDR`: this is a validation error, not a warning. For `cloudflared`, add the connector's loopback to `PORTAL_TRUSTED_PROXIES` (for example `127.0.0.1/32`), otherwise the audit keeps the connector address rather than the client's. `PORTAL_PUBLIC_URL` sets the address users open and works in all modes.

**Cloudflare Tunnel.** In `cloudflared` mode, the portal listens on loopback only; on each node `cloudflared` publishes one external hostname and proxies to `http://127.0.0.1:8080`. TLS terminates on the Cloudflare side. Add `127.0.0.1/32` and `::1/128` to `PORTAL_TRUSTED_PROXIES` for the local connector; for a connector in a container, add its address or a narrow subnet. The tunnel must not proxy `/metrics`.

**Cloudflare Tunnel + Angie/NLB at the same time.** The internal deployment can work simultaneously through Angie/NLB on the same public hostname: external DNS points to Cloudflare and `cloudflared`, internal split-horizon DNS points to Angie/NLB. Angie is installed on each node, listens on the internal address and proxies to the same `127.0.0.1:8080`, and NLB balances between Angie on both nodes. With `PORTAL_WEB_INGRESS=cloudflared`, the portal stays on loopback; `PORTAL_TRUSTED_PROXIES` lists the loopback addresses of Angie and `cloudflared`. If NLB goes directly to the portal, use `nlb` mode with the node address in `PORTAL_HTTP_ADDR`, and point `cloudflared` at the same address and add the connector source to trusted proxies.

`approver.env` gets the same `PORTAL_DB_DSN_FILE`, bot token, public URL, `PORTAL_HA_ENABLED=true`, `PORTAL_NODE_ID` (its own on each node), `PORTAL_HA_PEERS` and `PORTAL_APPROVER_METRICS_ADDR=127.0.0.1:9101`. Without `PORTAL_HA_ENABLED`, approver does not take the leader role and the second instance starts polling again. Approver is a singleton: leadership is determined by a `role_leases` row with a TTL, not by a session advisory lock. The second instance waits for the lease to expire and takes the role with `epoch+1`; the advisory lock only speeds up normal handover.

`PORTAL_UPDATE_URL` points to a directory with `SHA256SUMS`, the signature and archives. Empty disables the check and the update endpoints. Auto-install is disabled: the administrator starts the installation.

## 6. portal-agent configuration

`/etc/portalawg3/agent.env` (mode `0640 root:portalawg3`):

```dotenv
PORTAL_HA_NETWORK_CONFIG=/etc/portalawg3/ha-network.yml
PORTAL_NODE_ID=node-a
PORTAL_AGENT_CLIENT_UID=1001
PORTAL_AGENT_LOG_LEVEL=info
```

`PORTAL_AGENT_CLIENT_UID` is the uid of the `portalawg3` user (`id -u portalawg3`). The agent creates the socket for this uid and rejects everyone else. The other paths have defaults from `deploy/ha/agent.env.example`.

Inventory `/etc/portalawg3/ha-network.yml` is assembled from `deploy/ha/network.example.yml`:

```bash
sudo install -m 0640 -o root -g portalawg3 ha-network.yml \
  /etc/portalawg3/ha-network.yml
```

One block is one daemon and one UDP port. On node B, change `primary_ip` and the VIP addresses if they are tied to the node; the set of interfaces and ports matches.

```bash
sudo -u portalawg3 test -r /etc/portalawg3/ha-network.yml
sudo systemctl enable --now portalawg3-agent
systemctl status portalawg3-agent --no-pager
sudo ss -xl | grep agent.sock
```

The agent must start before the portal: the unit contains `Before=portalawg3.service`, and `ExecStartPost` waits up to 10 s for the socket to appear. If the agent does not start, the portal does not come up in HA mode.

## 7. keepalived

```bash
sudo install -m 0755 deploy/ha/keepalived/notify-state.sh.example \
  /etc/keepalived/notify-state.sh
sudo install -m 0755 deploy/ha/agent-health/portal-health-check.sh.example \
  /usr/local/lib/portalawg3/portal-health-check.sh
sudo install -m 0644 deploy/ha/keepalived/keepalived.conf.example \
  /etc/keepalived/keepalived.conf
sudo install -d -m 0755 /run/portalawg3/keepalived
sudo keepalived -t -f /etc/keepalived/keepalived.conf
```

Before starting, replace `192.0.2.x`, `198.51.100.x`, `203.0.113.x`, interface names (`eth0`, `eth1`, `eth2`) and `router_id` with real ones. On node B, `router_id` is different, `unicast_src_ip` is node B's address, `unicast_peer` is node A's address; the VIP addresses are the same.

Rule 1.4.0: one `vrrp_instance` per address, `virtual_router_id` unique in the L2 segment, `virtual_ipaddress` on the group's uplink. If several interfaces are served by one address, they still have one instance and one lease marker. Keep a `VIP → VRID → instance` table; `make test-ha-templates` checks that the example has no two instances with the same VRID or the same address.

```bash
sudo systemctl enable --now keepalived
ip -brief address show
```

On MASTER the VIPs are visible; on BACKUP they are not. `notify_fifo` is created by keepalived; the `/run/portalawg3/keepalived` directory must exist before start (the agent unit creates it, but check when starting manually).

The template contains one `vrrp_instance` per interface/data VIP. The lease script has no `weight`: with zero weight keepalived goes to FAULT after `fall` failures, and `init_fail` keeps it in FAULT until the first fresh `lease-<vip>.ok`. Therefore the address does not appear on a node without a confirmed lease. `dataplane-<vip>.ok` is only a priority hint (`weight 10`); it does not replace the lease.

**Web ingress and data VIP are different paths.** The mode is selected by `PORTAL_WEB_INGRESS`. Production web is usually `nlb`: one URL/vhost, TLS on NLB, two upstreams to nodes `:8080`, parallel HTTP requests. A web VIP is not needed for this scheme; if `PORTAL_HA_VIP_WEB` is set, it is the expected ingress address (for example, the internal NLB address), and the "Cluster" screen labels it as the NLB address, not as a VIP. If the installation uses a keepalived address for web, that is `vip` mode with a separate `vrrp_instance` outside the lease rule. Peer UDP goes only to the data VIP: NLB port mapping, router port forward or Proxmox nftables are transport/NAT, not web-LB.

For the second interface, add a second `vrrp_instance` with its own `vrrp_script` and one `virtual_ipaddress`. Write the same VIP in the interface through the panel (`Data VIP`) and in the `vips` of its entry in `/etc/portalawg3/ha-network.yml` on both nodes. One interface carries one data VIP. The VIP can be in a different subnet than the upstream; the external device maps the port to the VIP, not to the node address. The VIP is owned by portalawg3: only portalawg3 moves it (automatically in a disaster or through the Web UI: update/reboot/drain/failover); there is no external control plane for the VIP.

Placement group (1.4.0) keeps a set of interfaces on one node without creating a shared address. If an interface is in both a data VIP group and a placement group, the intersection is allowed: the nodes merge both groups into one lease-unit, and one node serves all their members, including interfaces that are not in the current dialog. The panel warns about this in both dialogs before preflight and submit; there is no prohibition on the intersection, but choose the membership with the merge in mind.

### Fence and softdog

`softdog` is a local watchdog: it reboots a hung node if the kernel stops responding. It does not replace power fence and does not close a network partition: when the network breaks, both nodes are alive and softdog does not fire.

Recommendation (the decision to enable it has not been made yet): softdog + lease/FAULT as an additional layer, power fence (IPMI/Proxmox) for strict split-brain. While there is no power fence, two data planes are possible during a partition; the lease reduces the risk but does not eliminate it.

## 8. Angie

```bash
sudo install -d -m 0755 /etc/angie
sudo install -m 0644 deploy/ha/angie/portal-upstream.conf.example \
  /etc/angie/angie.conf
sudo angie -t -c /etc/angie/angie.conf
sudo systemctl enable --now angie
```

The example is a complete config with `listen 8080` and two upstreams. TLS terminates on the customer's NLB; to terminate it on Angie, uncomment `listen 443 ssl` and the certificate paths. `max_fails=1 fail_timeout=10s` is a passive check, `proxy_buffering off` and `proxy_read_timeout 1h` are for SSE. In the scheme with simultaneous Cloudflare Tunnel, Angie on each node listens on the internal address (not the portal's loopback port) and proxies to `127.0.0.1:8080`; Angie rewrites client headers with the `$remote_addr` value, not `$proxy_add_x_forwarded_for`.

If Angie is not installed, the same file is checked by `nginx -t` (Angie is an nginx fork with a shared configuration language). Use Angie for production.

## 9. PostgreSQL, Patroni and HAProxy

HA PostgreSQL is required for production. A single PostgreSQL is a test deployment only: it is a single point of failure; 99.9% availability on such a deployment is not guaranteed (99.9% is a projected estimate for normal operation with HA PostgreSQL, power fence, a verified path to the data VIP and working web ingress). The portal receives only a DSN; backup, failover, quorum and DB monitoring are the customer's or the infrastructure team's responsibility.

Deployment requirements:

1. Patroni 3+ with etcd, `synchronous_mode` and `required` watchdog. Without a sync standby, RPO is greater than zero; without a watchdog, two primaries are possible.
2. HAProxy writer `:5432` with health check against Patroni `/primary` (not `/master`: `/master` is a de facto alias, not a documented contract).
3. `timeout client/server` ≥ 60 s; for the lock/listen backend, 1 h; TCP keepalive enabled; `on-marked-down shutdown-sessions`.
4. Direct connection for `LISTEN` and lease. PgBouncer is not supported: transaction pooling breaks `LISTEN` and session advisory locks, session pooling has not been tested with the product.
5. HAProxy health check on the VIP: the VIP must not stay on a node with a dead HAProxy.

Portal DSN:

```text
postgres://portalawg3@192.0.2.20:5432/portalawg3?sslmode=verify-full&target_session_attrs=read-write
```

The password is in `db.dsn` (mode `0600`) or in `PORTAL_DB_DSN_FILE`; it is not written in `portal.env`. The DSN must go directly to PostgreSQL or HAProxy, without PgBouncer.

## 10. Start order

1. PostgreSQL, Patroni, HAProxy: the writer responds.
2. `portalawg3-agent`: the socket is available.
3. `portalawg3`: `/readyz` returns 200.
4. `portalawg3-approver`: a leader has been elected.
5. keepalived: the VIP has appeared on one of the nodes.
6. Angie: the upstream sees both nodes.

```bash
for unit in portalawg3-agent portalawg3 portalawg3-approver keepalived angie; do
  systemctl is-active "$unit"
done
curl -fsS http://192.0.2.11:8080/healthz
curl -fsS http://192.0.2.11:8080/readyz
```

Cluster check (an administrator session is required):

```bash
curl -fsS -H "Cookie: portalawg3_session=..." http://192.0.2.11:8080/cluster
```

Expected: `mode: ha`, both nodes `online`, one owns interfaces, the other is standby. `GET /cluster` shows VIPs, roles and operations.

## 11. Checking two nodes

| Check | Expectation |
| --- | --- |
| `GET /cluster` on both nodes | identical node list, `mode: ha` |
| `/readyz` on both | 200 before drain |
| data VIP on MASTER | `ip -brief address` shows the VIP of each interface |
| data VIP on BACKUP | the VIP is absent |
| web ingress | NLB serves one URL; both upstreams respond on `:8080` |
| lease | an interface has one owner, `epoch` grows on movement |
| actual status | both nodes and the VIP show the same `running/pid/port/peers`, `stale=false` |
| stopping the agent on the owner | after `PORTAL_HA_STATUS_STALE_AFTER`, status is `stale`, `running=false`, the reason includes the age; after the agent starts, stale is cleared |
| schema | after `portal migrate`, `cluster_meta.schema.max` equals the applied schema |
| handshake | the peer connects through the data VIP, traffic flows |
| SSE | `/events` on both nodes, events travel between nodes |
| drain | `POST /cluster/nodes/{id}/drain` → 503, then SSE closes; undrain restores |
| failover | stopping the owner → the VIP and lease move, the handshake recovers |

Full checklist, status and measurements: [HA-ACCEPTANCE.md](HA-ACCEPTANCE.md).

### Upgrading through the Web UI

Agent 1.5.4 installs a release into `/opt/portalawg3/releases/<version>/bin/...` with explicit `0755`/`0644` permissions and, on a start or `/readyz` error, returns the previous release. The first move to 1.5.4 from the old agent 1.5.2/1.5.3 is done by installing `portal-agent` and the unit from the HA bundle 1.5.4 as described in "Upgrading portal-agent" in [HA-UPGRADE.md](HA-UPGRADE.md). Manual Web UI rollback supports the flat layout `releases/<version>/bin/...`; the nested release of an old installation is available only for automatic rollback after a failed update.

## 12. Moving from single-node to HA

1. Dump the database and `secret.key`; stop the single-node portal.
2. Install the HA bundle on the first node according to this guide, but with `PORTAL_HA_ENABLED=true` and `PORTAL_NODE_ID=node-a`.
3. Make sure the interfaces came up as standby; the lease is not taken yet.
4. Install the second node, check `GET /cluster`.
5. Move interfaces to the HA owner via `POST /interfaces/{id}/failover` or let the lease expire; check the handshake.
6. Enable keepalived and Angie only when both nodes respond.

The portal does not move data and does not change the schema during the move: the same database is used. The single-node profile remains working while `PORTAL_HA_ENABLED=false`.

## 13. Failures

| Symptom | Cause | Action |
| --- | --- | --- |
| Portal does not start: `PORTAL_NODE_ID` | HA is enabled without an id or with id `local` | set a stable id, not `local` |
| Portal does not start: agent socket | agent is not running or the uid does not match | `systemctl status portalawg3-agent`, `PORTAL_AGENT_CLIENT_UID` |
| Portal does not start: canary | `secret.key` differs | restore the shared key on both nodes |
| Portal does not start: `schema.max` | a migration was applied, the ceiling was not raised | `portal migrate` raises `cluster_meta.schema.max`; the old binary does not start on the new schema |
| VIP does not move | markers are stale, keepalived does not see the FIFO | `keepalived -t`, `ls -l /run/portalawg3/health`, keepalived log |
| Two MASTERs | L2/control network break | external power fence; softdog does not cover a partition; check unicast and the firewall for IP protocol 112 |
| No SSE between nodes | PgBouncer or a broken `LISTEN` | direct DSN, `change listener` log |
| `readyz` 503 after drain | the node is in `draining` | `POST .../undrain` |
| `undrain` finished with `failed 5 % node_offline` | race between undrain and heartbeat: the sweep saw the node not in `online` | retry undrain in 20–60 s. Restarting `portalawg3` does not help: the process keeps the operator's `draining` on start. SQL is not a supported path |
| Status `stale`, `running=false` | the owner does not publish runtime: the agent is stopped, the row is missing or has a foreign epoch | check the agent and the owner's lease, `PORTAL_HA_STATUS_STALE_AFTER`; see [HA-RUNBOOK.md](HA-RUNBOOK.md) |
| `sendmmsg: operation not permitted` on the owner | activation race: the reservation marker raises the VIP before the DNAT shim and the daemon, the peer's packet creates conntrack without DNAT, the reply after SNAT hits a `__nf_conntrack_confirm` clash. Fixed in 1.2.0 and confirmed by a live peer during failover: the agent installs the shim before starting daemons and removes conntrack entries of the activation window | check `nft list table inet awgportal_shim`, `conntrack -L` and the agent line `conntrack entries of the activation window were removed` |
| Update does not proceed | node is the owner, the approver leader or the only online node | choose a standby, see [HA-UPGRADE.md](HA-UPGRADE.md) |

## 14. Security

- The bundle has no secrets: only `*.example` templates. During installation, passwords, tokens and keys are placed separately with mode `0600` and owner `portalawg3`; `portal.env`/`approver.env` are `0600 root:root`, `agent.env` is `0640 root:portalawg3`.
- `secret.key` is one for both nodes and does not end up in the bundle, artifacts or logs.
- `portal-agent` runs as root with a limited set of capabilities and manages TUN, DNAT/SNAT, the nftables shim and routes; `portalawg3` has `CAP_NET_ADMIN`/`CAP_NET_RAW` only for the firewall manager and does not manage DNAT/SNAT. The agent unit includes `NoNewPrivileges`, `ProtectSystem=strict`, `ReadWritePaths` for releases/SPA/symlinks, `ProtectHome=read-only`, `RestrictNamespaces`, `RestrictAddressFamilies` and `UMask=0077`.
- The agent socket is `0600`, the portal uid is checked via `SO_PEERCRED`.
- The release public key (`release-key.asc`) is on the node, the signing private key is only with the release owner.
- Documentation and templates use documentation address ranges; real addresses and passwords do not end up in the repository.
