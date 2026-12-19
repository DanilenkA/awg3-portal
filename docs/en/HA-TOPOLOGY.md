# portalAWG3 HA topology

[Русский](../HA-TOPOLOGY.md) · English

The document describes the deployment assembled from `portalawg3-<version>-ha-bundle.tar.gz`. Installation: [HA-INSTALL.md](HA-INSTALL.md), upgrade: [HA-UPGRADE.md](HA-UPGRADE.md), agent: [HA-AGENT.md](HA-AGENT.md), operations: [HA-RUNBOOK.md](HA-RUNBOOK.md), acceptance: [HA-ACCEPTANCE.md](HA-ACCEPTANCE.md). The single-node installation is described in [INSTALL.md](INSTALL.md) and does not require HA components.

## 1. What is part of the product

| Layer | Provided by | What the portal does |
| --- | --- | --- |
| Two portal nodes, web/API active/active | product | sessions, limits, idempotency and SSE in PostgreSQL |
| Data plane active/backup, lease and `epoch` | product | one interface owner, the second node waits |
| `portal-agent`: daemons, nftables, host NAT shim, policy routing | product | fixed operations over a Unix socket |
| Data VIP, keepalived | product: portalawg3 owns the VIP and moves it; keepalived executes | health/lease markers, one VIP per interface group |
| Angie with two upstreams | customer | configuration example; the portal does not generate it |
| Cloudflare Tunnel (`cloudflared`) | customer | a connector on each node proxies to the portal's local loopback port |
| NLB web, public IP, BGP, DNS, path to the VIP | customer | nothing; it does not check the path to the VIP |
| HA PostgreSQL: Patroni + etcd + HAProxy + VIP | customer | writer endpoint, reconnection, locks, `LISTEN` |
| Power fence, IPMI, Proxmox | customer | calls the hook, shows the result; does not power off the node itself |

The portal does not manage the public IP, NLB, DNS or routers. The data VIP and data plane are its zone; the external path to this VIP is the customer's zone.

## 2. Diagram

```text
        клиенты VPN                       браузер/API
             |                                 |
  port mapping заказчика:             NLB: TLS, один vhost
  NLB port mapping, router            два upstream, HTTP
  forward или Proxmox nftables                |
             |                        +-------+-------+
     data VIP (keepalived)            |               |
             |                   node-a:8080     node-b:8080
   +---------+---------+
 N1: agent, awg0..N  N2: agent
   +---- data plane ----+
   active/backup
   +---- PostgreSQL (Patroni/HAProxy/VIP) ----+
             approver leader (N1 или N2)
```

Both nodes work with one database. The web layer is active/active: a request can arrive at either node. The data plane is active/backup: only the owner brings up an interface. The web path and the data path do not intersect: NLB does not see peer UDP, and the data VIP does not participate in web balancing. Web ingress can be NLB/Angie or Cloudflare Tunnel; external and internal ingress can work simultaneously on one public hostname (external DNS is Cloudflare, internal split-horizon DNS is Angie/NLB), both lead to the portal's local HTTP listener.

## 3. Components and ports

| Component | Where | Port/socket | Privileges |
| --- | --- | --- | --- |
| `portal` | both nodes | `8080/tcp` (loopback or internal network) | DB; `CAP_NET_ADMIN`/`CAP_NET_RAW` for the nftables firewall, no DNAT/routes |
| `approver` | both nodes, one leader | outbound HTTPS to Telegram | DB, bot token |
| `portal-agent` | both nodes | `/run/portalawg3/agent.sock` (0600) | root: `CAP_NET_ADMIN`, `CAP_NET_RAW`, `CAP_CHOWN`, `CAP_DAC_OVERRIDE`, `CAP_FOWNER`; TUN, DNAT/SNAT, nftables shim, routes |
| Angie | both nodes or a separate node | `8080/tcp` to the portal, `443/tcp` outward | network, TLS |
| NLB web | customer deployment | `443/tcp` outward, two upstreams `:8080` | customer |
| keepalived | both nodes | VRRP (IP protocol 112), unicast over the control network | network, VRRP |
| `amneziawg-go` | owner only | interface UDP port, for example `63330` | through the agent |
| PostgreSQL | customer deployment | `5432/tcp` through the HAProxy writer, without PgBouncer | — |
| Patroni REST | customer deployment | `8008/tcp` | — |

Ports `8080` and `5432` are not exposed outward. Only the customer's web ingress faces outward: Angie/NLB or Cloudflare Tunnel (`cloudflared`). Interface UDP ports are available only through the data VIP. VRRP runs over a separate control network, not the peer-facing one.

Roles `approver` and `background` are singletons through a `role_leases` row with a TTL: it is the source of truth. On each tick the leader verifies ownership (`Verify` by `role + node_id + epoch`), renews the lease (`Heartbeat`) and releases it (`Release`) only with its own epoch; losing the row or epoch causes an immediate step down and a `cluster.role.lost` audit event. The session advisory lock remains only as a speed-up for normal handover: a dead backend can hold it for hours, and it does not block the move.

## 4. Web/API active/active

- Web ingress chooses `PORTAL_WEB_INGRESS`. Default is `vip`: `PORTAL_HA_VIP_WEB` is required, keepalived moves the web VIP. `nlb`: the external load balancer goes to the node addresses `:8080`, a web VIP is not needed (if set, it is the expected NLB address for the "Cluster" screen). `cloudflared`: the panel listens on loopback, a Cloudflare Tunnel connector on each node faces outward. Inside the deployment, Angie/NLB can work at the same time: Angie on the node proxies to the same loopback port, NLB balances between the nodes; if NLB goes directly to the portal, `nlb` mode with the node address is used, and `cloudflared` is pointed at the same address. `loopback`: the panel is on loopback only, there is no external ingress. In `cloudflared` and `loopback`, `PORTAL_HTTP_ADDR` must be a loopback address, otherwise the portal does not start. The portal does not program the web address in any mode; keepalived moves only the data VIP.
- Both nodes keep sessions, the CSRF key, login limits and idempotency keys in PostgreSQL; no separate replication between nodes is needed.
- `pg_notify('portal_changes', ...)` and `LISTEN portal_changes` pass SSE events between nodes. Each node needs a direct connection to PostgreSQL.
- Angie uses two upstreams and passive checks. The community version has no active checks: `upstream_probe` is a PRO feature. A dead node is noticed by the first failed request, `max_fails=1 fail_timeout=10s` takes it out of rotation.
- Drain: the node answers `/readyz` with 503, waits `PORTAL_HA_DRAIN_DELAY`, closes SSE and only then the HTTP server. This gives Angie time to take the node out.
- `proxy_next_upstream` does not retry POST/PATCH (`non_idempotent` is disabled): the client makes a safe retry through `Idempotency-Key`.

## 5. Data plane active/backup

- One interface is one owner. The owner starts `amneziawg-go`, applies the firewall, holds the lease with `epoch` and the VIP. The second node is standby without daemons.
- Lease acquisition happens in a transaction with `pg_advisory_xact_lock` and `FOR UPDATE`; `epoch` increases on every owner change.
- Before `AddPeer`, `RemovePeer`, `Apply`, `Restart` and `Stop`, the owner compares `epoch` with the database. If it has grown, that is `fencing`, and the daemons stop.
- Lease renewal: every 10 s, TTL 30 s (safe). One missed renewal is harmless, two in a row let the second node take the interface.
- When the database is unavailable, the owner moves to `unsafe`: daemons keep running, changes are not applied, no new owner appears. The lease marker is no longer updated, so after the keepalived freshness window expires, keepalived goes to FAULT and withdraws the VIP. An address without a confirmed lease is not held.
- The data VIP belongs to a group of interfaces (`data_vips`), not to an interface: a group of one is the previous address per interface, interfaces outside groups share the common `PORTAL_HA_VIP_DATA`. A group's address cannot match the effective address of another group or the common default; intersections with tunnel subnets are rejected by the API.

### Status and observability

- The lease owner publishes the interface's actual runtime to `interface_node_state`: `running`, `pid`, `listen_port`, `peer_count`, `vip`, `lease_epoch`. The observation time `runtime_observed_at` is set by PostgreSQL, not by the node clock.
- Any node, including standby, reads the lease owner's row. Its saved `interfaces.status` no longer substitutes for the state in HA.
- `stale` is set when the row is missing, the row's `lease_epoch` does not match the lease epoch, or the observation is older than `PORTAL_HA_STATUS_STALE_AFTER` (default 30 s). When stale, runtime is zero, `running=false`, and `staleReason` holds the reason.
- SSE publishes `cluster`, `interfaces` and `nodes` when runtime changes. The transition to `stale` has no separate event: no one is left to write at that moment, so the panel shows it via a 15-second fallback poll.

## 6. VIP and keepalived

| Path | Purpose | Who moves it |
| --- | --- | --- |
| NLB web | WebUI termination: one URL/vhost, TLS, two upstreams `node:8080` | customer (NLB); a VIP on the nodes is not needed |
| data VIP | interface UDP ports | portalawg3 through keepalived, by lease and dataplane markers; one address per interface group |
| external port mapping | UDP delivery to the data VIP: NLB port mapping, router port forward, Proxmox nftables | customer; the owner does not choose |

- The VIP is owned by portalawg3: only portalawg3 moves it, automatically in disaster scenarios or through the Web UI (update/reboot/drain/failover). There is no external control plane for the VIP. NLB, the router and Proxmox only map a port to the VIP.
- The VIP can be in a different subnet than the upstream; the upstream can be without a VIP. The external device maps the port to the VIP, not to the node address.
- The portal writes `lease-<vip>.ok` after renewing the lease and removes the marker on lease loss, fencing, drain or shutdown.
- `portal-agent` writes `dataplane-<vip>.ok` while the daemons are alive, the link is UP, the UDP port is listening and the VIP is present on the node.
- `vrrp_script` checks marker freshness. `--lease` takes its window from `PORTAL_HA_RENEW_INTERVAL` (two intervals, 20 s by default), `dataplane` uses 15 s.
- The lease script runs without `weight`: zero weight means FAULT after `fall` failures, not a priority reduction. `init_fail` keeps the instance in FAULT until the first fresh marker, so the VIP does not come up at start. `dataplane` remains a priority hint (`weight 10`, base 90).
- `notify_fifo` is read by `portal-agent`; MASTER/BACKUP/FAULT transitions are visible on the "Cluster" screen. `notify-state.sh` only writes to the log and does not touch services.
- VRRP runs unicast over the control network (`unicast_src_ip`/`unicast_peer`), not over the peer-facing network. One `vrrp_instance` is one address; an interface group shares one instance, different addresses give different instances.
- The VIP must not stay on a node with a dead HAProxy: HAProxy health is an external role. Without it, the portal loses the DB even though Patroni is alive.

### Data VIP as an interface group (1.4.0)

The address belongs to a `data_vips` group, with membership in `data_vip_members`. A group with one interface is the previous variant A and works as in 1.2.0.

- Ownership is derived: a node owns the address only when it owns the lease of all members. There is no separate group lease. `ClaimGroup` takes the member rows in one transaction; partial ownership does not exist.
- `lease-<vip>.ok` is one file per address and an AND over the members: all members on one node, enabled, lease renewed, no standby/stopped/fencing/draining. `lost` removes the marker immediately, `degraded` after a 60 s backoff; after five failures, automatic attempts stop until `POST /data-vips/{id}/retry`.
- `dataplane-<vip>.ok` is also an AND over the members: a crashed daemon of any member removes the marker, keepalived lowers the priority (`weight 10`) and the address leaves. The portal withdraws the address through the lease marker, not the dataplane script itself: zero weight would loop the start.
- On a split (members on different nodes), the address is not served: the marker is removed, `/cluster` shows `split` and an alert. The node that owns part waits a grace period of 2× `PORTAL_HA_RENEW_INTERVAL` and releases its members, the neighbour takes the whole group. The manual action is group failover; there is no "hand to node X" button.
- The portal sends the group membership in every `activate` (`vipGroups`); the agent compares the address, uplink and member list with `ha-network.yml`. A mismatch is `validation_failed` with the `data_vips[i]` field, the `/cluster` topology shows `topologyMismatch`.
- File format is `version: 3` with a `data_vips` block (see `network.example.yml`). Versions 1 and 2 are read as before; duplicate addresses between their blocks are an error.
- Keepalived: `virtual_router_id` is unique in the L2 segment, one address is one instance, `virtual_ipaddress` on the group's uplink. `check-ha-templates.sh` checks VRID and address uniqueness.

### Placement groups and a shared lease-unit (1.4.0)

A placement group (`placement_groups`, `placement_group_members`) keeps a set of interfaces on one node but does not create a shared address: each member keeps its own data VIP. An interface belongs to at most one placement group (PK on `interface_id`).

- Ownership of the set is atomic: `ClaimPlacement` takes the lease of all members in one transaction with a single `epoch`. There is no separate group lease; partial ownership does not exist.
- The claim set is the transitive closure of placement groups and data VIP groups. An interface can be a member of both a data VIP group and a placement group: the intersection is allowed, both groups become one lease-unit.
- One node serves the whole unit: all members of the placement group and all members of the associated data VIP group, including interfaces that the operator did not select in the current dialog.
- An incomplete unit (a member is disabled, desired down or without a lease) and a split (members on different nodes) withdraw addresses of all members. After a grace period of 2× `PORTAL_HA_RENEW_INTERVAL`, the node releases its leases, the neighbour takes the whole unit.
- The panel warns about the intersection in both dialogs before preflight and submit: "These groups will be merged into one lease-unit: all interfaces will be served by one node". While the data VIP group has one member, the warning shows the condition: the merge starts with the second member.

### Fence: softdog and power fence

`softdog` is a local watchdog: it reboots a hung node if the kernel stops responding. It does not replace power fence and does not close a network partition: when the network breaks, both nodes are alive and softdog does not fire.

Recommendation (the decision to enable it has not been made yet): softdog + lease/FAULT as an additional layer, power fence (IPMI/Proxmox) for strict split-brain. Split-brain VRRP on an L2 break is not excluded: there is no quorum on two nodes. The lease reduces the risk of two data planes, but without power fence the risk remains.

## 7. Policy routing and NAT shim

For each interface the agent sets `fwmark`, the table number and routes for peer networks. The `ip rule` by mark sends peer traffic to the right TUN, not to the node's default route.

```text
ip rule add fwmark 20011 lookup 20011 priority 20011
ip route add 198.51.100.0/24 dev awg-a table 20011
ip route replace 192.0.2.0/24 dev awg-a            # top-level routes, main
```

Top-level `routes` from the inventory (`version: 2`) are installed into the main table with `protocol 200`: they match a packet for which the policy table has no route, and LAN traffic that goes without a mark. This replaces manual `ip route replace` on the nodes. The agent does not overwrite a foreign main route with the same prefix and removes only its own on `deactivate` (by `protocol 200`).

The NAT shim lives in the `nftables` table `awgportal_shim` only on the owner: DNAT `VIP:port` to `primary_ip:port`, SNAT of the return flow. The peer sees the VIP, not the node address. The agent passes rule counters to the portal; the "Cluster" screen shows them as observability, not control.

The portal policy (zones and rules) is a separate table `inet awgportal`. It also belongs only to the owner: on lease loss and fence after drain, on interface stop/retire, the portal removes the table if no active interface remains on the node. While at least one interface is alive, the table stays so that its rules are not lost; cleanup does not touch foreign or shared tables. After reboot the table is not restored: only the owner installs it.

The LAN scenario is expressed by the same table, without host rules on the nodes. The WAN zone `wg-routers` gets allow rules without an egress zone, and the compiler puts into `forward`:

```text
iifname "wg-routers" ip daddr 192.0.2.0/24 counter accept
iifname "wg-routers" ip daddr 203.0.113.0/24 counter accept
```

This way `198.51.100.0/24` reaches the sites through `wg-routers`. Egress rules of the WAN zone are not compiled: an incoming interface has no second zone for egress. The final drop remains.

NAT in this scheme masquerades the tunnel prefix behind the WAN zone but does not touch addresses that live behind the LAN: `except` in the rule turns into `ip daddr != { 192.0.2.10/32, 192.0.2.11/32 } masquerade`. The egress zone of NAT can also be a mesh or client zone: this is NAT between tunnels.

Examples: `deploy/ha/host-shim/README.md` and `deploy/ha/host-shim/nftables.example`. Rules are not configured by hand: the agent rebuilds them on `activate` and removes them on `deactivate`.

## 8. PostgreSQL: Patroni, HAProxy and VIP

HA PostgreSQL is required for production. A single PostgreSQL is a test deployment only: it is a single point of failure. The portal receives only a DSN; backup, failover, quorum and DB monitoring are the customer's responsibility.

The portal connects to the HAProxy writer endpoint `:5432` with `target_session_attrs=read-write`; only the primary accepts writes.

| Requirement | Why |
| --- | --- |
| Patroni 3+ with etcd, `synchronous_mode` and `required` watchdog | RPO 0 and protection against two primaries; without this, diverged data is possible |
| HAProxy health check against Patroni `/primary` | `/master` is a de facto alias, not a documented contract |
| `timeout client/server` ≥ 60 s, for the lock/listen backend 1 h | HAProxy must not break an idle lock and `LISTEN` |
| TCP keepalive and a direct connection for `LISTEN`/lease | PgBouncer breaks `LISTEN` and session advisory locks |
| `on-marked-down shutdown-sessions` | on primary change the leader loses the lock, standby takes it |
| HAProxy health check on the VIP | the VIP does not stay on a node with a dead HAProxy |

PgBouncer is not supported: transaction pooling is incompatible with `LISTEN` and session advisory locks, session pooling has not been tested with the product. A direct DSN to PostgreSQL or HAProxy is required.

## 9. Availability and RTO

The product is operated in several production deployments. In the largest known production deployment: about 200 peers on four interfaces; cross-address routing between networks with access groups through the portal firewall runs in production, and issues found during acceptance have been fixed.

99.9% availability (8.76 h/year) is a projected estimate for normal operation, not a guarantee. It is achieved with HA PostgreSQL, power fence, a verified external path to the data VIP, working web ingress (Angie/NLB or Cloudflare Tunnel) and adherence to the runbook; without these conditions the result is not guaranteed. The table below gives design RTO calculations, not measured promises.

The table below gives design RTO calculations, not measured promises.

| Event | Web RTO | Data plane RTO | RPO |
| --- | --- | --- | --- |
| portal process crashed | 1–10 s | 0 | 0 |
| web node lost | 3–10 s | 0 | 0 |
| data plane owner node lost | 3–10 s | 30–60 s safe, 15–35 s fast | 0 (DB), statistics ≤ 30 s |
| daemon crashed, portal alive | 3–10 s | 15–40 s | 0 |
| Patroni failover | 10–30 s | 0 (lease `unsafe`) | 0 sync / >0 async |
| update failed | 0 (the other node) | 0 with standby-first | 0 |

15–30 s is the peer reconnection time after the path returns: `PersistentKeepalive` 16–30 s plus handshake. A full data plane failover includes detection (TTL), VIP movement and daemon start, hence 30–60 s safe and 15–35 s fast. Time to first handshake is an acceptance metric, not a promise.

### Lifecycle operation states

`pending → draining → installing → verifying → completed` for an update; `rolling-back` instead of `installing` for rollback, `rebooting` instead of installing for reboot. `failed` is an error, `cancelled` is a separate terminal state for the operator's decision. While a node performs an operation, the `cluster_operations` row stores `executorId`, `executorEpoch` and `leaseExpiresAt` (TTL 30 s, heartbeat 10 s); every state write is conditional on this pair, so a process that lost its lease changes nothing. The stale sweep on the background leader closes a missing node's operation as `failed`/`cancelled` and bumps the epoch; `rebooting` is closed only after `started_at + RebootTimeout + 2 minutes`, so a normal reboot is not counted as a failure. Details are in HA-UPGRADE.md, section "Operation cancellation and fail-stale".

## 10. Failure matrix

| # | Failure | Detection | Automation |
| --- | --- | --- | --- |
| 1 | Portal process crashed | Angie `max_fails` | yes |
| 2 | Web node lost | VRRP + Angie | yes |
| 3 | Data plane owner node lost | VRRP + lease TTL | yes: the lease expires and standby takes it; an unfinished failover operation does not hold a reservation for an offline target; manual failover is via the API |
| 4 | Daemon crashed, portal alive | health file | yes, the owner releases the lease |
| 5 | Agent crashed | health ages 15 s; runtime stale after `PORTAL_HA_STATUS_STALE_AFTER` | partially: daemons live, the VIP leaves, status is honestly `stale` |
| 6 | Patroni failover | pgx errors, 503 | Patroni |
| 7 | DB completely unavailable | 503 | no; the data plane lives |
| 8 | Asymmetric partition to the DB | lease is not renewed | operator |
| 9 | VRRP split-brain | two MASTERs | no; power fence. Softdog does not cover a partition |
| 10 | PostgreSQL split-brain (async) | two writers | Patroni sync + watchdog |
| 11 | HAProxy on the VIP died | HAProxy health | yes, with `chk_haproxy` |
| 12 | Angie on web ingress died | `chk_angie` | yes |
| 13 | Approver leader died | lease is not renewed and expires after the 15 s TTL | yes: standby takes the role by `epoch+1`; the advisory lock of a dead backend does not block the move |
| 14 | Update failed | health/version | rollback |
| 15 | Clock drift > TTL/3 | lease deadline | NTP; the deadline is calculated by the DB `now()`, drift causes a false fence |
| 16 | `secret.key` mismatch | canary | node does not start |
| 17 | Operation executor node disappeared | lease expired + offline grace | yes: stale sweep closes as `failed`/`cancelled`, epoch revoked |
| 18 | Operator cancelled the update | `cancelRequestedAt` | yes, before the agent call; in `installing` best-effort and manual rollback |

## 11. Boundaries

1. The portal does not manage NLB, the public IP, BGP, DNS or the path to the data VIP.
2. The portal does not configure Angie, Patroni, HAProxy or the PostgreSQL VIP. keepalived is installed from the example, but the decision to own the data VIP is made by portalawg3: external devices only map a port to the VIP.
3. The portal does not power off and does not replace an external fence. Softdog is a local watchdog, not power fence; the decision to enable it has not been made yet.
4. Angie community has only passive checks; active checks require PRO.
5. PgBouncer is not supported: transaction pooling breaks `LISTEN` and session locks, session pooling has not been tested.
6. The VIP can stay on a node with a dead HAProxy if an external health check is not configured; web availability in this case is not guaranteed.
7. Automatic lease takeover after the TTL works without a separate flag, so without power fence the split-brain risk remains; power fence is recommended but not included in the delivery.
8. 99.9% availability is a projected estimate for normal operation, not a guarantee: it depends on HA PostgreSQL, power fence, the external path to the data VIP and web ingress. The product runs in several production deployments; in the largest known one, about 200 peers on four interfaces, cross-address routing with access groups through the portal firewall is in production.

## 12. What to read next

- [HA-INSTALL.md](HA-INSTALL.md): step-by-step installation of two nodes.
- [HA-UPGRADE.md](HA-UPGRADE.md): upgrade through standby, rollback.
- [HA-AGENT.md](HA-AGENT.md): `portal-agent`, socket, privileges, commands.
- [HA-RUNBOOK.md](HA-RUNBOOK.md): operations: status, drain, failover, DB, fence.
- [HA-ACCEPTANCE.md](HA-ACCEPTANCE.md): checks before putting into operation.
