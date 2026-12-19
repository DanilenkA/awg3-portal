# HA-RUNBOOK: operating a two-node deployment

[Русский](../HA-RUNBOOK.md) · English

Daily checks and actions on failure. Installation: [HA-INSTALL.md](HA-INSTALL.md),
topology: [HA-TOPOLOGY.md](HA-TOPOLOGY.md), upgrade:
[HA-UPGRADE.md](HA-UPGRADE.md), acceptance:
[HA-ACCEPTANCE.md](HA-ACCEPTANCE.md).

Commands are run from the administrator's workstation. `NODE_A` and `NODE_B` are
node addresses, `BASE` is the web ingress (NLB, Angie, Cloudflare Tunnel, or VIP),
`IFACE` is the interface kernel name. Do not put passwords or tokens into commands:
the DSN is read from `db.dsn` and the session from a cookie.

## 1. Quick check

```bash
for h in "$NODE_A" "$NODE_B"; do
  ssh "$h" 'for u in portalawg3-agent portalawg3 keepalived angie; do
    printf "%s=%s " "$u" "$(systemctl is-active $u)"; done; echo;
    curl -sS -o /dev/null -w "readyz=%{http_code}\n" http://127.0.0.1:8080/readyz'
done
curl -sS -o /dev/null -w 'web=%{http_code}\n' "$BASE/healthz"
```

Cluster (an administrator session is required):

```bash
curl -fsS -b cookies "$BASE/cluster" | jq '{mode, nodes: [.nodes[] | {id, status, stale}],
  leases: [.ownership.leases[] | {interfaceId, ownerNodeId, state, epoch}]}'
```

Lease and node state in the database:

```sql
select id, status, last_seen_at from nodes order by id;
select i.kernel_name, l.owner_node_id, l.state, l.epoch, l.vip_address
  from interface_leases l join interfaces i on i.id = l.interface_id;
```

Markers and VIP on the node:

```bash
ssh "$NODE_A" 'ls -l /run/portalawg3/health; ip -brief address; sudo ss -lunp | grep <udp-port>'
```

On the owner, fresh `lease-<vip>.ok` and `dataplane-<vip>.ok` are present; on
standby they are absent. The data VIP exists only on the owner.

## 2. Real status and stale

`GET /interfaces`, `/interfaces/{id}/status`, `/cluster`, and
`/interfaces/{id}/ownership` return the runtime published by the lease owner:
`running`, `pid`, `listenPort`, `peerCount`, `vipAddress`, `observedAt`, `stale`,
`staleReason`. The values are the same on both nodes and through the VIP.

`stale=true` means one of three things:

1. the owner has not published the row yet;
2. the row's `lease_epoch` does not match the lease epoch;
3. the observation is older than `PORTAL_HA_STATUS_STALE_AFTER` (30 s by default).

When stale, runtime is zero, `running=false`, and `state` is the last known value.
The reason, with age and epoch, is in `staleReason`.

Actions:

1. Check `systemctl status portalawg3-agent` on the owner.
2. Check the lease: `state=active`, `epoch` matches `lease_epoch`.
3. Check `PORTAL_HA_STATUS_STALE_AFTER` and `PORTAL_HA_RENEW_INTERVAL`: the
   threshold must be greater than the renewal interval.
4. If only one node sees stale, it is probably on an old build and does not read
   the observation. Compare `portal -version` on both.

The transition to stale does not produce an SSE event: at that moment there is
nobody to write. The panel shows it through the 15-second fallback probe; there is
no separate event.

## 3. Drain and undrain

```bash
# вывести ноду из ротации
curl -fsS -b cookies -H 'Content-Type: application/json' -H "X-CSRF-Token: $CSRF" \
  -d '{"confirm":"node-b"}' "$BASE/cluster/nodes/node-b/drain"

# вернуть в ротацию
curl -fsS -b cookies -H 'Content-Type: application/json' -H "X-CSRF-Token: $CSRF" \
  -d '{"confirm":"node-b"}' "$BASE/cluster/nodes/node-b/undrain"
```

Drain responds 202, `/readyz` becomes 503, SSE closes after
`PORTAL_HA_DRAIN_DELAY`, and the data plane and VIP do not move. Undrain clears
the deadline and the stream reconnects by itself.

Edge case: an undrain sent right after drain completes may finish as
`failed 5 % node_offline`: the sweep manages to see the node as not `online`
before the next heartbeat. This is a race, not a broken state: repeat undrain
after 20–60 s, the operation completes (`completed`), and the node stays `online`.
Restarting `portalawg3` does **not** fix this case: on start the process preserves
the existing `draining` (it is an operator state) and does not clear it itself.
SQL is not the supported path.

Operation cancellation: `POST /cluster/operations/{id}/cancel` with `confirm` equal
to the operation id. Drain and undrain are cancelled by the opposite operation,
not by cancel.

## 4. Data plane failover

Manual failover:

```bash
curl -fsS -b cookies -H 'Content-Type: application/json' -H "X-CSRF-Token: $CSRF" \
  -d '{"toNodeId":"node-b","confirm":"<interface-id>"}' \
  "$BASE/interfaces/<interface-id>/failover"
```

The operation goes through `draining → released → waiting-vip → waiting-handshake →
completed`. The VIP and the daemon move together; the second interface does not
move. Clients reconnect after the handshake, usually within 15–30 s.

Automatic failover is triggered by loss of the owner: the lease expires after the
TTL, the other node makes a claim, and the VIP appears only after a fresh lease
marker. An active operation's reservation does not hold the interface for an
offline target: the other node takes the lease and the operation closes as
`failed` with the reason `the target node went offline`.

If an operation is stuck:

1. `GET /cluster/operations/{id}`: `state`, `progress`, `message`.
2. `waiting-handshake` waits for the first handshake of any enabled peer; for the
   data VIP and the placement group, one handshake on any member is enough, and
   the remaining clients connect in the background. `PeersReconnected=1/N` in the
   report is normal, not a defect: the operation closes on the first fresh
   handshake, not on all peers. There is no timer for a live target; this is a
   known limitation. Check the client and `peer-status`; when the target is lost,
   the reservation is removed automatically.
3. Check the agent: `journalctl -u portalawg3-agent -n 100`.
4. Do not use SQL for failover.

## 5. Database unavailable

The portal answers 503 and the owner enters `unsafe`: daemons keep running, changes
are not applied. The lease marker ages, keepalived moves the VIP to FAULT, and
traffic from new clients is not accepted. After the database returns, the owner
continues with the same epoch; the VIP returns on a fresh marker.

Checks:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' "$BASE/readyz"
ssh "$NODE_A" 'journalctl -u portalawg3 -n 50 | grep -i "ownership database"'
```

HA PostgreSQL, Patroni, HAProxy, and quorum are the customer's responsibility. The
portal receives only the DSN and does not restore the database itself. PgBouncer is
not supported.

## 6. Split-brain and fence

During a control-network partition, both nodes can become MASTER and bring up the
data VIP. The lease leaves one data plane, but the VIP is duplicated for the
duration of the partition. Partition test (separate table, `inet filter` is not
touched):

```bash
sudo nft add table inet ha_split
sudo nft add chain inet ha_split input '{ type filter hook input priority -10 ; policy accept ; }'
sudo nft add rule inet ha_split input ip protocol 112 drop
# снять: sudo nft delete table inet ha_split
```

VRRP is IP protocol 112, not UDP. A `udp dport 112` rule does not create a
partition.

Actions when there are two MASTERs in production:

1. Isolate one node: stop `keepalived` and `portalawg3` without deleting data.
2. Check leases and markers, and leave one node as the owner.
3. Return the second node to standby and make sure the VIP is not duplicated.

`softdog` is a local watchdog: it reboots a hung node but does not close a network
partition. Recommendation (the decision to enable it has not been made yet):
softdog + lease/FAULT as an additional layer, and power fence (IPMI/Proxmox) for
strict split-brain protection. While there is no power fence, the risk of two data
planes for the duration of a partition remains.

## 7. Secrets

| File | Owner | Mode | Read by |
| --- | --- | --- | --- |
| `db.dsn`, `secret.key`, `telegram.token` | `portalawg3:portalawg3` | `0600` | portal |
| `portal.env`, `approver.env` | `root:root` | `0600` | systemd |
| `agent.env` | `root:portalawg3` | `0640` | agent |
| `release-key.asc` | `root:root` | `0644` | agent |

`secret.key` is the same on both nodes; if it differs, the node does not start
(canary). Replacing the key is done on both nodes with a portal restart; without
the key, the private keys of peers in the database cannot be read. The key backup
is stored together with the database dump.

`portal-agent` runs as root with a limited set of capabilities and manages TUN,
DNAT/SNAT, the nftables shim, and routes; `portalawg3` has
`CAP_NET_ADMIN`/`CAP_NET_RAW` only for the firewall manager and does not manage
DNAT/SNAT or routes. Do not print secrets in tickets, logs, or correspondence.

## 8. Schema and versions

```bash
portal -version                 # версия, коммит, контракт, диапазон схемы
portal migrate                  # миграции + подъём cluster_meta.schema.max
```

`portal migrate` applies migrations and, under the same advisory lock, raises
`cluster_meta.schema.max` to the applied version. The ceiling never moves down,
and manual SQL is not needed. An old binary does not start on a new schema: its
`PORTAL_SCHEMA_MAX` is below the stored ceiling.

Upgrade only through standby, per [HA-UPGRADE.md](HA-UPGRADE.md). Rollback switches
symlinks and does not roll back the schema; a release that does not support the
current schema is rejected.

## 9. Diagnostics

| Symptom | Where to look |
| --- | --- |
| portal does not start: `PORTAL_HA_AGENT_SOCKET` | agent socket: `systemctl status portalawg3-agent`, `/run/portalawg3` |
| portal does not start: canary | `secret.key` differs from the cluster |
| portal does not start: `schema.max` | `portal migrate`; old binary on a new schema |
| status `stale`, `running=false` | owner's agent, lease/epoch, `PORTAL_HA_STATUS_STALE_AFTER` |
| VIP does not move | `lease-*.ok` markers, `keepalived -t`, keepalived log |
| VIP on standby | markers and lease; a VIP is not held without a lease |
| lease does not move | `nodes.status`, operation reservation, TTL; do not use SQL |
| `undrain` → `node_offline` | race with the heartbeat: repeat undrain after 20–60 s; restarting the portal does not clear `draining` |
| no SSE between nodes | direct DSN, `LISTEN portal_changes`, `change listener` log |
| daemon does not send UDP (`sendmmsg: EPERM`) | activation race: the VIP came up before the DNAT shim and the daemon, conntrack has no DNAT, and the response after SNAT fails on a confirm clash. Fixed in 1.2.0 and confirmed with a live client during failover: the shim is installed before daemons start, and conntrack entries of the activation window are removed before start. Check `nft list table inet awgportal_shim`, `conntrack -L`, and the agent log line `conntrack entries of the activation window were removed` |
| shim flaps | two active interfaces, agent's `state.json`, `nft list table inet awgportal_shim` |
| update `update_verify_failed` | signature, `SHA256SUMS`, `RELEASE.json`; do not disable verification |

## 10. What to read next

- [HA-INSTALL.md](HA-INSTALL.md): installation and startup order.
- [HA-TOPOLOGY.md](HA-TOPOLOGY.md): topology, NLB and data VIP, status, fence.
- [HA-UPGRADE.md](HA-UPGRADE.md): upgrade, rollback, schema.max.
- [HA-AGENT.md](HA-AGENT.md): `portal-agent`, socket, privileges, commands.
- [HA-ACCEPTANCE.md](HA-ACCEPTANCE.md): checklist, status, and skip items.
