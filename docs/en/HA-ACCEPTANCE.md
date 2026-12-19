# HA deployment acceptance

[Русский](../HA-ACCEPTANCE.md) · English

A checklist for a two-node deployment. An item counts as closed only with
evidence: a command, its output, a log, or a measurement. A note saying "the code
exists" does not replace a check on the node.

## 0. Status

The product is operated in several production deployments. The largest known
production deployment has about 200 peers on four interfaces. Cross-address routing
between networks with access groups through the portal firewall works in
production; issues found during acceptance have been fixed.

Availability of 99.9% (8.76 h/year) is a projected estimate under normal operation,
not a guarantee. It depends on HA PostgreSQL, power fence, the external path to
the data VIP, web ingress (Angie/NLB or Cloudflare Tunnel), and following the
runbook. The checklist below is the form for checking a new deployment and for
re-acceptance after changes.

`waiting-handshake` completes on the first fresh handshake of any enabled peer; for
the data VIP and the placement group, on any member. `PeersReconnected=1/N` in the
report is normal, not a defect: the remaining clients connect in the background. A
handshake from all peers is not promised.

## 1. What is checked without a live deployment

These checks run on the build machine and are part of the release gate:

```bash
make release-ha
make bundle-verify
make bundle-verify-ha
make ha-bundle-verify
make test-ha-templates
```

| Check | Expectation |
| --- | --- |
| both archives from the same commit | `dist/portalawg3-<version>-bundle.tar.gz` and `-ha-bundle.tar.gz` |
| shared binaries | `cmp` for `portal`, `approver`, `amneziawg-go` has no differences |
| SPA and docs | `diff -r` has no differences |
| single-node without HA | no `bin/portal-agent`, `deploy/ha`, `deploy/portalawg3-agent.service` |
| HA with agents and templates | agent, unit, `deploy/ha/**`, six `docs/HA-*.md` present |
| manifest | `bundleType`, portal/approver/agent versions, contract, schema |
| source tar | `portalawg3-<version>-src.tar.gz`, `VERSION` matches, no `dist/` |
| signature | `SHA256SUMS.sig` verified by `release-key.asc`; `release-check` does not change dist |
| unit syntax | `systemd-analyze verify` for all units (`ExecStart` replaced with `/bin/true`) |
| keepalived | `keepalived -t` parses the config |
| Angie | `angie -t` (fallback `nginx -t`) parses the full config |
| nftables | `nft -c -f deploy/ha/host-shim/nftables.example` |

`make test-ha-templates` prints which parsers are unavailable. A skipped parser is
not evidence; it must be installed on the acceptance deployment.

## 2. What is checked on two nodes

### 2.1 Installation and versions

| # | Check | Expectation |
| --- | --- | --- |
| 1 | `bin/portal -version` on both nodes | one version, one commit, contract, and schema range |
| 2 | `bin/portal-agent -version` on both nodes | the same version, `protocol 1` |
| 3 | `sha256sum -c SHA256SUMS` | all files matched on both nodes |
| 4 | `GET /cluster` | `mode: ha`, both nodes `online`, versions match; interface runtime is the same on both nodes and `stale=false` |
| 5 | DB schema | `max(version_id)` within the `RELEASE.json` range, `cluster_meta.schema.max` equals the applied schema after `portal migrate` |
| 6 | `secret.key` canary | both nodes start; replacing the key on one node rejects startup |
| 7 | agent socket | `/run/portalawg3/agent.sock` exists, `0600`, portal uid |

### 2.2 Web/API

| # | Check | Expectation |
| --- | --- | --- |
| 8 | `/healthz` on both nodes | 200 |
| 9 | `/readyz` on both nodes | 200 |
| 10 | Angie upstream | requests reach both nodes; failure of one does not break the service |
| 11 | SSE `/events` | stream open on both; an event on one node is visible on the other |
| 12 | `LISTEN portal_changes` | direct connection; no `disconnected` loop in the log |
| 13 | `Idempotency-Key` across different nodes | one result, no second object created |
| 14 | drain | `/readyz` 503, then SSE closed; undrain restores the stream |
| 15 | stopping Angie on one node | the second continues serving |

### 2.2a Web ingress modes

`PORTAL_WEB_INGRESS` is checked at startup and on the Cluster screen.

| # | Check | Expectation |
| --- | --- | --- |
| 15a | variable not set | `/cluster` returns `webIngress: vip`; 1.2.0 behavior is unchanged |
| 15b | `vip` without `PORTAL_HA_VIP_WEB` | startup rejected, error names `PORTAL_HA_VIP_WEB` |
| 15c | `nlb`, web VIP empty | startup accepted, `webIngress: nlb`, `vips.web` empty; NLB delivers requests to both nodes |
| 15d | `nlb`, web VIP set | `vips.web` equals the ingress address; the screen labels it as the NLB address, not as a VIP |
| 15e | `cloudflared`, `PORTAL_HTTP_ADDR=0.0.0.0:8080` | startup rejected: in this mode the address must be loopback only |
| 15f | `cloudflared`, loopback | `ss -ltn` shows only `127.0.0.1:8080`; a request from the other node or from the LAN does not pass; the tunnel works |
| 15g | `loopback` | `ss -ltn` shows loopback only; no external ingress; `PORTAL_PUBLIC_URL` points to the local address |
| 15h | unknown mode | startup rejected, error lists `vip`, `nlb`, `cloudflared`, `loopback` |
| 15i | `cloudflared` + internal Angie/NLB | the external hostname through Cloudflare and the internal split-horizon DNS through Angie/NLB both return 200 at the same time; both paths reach the portal's local HTTP listener and the shared PostgreSQL |

### 2.3 Data plane and VIP

| # | Check | Expectation |
| --- | --- | --- |
| 16 | lease | each interface has one owner, `epoch` is stable |
| 17 | data VIP on MASTER | the data VIP of each interface is visible on the owner; each interface has its own `vipAddress`; web ingress responds through NLB |
| 18 | data VIP on BACKUP | data VIPs are absent |
| 19 | handshake | a client connects through the VIP, traffic flows |
| 20 | `awgportal_shim` | DNAT/SNAT and counters only on the owner |
| 21 | policy routing | `ip rule` and the peer-network table only on the owner |
| 22 | stopping the owner | VIP and lease move, the handshake is restored |
| 22a | failover completion | operation `completed` on the first fresh handshake of any enabled peer; `PeersReconnected` may be `1/N`, which is normal |
| 22b | group failover | for the data VIP and placement group, a handshake on any member is enough; an offline peer does not hold the operation and does not block the next failover |
| 23 | return of the former owner | it stays standby, the VIP is not duplicated |
| 24 | markers | `dataplane-*.ok` is fresh only on the owner; `lease-<vip>.ok` without freshness moves the instance to FAULT and removes the VIP |

### 2.4 PostgreSQL and failures

| # | Check | Expectation |
| --- | --- | --- |
| 25 | Patroni failover | `/readyz` 503 for a while, then 200; data plane alive |
| 26 | DB unavailable | owner in `unsafe`, daemons keep running, lease marker ages, VIP is removed; after the DB returns, the VIP returns only to the owner |
| 27 | PgBouncer transaction pooling | `LISTEN` does not work; the deployment must use direct/session |
| 28 | HAProxy on the VIP died | VIP moves away if an external health check is configured |
| 29 | clock drift | NTP enabled; the deadline is calculated by DB `now()`, no false fence under normal drift |
| 30 | VRRP split-brain | two MASTERs are possible; external fence is required, automation is not promised |

For multiple interfaces, check separately: each carries its own data VIP,
`/cluster` and the interface screen show the address without SQL, failover of one
interface does not move another's VIP, and disabling an interface removes its VIP
and keepalived instance.

The data VIP group (1.4.0) is checked additionally:

| # | Check | Expectation |
| --- | --- | --- |
| 30a | group of two members | `state=healthy`, one address, one `vrrp_instance`, and `grep -c '^vrrp_instance'` equals the number of addresses |
| 30b | stop the daemon of one member | dataplane marker removed, priority drops, the address moves to the neighbor; `lease-<vip>.ok` is removed after a 60 s backoff |
| 30c | `POST /data-vips/{id}/retry` after five failures | a new attempt, without restarting the portal |
| 30d | split: a member's lease released manually | `/cluster` shows `split` and an alert, the address is not served |
| 30e | group failover | `dataVipId` in the operation, both members move, the address comes up after claim |
| 30f | `ha-network.yml` mismatch with DB | `activate` returns `validation_failed` with `data_vips[i]`, `/cluster` shows `topologyMismatch` |
| 30g | empty group | API returns `data_vip.members_required`; there are no such rows in the DB |

The placement group (1.4.0) and its overlap with the data VIP group are checked
additionally:

| # | Check | Expectation |
| --- | --- | --- |
| 30h | group of two interfaces with different VIPs | both leases on one node, both addresses up, `state=healthy` |
| 30i | stop the portal on the owner | lease expired, after grace the neighbor took the whole set; no half remained on different nodes |
| 30j | disable a member (`enabled=false`) | `state=incomplete`, the addresses of all members are not served |
| 30k | overlap: an interface from a data VIP group (>1 member) selected into a placement group | both dialogs show "These groups will be merged into one lease-unit…" before preflight and submit; after creation all members of both groups are on one node with a single epoch |
| 30l | one member of a data VIP group | the dialog shows the merge condition, not a statement: the merge will start with the second member |
| 30m | manual failover of a placement group | `placementGroupId` in the operation, the set moves and returns as a whole, `state=healthy` |

### 2.5 Update and rollback

| # | Check | Expectation |
| --- | --- | --- |
| 31 | update standby | node leaves rotation, installs the signed bundle, migration runs once, `/readyz` 200 |
| 32 | update owner | rejected until interfaces are moved |
| 33 | update the only online node | rejected |
| 34 | second update at the same time | 409 `cluster.operation_busy` |
| 35 | bad signature/SHA256 | `update_verify_failed`, portal not stopped |
| 36 | incompatible schema | refused before installation, node stays on the previous version |
| 37 | rollback | symlinks to the previous release in the flat layout `releases/<version>/bin/...`; schema is not rolled back. The nested layout of an old installation is restored by automatic rollback on update failure |
| 38 | reboot standby | operation completes after boot, VIP does not move |
| 39 | agent update | separate step per [HA-UPGRADE.md](HA-UPGRADE.md); agent auto-update is not performed |
| 40 | cancel in `draining` | `cancelled`, `EndDrain`, `cluster.operation.cancelled` audit, SSE |
| 41 | cancel offline | stale sweep closes it as `cancelled`; the returned node does not continue |
| 42 | cancel in `installing` | best-effort; if the release was installed, `cancelled` with a warning, manual rollback |
| 43 | node offline in `installing` | lease expired + grace → sweep `failed` (`stale`); a new lifecycle operation is allowed |
| 44 | normal reboot | sweep does not touch the operation until `started_at + RebootTimeout + 2 minutes` |
| 45 | reboot did not return | after `reboot_until` the operation is `failed` (`reboot_timeout`) |
| 46 | two sweepers at the same time | one terminal record and one audit entry; CAS by epoch |
| 47 | slow installation | heartbeat holds the lease: the operation does not fail while the portal is alive |

## 3. Measurements for the report

| Metric | How to measure | Target |
| --- | --- | --- |
| Web RTO | time from node stop to 200 through Angie | 3–10 s |
| Data plane RTO (safe) | time from owner stop to handshake through the VIP | 30–60 s |
| Data plane RTO (fast) | the same with TTL 15 s and renew 5 s | 15–35 s |
| Peer reconnect | time from path return to handshake | 15–30 s |
| Data loss | compare counters/sessions before and after | 0 with sync, statistics ≤ 30 s |
| Downtime per window | sum of intervals without 200 on `/readyz` | projected estimate 99.9% (≤ 8.76 h/year) under normal operation |

Measurements are taken on a deployment with the customer's real NLB/router. Without
an external path to the VIP, web RTO figures are incomplete.

## 4. What this acceptance does not check

- Signing with the real release key and publishing the release: checked at
  release time, not part of deployment acceptance.
- Signed update and stale sweep: checked as part of the upgrade; update requires a
  configured source and the release key.
- Auto-failover without external fence: disabled by default, split-brain risk.
- Active Angie checks: the community version does not have them.
- PgBouncer: not supported; the deployment must use a direct DSN.
- NLB, router port forward, Proxmox nftables: the external path to the data VIP is
  the customer's responsibility; the deployment was checked with a direct VIP.
- Patroni/HAProxy and PostgreSQL failover: the customer's external deployment.
- Power fence, IPMI, Proxmox: the customer's responsibility. Softdog is a
  recommendation; the decision to enable it has not been made yet.
- A third node and quorum are not part of the product. Availability of 99.9% is a
  projected estimate under normal operation, not a guarantee.

## 5. Report form

```text
Контур: <две ноды, адреса, версия, схема, контракт>
Дата:
Проверки 1–47, 15a–15h, 22a–22b, 30a–30m: pass/fail/skip + доказательство (команда, вывод, журнал)
PeersReconnected после failover: <1/N — норма>
RTO web: ... с
RTO data plane safe/fast: ... / ... с
Переподключение пира: ... с
Отказы: ...
Что не проверено и почему: ...
```

A skip without a reason counts as an open item. An item checked only with mocks is
marked "code/unit", not "deployment".
