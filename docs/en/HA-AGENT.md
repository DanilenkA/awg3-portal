# portal-agent: privileged service of an HA node

[Русский](../HA-AGENT.md) · English

This document describes what `portal-agent` does, which privileges it needs, how it
talks to the portal, and what to check on failure. Installation:
[HA-INSTALL.md](HA-INSTALL.md); topology: [HA-TOPOLOGY.md](HA-TOPOLOGY.md).

## 1. Why a separate process

In HA mode the portal must not change routes, nftables, or start daemons itself:
restarting the portal must not drop tunnels, and an update or reboot must not live
in the process being updated. `portal-agent` holds the data plane and survives a
portal restart.

| What the agent does | What the agent does not do |
| --- | --- |
| starts and stops `amneziawg-go` | does not decide who owns the interface |
| builds the NAT shim `awgportal_shim` | does not move the VIP |
| adds `ip rule` and routing tables | does not configure Angie, keepalived, Patroni |
| writes `dataplane-<vip>.ok` | does not access the internet or accept TCP |
| runs update/rollback/reboot | does not run arbitrary commands |
| reads keepalived's `notify_fifo` | does not change the keepalived configuration |

Ownership is decided by the portal: lease and `epoch` in PostgreSQL. The agent
executes `prepare`/`activate`/`deactivate` with an epoch and stops if the epoch in
the request does not match its state.

## 2. Unit and privileges

`deploy/systemd/portalawg3-agent.service`:

- `User=root`, `Group=portalawg3`;
- `EnvironmentFile=-/etc/portalawg3/agent.env`;
- `ExecStart=/usr/local/bin/portal-agent`;
- `Restart=always`, `RestartSec=3s`, `TimeoutStopSec=40s`;
- `KillMode=mixed`: SIGTERM goes to the main process first so it removes rules and
  stops daemons, then to the rest of the group;
- `StateDirectory=portalawg3-agent` (`0700`), `RuntimeDirectory=portalawg3`,
  `RuntimeDirectoryPreserve=yes`: stopping one unit does not delete the shared
  directory with the agent socket and keepalived markers;
- `ReadWritePaths=/opt/portalawg3/releases /opt/portalawg3/frontend /usr/local/bin`:
  under `ProtectSystem=strict` these are the only directories the agent writes to
  during self-update; without them installation fails with `read-only file system`;
- `Before=portalawg3.service`: in HA mode the portal checks the socket at startup.
- `ExecStartPost` waits for the socket to appear for up to 10 s: `Type=simple` by
  itself does not guarantee that the listener already exists, while the portal's
  startup check requires the socket.

A regular shutdown (`systemctl stop`) gives the agent a 30 s budget
(`shutdownTimeout`): on `SIGTERM` it removes the rules and stops the daemons,
leaving `state.json` in `active` so the next start restores the data plane.
Reading `notify_fifo` is interrupted by context and does not wait for the next
keepalived notification, so shutdown does not reach `TimeoutStopSec=40s` and does
not end with `SIGKILL`.

Restrictions:

```text
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/opt/portalawg3/releases /opt/portalawg3/frontend /usr/local/bin
ProtectHome=read-only
PrivateTmp=true
ProtectClock=true
ProtectHostname=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectKernelLogs=true
ProtectControlGroups=true
LockPersonality=true
RestrictSUIDSGID=true
RestrictRealtime=true
RestrictNamespaces=true
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_RAW CAP_CHOWN CAP_DAC_OVERRIDE CAP_FOWNER
```

`CAP_NET_ADMIN` and `CAP_NET_RAW` are needed for TUN, nftables, DNAT/SNAT, routing,
and netlink. `CAP_CHOWN`/`CAP_FOWNER` are for the socket and state file;
`CAP_DAC_OVERRIDE` lets it read the portal's `0600` files. `CAP_SYS_BOOT` is not
needed: reboot goes through the systemd manager, not through the kernel. The agent
does not receive `CAP_SYS_ADMIN` and does not create namespaces.

The portal runs as `portalawg3` with `CAP_NET_ADMIN`/`CAP_NET_RAW` for the firewall
manager (nftables stage 2), but does not manage DNAT/SNAT or routes: anything that
changes the kernel on the data plane goes through the agent socket. `agent.env` is
`0640 root:portalawg3` and contains no secrets.

## 3. Socket and authentication

- Unix stream socket, by default `/run/portalawg3/agent.sock`, mode `0600`.
- Owner is the portal uid (`PORTAL_AGENT_CLIENT_UID`, by default the `portalawg3`
  user).
- `SO_PEERCRED` is checked on every connection: the uid must match, otherwise the
  answer is `unauthorized` and the connection is closed. PID and uid are written
  to journald.
- One request is one JSON line, one response is one JSON line. Request limit
  1 MiB, response limit 4 MiB; read and write timeout 10 s.
- Unknown fields and unknown commands are rejected.
- Secrets (interface private keys, update env) go over the socket, not over the
  network. The socket does not listen on TCP.

Manual check:

```bash
systemctl status portalawg3-agent --no-pager
sudo ss -xl | grep agent.sock
sudo journalctl -u portalawg3-agent -n 50 --no-pager
```

## 4. Commands

| Command | Purpose |
| --- | --- |
| `ping` | liveness and protocol version check |
| `status` | state of daemons, VIP, nftables, policy routing, keepalived |
| `prepare` | prepare interfaces without starting them (inventory validation) |
| `activate` | start daemons, rules, and routes with the given epoch |
| `deactivate` | stop daemons and remove rules |
| `stop` | stop everything the agent holds |
| `logs` | return the tail of the agent log |
| `peer-status` | handshakes and counters of the peers of one daemon (the portal cannot read the root socket itself) |
| `counters` | running, pid, and peer counters in one read for portal status and statistics |
| `add_peer` | write one peer into a running daemon without touching neighbors |
| `remove_peer` | remove one peer by key without touching neighbors |
| `update` | install a signed release from the source |
| `rollback` | switch symlinks to an installed release |
| `reboot` | schedule a reboot of the standby node |

The portal accepts the `update`/`rollback`/`reboot` commands; they are not called
manually. `reboot` requires `PORTAL_NODE_ID` in `agent.env`: a request for another
node will not reboot this node.

`add_peer`/`remove_peer` are targeted writes: a full `activate` replaces the peer
list and resets neighbors' handshakes, while these commands change one key. The
portal sends them after a peer is created, edited, disabled, deleted, expired,
scheduled, or rotated; an old agent answers `invalid_request`, and the portal
explicitly logs the fallback to full activation. If the daemon is not running, the
answer is `daemon_not_running` and the portal brings the interface up with a full
apply; a UAPI error gives `apply_failed`.

## 5. State and health markers

The agent keeps state in `/var/lib/portalawg3-agent/state.json` (`0600`):
inventory, active interfaces, epoch, result of the last operation. On start it
restores the data plane from state without waiting for the portal.

Markers in `/run/portalawg3/health`:

| Marker | Written by | When |
| --- | --- | --- |
| `lease-<vip>.ok` | portal | after lease renewal; removed on lease loss, fencing, drain, shutdown |
| `dataplane-<vip>.ok` | agent | daemons are alive, link UP, UDP port listening, VIP on the node |

`keepalived` checks file freshness through
`/usr/local/lib/portalawg3/portal-health-check.sh`. A missing `lease` moves the VIP
away before the agent stops the daemons; a missing `dataplane` prevents holding
the VIP on a node without daemons.

The `status` and `counters` commands are the source of real runtime. The lease
owner publishes `running`, `pid`, `listen_port`, `peer_count`, `vip`, and
`lease_epoch` into `interface_node_state`; the database sets
`runtime_observed_at`. Standby and VIP read the owner's row. If there is no row,
`lease_epoch` belongs to someone else, or the observation is older than
`PORTAL_HA_STATUS_STALE_AFTER` (30 s), the status is `stale` with a reason and
zero runtime. The transition to `stale` produces no SSE event: the panel shows it
through the 15-second fallback probe.

keepalived creates the FIFO `/run/portalawg3/keepalived/notify.fifo`. The agent
reads MASTER/BACKUP/FAULT transitions and exposes them in status; on the Cluster
screen they are visible as an observation.

## 6. NAT and policy routing

On the owner the agent creates:

- table `inet awgportal_shim` with DNAT `VIP:port` → `primary_ip:port` and SNAT for
  the return flow;
- `ip rule` by `fwmark` and a routing table for the peer networks of each
  interface;
- top-level `routes` from the `version: 2` inventory: `ip route replace <to> dev
  <via>` in the main table with `protocol 200`, for packets from policy tables and
  for LAN without a mark. The agent does not overwrite a foreign main route with
  the same prefix and returns an error.

On standby there are no rules or daemons. On `deactivate` the agent removes rules
and routes (only its own: `protocol 200`); on `stop` it stops the daemons. Manual
editing of nftables or `ip rule` breaks the reconciliation and the next `activate`.

Examples and analysis: `deploy/ha/host-shim/README.md`,
`deploy/ha/host-shim/nftables.example`, `deploy/ha/network.example.yml`.

## 7. Update and rollback

The agent verifies the signed bundle: GPG key
`/etc/portalawg3/release-key.asc`, `SHA256SUMS`, SHA256 of the archive, `VERSION`,
`RELEASE.json` (version, contract, schema range), forbidden paths, and sizes. Then
it:

1. stops `portalawg3-approver` and `portalawg3`;
2. switches symlinks to `/opt/portalawg3/releases/<version>`;
3. copies `frontend/`;
4. runs `bin/portal migrate` once as a transient systemd unit; migrations and
   raising `cluster_meta.schema.max` run under one advisory lock;
5. starts the portal and waits for `/readyz`.

If verification fails, the portal is not stopped. If the portal does not come up
after installation, the agent returns the previous release and starts it. The
schema is not rolled back; a release that does not support the current schema is
rejected.

For the detailed sequence and constraints, see [HA-UPGRADE.md](HA-UPGRADE.md).

## 8. Failures

| Symptom | Cause | Action |
| --- | --- | --- |
| `must run as root` | unit is not started as root | check `User=root` in the unit |
| `unauthorized` in the log | client uid did not match | compare `PORTAL_AGENT_CLIENT_UID` and the portal user |
| socket is missing | agent did not start or crashed | `systemctl status`, `journalctl -u portalawg3-agent` |
| daemons do not come up | inventory, TUN, port busy | `status`, `prepare`, `journalctl` |
| rules remain after shutdown | abnormal termination | start the agent; it restores/removes the state; check `state.json` |
| VIP does not move away | stale marker not removed, keepalived does not read the FIFO | check markers and `keepalived -t` |
| update `update_verify_failed` | signature, SHA256, `RELEASE.json`, forbidden path | check `SHA256SUMS` and the key; do not disable verification |
| update `schema_incompatible` | release does not support the schema | choose a compatible release |
| update `update_busy` | another operation | wait or investigate the stuck operation |

## 9. Boundaries

- The agent does not run arbitrary commands: only fixed units and `bin/portal
  migrate` as a transient unit.
- The agent does not execute the downloaded binary before installation: trust
  comes from the signature of `SHA256SUMS` and `RELEASE.json`; schema compatibility
  is checked at startup.
- The agent does not manage the VIP: the VIP belongs to portalawg3 and keepalived
  moves it based on the portal's markers; the agent only writes
  `dataplane-<vip>.ok`.
- The agent does not decide ownership: the portal does that through lease/epoch.
- The agent does not manage NLB, router port forward, or Proxmox nftables: that is
  the customer's external path to the data VIP.
- The agent does not expose ports and does not accept traffic from the network.
