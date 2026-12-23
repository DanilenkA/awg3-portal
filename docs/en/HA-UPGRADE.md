# Upgrading the HA deployment

[Русский](../HA-UPGRADE.md) · English

The document describes the standard upgrade of a two-node deployment, standby reboot and rollback. The single-node installation is upgraded according to [UPGRADE.md](UPGRADE.md); this file extends it for `PORTAL_HA_ENABLED=true` mode.

## Summary

1. The portal checks `PORTAL_UPDATE_URL` and shows the available version. There is no auto-install: the administrator starts the upgrade.
2. Only a standby is upgraded: a node without data plane, without the approver role and not the only online node.
3. The node leaves rotation, portal-agent verifies the signed bundle, installs it, runs `portal migrate` once (schema and `cluster_meta.schema.max`), starts the portal and waits for `/readyz`. After the check the node returns to rotation.
4. The data plane owner is not upgraded or rebooted until the interfaces move: first an interface failover, then the upgrade of the former owner.
5. Manual rollback switches symlinks to an installed release in the flat layout and does not roll back the schema. A release that does not support the current schema is rejected. If the new release did not start, the agent automatically returns symlinks, frontend and services to the previous release, including for the nested layout of an old installation.
6. An API upgrade installs `portal`, `approver`, `amneziawg-go` and SPA. `portal-agent` is upgraded in a separate step with the HA bundle: the agent does not overwrite itself during an operation. For the order, see section "Upgrading portal-agent".
7. Versions are synchronous: an HA bundle with a different `portal`, `agent`, contract or schema is incompatible and does not pass `bundle-verify-ha`/`ha-bundle-verify`.

## Bundle format and source

The release is built by `make release-ha` (both bundles) and signed by `make sign`. `make release` builds only the single bundle. `dist/` contains:

| File | Purpose |
| --- | --- |
| `portalawg3-<version>-bundle.tar.gz` | single archive: one node, no agent |
| `portalawg3-<version>-ha-bundle.tar.gz` | HA archive: the same binaries plus `portal-agent`, units and templates |
| `portalawg3-<version>-src.tar.gz` | one source archive for both bundles |
| `portalawg3-bundle.tar.gz` | stable alias of the single archive |
| `SHA256SUMS` | SHA256 of all archives, including the source tar |
| `SHA256SUMS.sig` | detached GPG signature of `SHA256SUMS` |
| `release-key.asc` | public half of the release key |

`make source-tar` builds the archive from a commit and requires a clean working tree; for a local trial there is `ALLOW_DIRTY_RELEASE=1`, but such a source tar does not correspond to the commit and does not go into a release.

`MANIFEST.json` inside each archive records `bundleType`, the versions of `portal`, `approver` and `agent`, the contract and the schema range. `bundle-verify` checks the single composition, `bundle-verify-ha` checks the HA composition, `ha-bundle-verify` checks that the shared binaries and docs match byte for byte and that single does not contain the agent. There is one signature: `SHA256SUMS.sig` covers both archives and the source tar.

Inside the archive, besides the binaries and SPA, there is `RELEASE.json`: version, commit, contract and the schema range the binary was built with. The file is included in `SHA256SUMS`, so the signature covers it too.

The update source is an HTTP(S) directory containing `SHA256SUMS`, `SHA256SUMS.sig` and the archives. The portal reads only `SHA256SUMS` from it; portal-agent downloads the archive and verifies the signature with the `/etc/portalawg3/release-key.asc` key. The key is placed on the node during installation and does not change during an upgrade.

### GitHub Releases

Public releases of `DanilenkA/awg3-portal` can be used as a source:

```dotenv
PORTAL_UPDATE_URL=https://github.com/DanilenkA/awg3-portal/releases/latest/download
```

The URL serves `SHA256SUMS`, `SHA256SUMS.sig` and the archives of the latest published release through GitHub redirects. Private GitHub releases are not available without authorization: the agent does not pass a token, so they need an HTTP(S) directory with the same files. `latest` points to the latest release that is not marked as draft or prerelease.

The portal looks in `SHA256SUMS` for the name `portalawg3-<version>-bundle.tar.gz`; the HA archive with the `-ha` suffix does not participate in this search. Therefore the source can contain both archives: single-node and HA nodes see the same version, and an HA node upgrades the agent in a separate step.

## Upgrading portal-agent

The agent is a privileged process that holds the daemons. An automatic upgrade through the API does not replace it: the API installs only the portal, approver, `amneziawg-go` and SPA. A new agent is installed manually and only on standby:

1. Make sure the node does not own data plane and does not hold approver: `GET /cluster`, "Cluster" tab.
2. Take a backup: `/usr/local/bin/portal-agent`, the unit, `agent.env`, `ha-network.yml`, `state.json`.
3. Unpack the HA bundle, check `sha256sum -c SHA256SUMS` and `bin/portal-agent -version`. The version must match the portal version.
4. Stop the agent: `systemctl stop portalawg3-agent`. Daemons do not run on standby; if the node became the owner, move the interfaces first.
5. Install the new binary into `/opt/portalawg3/releases/<version>/bin/` and switch `/usr/local/bin/portal-agent`; update the unit if it changed. The unit must allow writes to `/opt/portalawg3/releases`, `/opt/portalawg3/frontend` and `/usr/local/bin` through `ReadWritePaths`; otherwise `ProtectSystem=strict` turns self-update into `read-only file system`.
6. `systemctl daemon-reload && systemctl start portalawg3-agent`, check the socket and `status`.
7. Repeat on the second node after the interfaces move.

Agent rollback is the reverse replacement of the binary and unit from the backup. The schema and the portal are not rolled back.

### First move to 1.5.4 from an old agent

Agent 1.5.2/1.5.3 creates the release tree under `UMask=0077` without an explicit `chmod` and on a failed upgrade does not restore the nested layout. Therefore do not start an upgrade through the API/Web UI to 1.5.4 from such an agent: first install `portal-agent` and the unit from the HA bundle 1.5.4 on standby manually or with the administrator's configuration management tools (section "Upgrading portal-agent"), then upgrade the portal through the API/Web UI. After agent 1.5.4 is installed, release permissions (`0755`/`0644`) and automatic rollback on error work as designed.

The role/installer of a new node must install the flat path `/opt/portalawg3/releases/<tag>/bin/...` with the release record, so that manual Web UI rollback can select this release. The nested layout `releases/<version>/<bundle-dir>/bin/...` is supported by agent 1.5.4 for recognizing the current release and automatic rollback on upgrade error, but is not a target of manual Web UI rollback.

## Variables

Portal (`/etc/portalawg3/portal.env`):

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_UPDATE_URL` | empty | release source; empty disables the check and update |
| `PORTAL_UPDATE_CHECK_INTERVAL` | `6h` | source check period |
| `PORTAL_HA_DRAIN_DELAY` | `15s` | pause between 503 and portal shutdown |
| `PORTAL_DB_MIGRATE_ON_START` | `false` | migrations on start are disabled, there is one migrator |

portal-agent (`/etc/portalawg3/agent.env`):

| Variable | Default |
| --- | --- |
| `PORTAL_NODE_ID` | no value; required to confirm reboot |
| `PORTAL_AGENT_RELEASES_DIR` | `/opt/portalawg3/releases` |
| `PORTAL_AGENT_BIN_DIR` | `/usr/local/bin` |
| `PORTAL_AGENT_SPA_DIR` | `/opt/portalawg3/frontend` |
| `PORTAL_AGENT_UPDATES_DIR` | `/var/lib/portalawg3-agent/updates` |
| `PORTAL_AGENT_RELEASE_KEY` | `/etc/portalawg3/release-key.asc` |
| `PORTAL_AGENT_PORTAL_ENV` | `/etc/portalawg3/portal.env` |
| `PORTAL_AGENT_PORTAL_USER` | `portalawg3` |
| `PORTAL_AGENT_HEALTH_URL` | `http://127.0.0.1:8080/readyz` |

## Version check

`GET /cluster` returns an `update` block: whether the source is configured, the current version, the available version, the check time and the error. The "Check for updates" button (`POST /cluster/update/check`) starts a check manually. The `portalawg3-update-check.timer` timer runs `portal update-check` once a day and writes the result to the journal; it installs nothing.

## Schema and ceiling

`portal migrate` applies migrations and in the same advisory lock raises `cluster_meta.schema.max` to the applied version. The ceiling does not move down; manual `UPDATE` is no longer needed. Bundle 1.6.2, 1.6.1 and 1.6.0 carry migration `00033` (`peers.extra_endpoint`, CHECK with approval) and schema 33; 1.6.2 and 1.6.1 have no new migrations. 1.5.5 (like 1.5.0–1.5.4) carried migrations up to `00032` and schema 32; 1.4.0 carried up to `00031` (data VIP groups, placement groups) and schema 31, 1.3.0 up to `00029` (NAT `except`) and schema 29.

An old binary still does not start on a new schema: its `PORTAL_SCHEMA_MAX` is below the saved ceiling, and `checkSchemaMax` rejects the launch. The agent's update path calls the same `bin/portal migrate`, so there is no separate ceiling-raising step.

## Moving to data VIP groups (1.4.0)

Migration `00030` turns each populated `interfaces.vip_address` column into a group of one interface; existing addresses continue to be served without changes. Merging interfaces into a shared group is a separate operator action; it changes four sources and is not atomic with them:

0. Move external port mapping (NLB, router forward, Proxmox nftables) to the group address for UDP ports of all members. The portal does not configure this path; without this step, ports of the removed addresses are unavailable.
1. In `keepalived.conf` of both nodes, add an instance for the group address if it is not there yet: the new address hangs in FAULT due to `init_fail` and does not touch traffic. Instances of the old addresses remain for now.
2. Move `ha-network.yml` on both nodes to `version: 3`: interface blocks lose `vips`, addresses move to `data_vips` (old ones as groups of one).
3. `POST /data-vips/preflight`, then `POST /data-vips` with the address, uplink and membership. If the members are currently on different nodes, the API responds 409 `data_vip.members_split_owner`; the fallback order is to disable the interfaces (`enabled=false`), perform steps 0–3, and enable them again (a downtime window).
4. Wait for all members to become `healthy`, then remove the instances of the removed addresses from keepalived and reload on both nodes.

Rollback: `POST /data-vips/{id}/collapse` leaves the address on one interface, then `portal migrate down` to 28. The down migration refuses while there is a group with more than one member and names the addresses. After collapse and down, the old bundle 1.2.0–1.3.0 starts on schema 28; the binding of groups of one is preserved in `interfaces.vip_address`. Enabling a shared group in a working deployment is a separate maintenance window.

### Placement groups (1.4.0)

Migration `00031` only adds tables `placement_groups`, `placement_group_members` and column `cluster_operations.placement_group_id`; it does not rewrite data, keepalived configurations and `ha-network.yml` do not change. Order: roll out the bundle on both nodes, `portal migrate` raises the schema to 31, `PORTAL_SCHEMA_MAX` on both nodes is at least 31, then restart the portal. Groups are created in the panel after the upgrade; existing interfaces and their VIPs work as before.

The intersection of a placement group and a data VIP group is allowed: both groups are merged into one lease-unit, and one node serves all their members. The panel shows the warning "These groups will be merged into one lease-unit: all interfaces will be served by one node" in both dialogs before preflight and submit. This is a warning, not a prohibition; before saving, check that such a merge fits the maintenance window.

## Standby upgrade order

1. `POST /cluster/nodes/{id}/update` with `version` and `confirm` (repeat the node id). The API checks: the node is online, does not own data plane, does not hold approver, is not the only online node, no other lifecycle operation is in progress.
2. The node writes `draining`, `/readyz` returns 503, the portal waits `PORTAL_HA_DRAIN_DELAY`.
3. portal-agent downloads the archive, verifies the signature, SHA256, `VERSION`, `RELEASE.json`, the schema range and forbidden paths.
4. The agent stops `portalawg3-approver` and `portalawg3`, switches symlinks, copies `frontend/` with explicit permissions (`0755` for directories and executables, `0644` for the rest), runs `releases/<version>/bin/portal migrate` once (under advisory lock, together with raising `cluster_meta.schema.max`) and starts the portal. Permissions do not depend on the unit's `UMask=0077`.
5. The new process responds on `/readyz`; the operation moves to `verifying` and completes. The node returns to rotation.
6. Interfaces move to the upgraded node by normal failover. Only after that is the former owner upgraded.

Progress: `GET /cluster/operations/{id}` (`state`, `progress`, `message`, `error`, `cancelRequestedAt`, `finishedAt`). States: `pending`, `draining`, `installing`, `verifying`, `completed`, `failed`, `cancelled`.

If bundle verification fails, the operation fails before the portal is stopped: the node stays on the previous version. If the portal does not come up after installation, the agent returns the symlinks to the previous release and starts it.

## Standby reboot

`POST /cluster/nodes/{id}/reboot` with `confirm`. The checks are the same, and the agent additionally refuses if its data plane is active. The portal takes the node out, the agent schedules `systemctl reboot` after the response. After boot, the portal checks that the host uptime is less than the request time and completes the operation. The VIP and data plane do not move: only the standby is rebooted.

## Rollback

`POST /cluster/nodes/{id}/rollback` with `version` of an installed release and `confirm`. The agent looks for the release in the flat layout `/opt/portalawg3/releases/<version>/bin/portal` and the release record in the same directory, checks that the current schema falls within its range, stops the portal, switches symlinks and starts it. No migration is performed during rollback. If the release does not support the schema, the agent rejects the rollback with `schema_incompatible`: the operation fails, the portal stays on the current version.

**Known limitation of 1.5.4.** Manual Web UI rollback supports releases in the flat layout. A nested release left by an old role's installation (`releases/<version>/<bundle-dir>/bin/...`) is recognized by the agent as the current one and returned automatically on a failed upgrade, but is not a target of manual Web UI rollback: to roll back to such a release, reinstall it in the flat layout. After a successful upgrade 1.5.4 → 1.5.5, manual rollback to 1.5.4 works if 1.5.4 is installed in the flat layout. On a clean node with 1.5.5 there is no installed 1.5.4, so manual rollback to it is unavailable.

**Upgrade 1.6.1 → 1.6.2.** Schema 33, migrations and the agent protocol are unchanged; `portal migrate` is not required. 1.6.2 is a visual WebUI redesign; upgrade standby, then fail over the interfaces and upgrade the former owner. Keep the binary, agent and `frontend/` on the same version 1.6.2: an old SPA on a new bundle and a new SPA on an old binary have not been tested. Schema rollback to 1.6.1 is allowed.

**Schema 1.6.1.** Bundle 1.6.1 carries schema 33: migration `00033` (`peers.extra_endpoint`, CHECK with approval) shipped in 1.6.0, and 1.6.1 has no new migrations. After migrating to schema 33, manual Web UI rollback to 1.5.5 is rejected as `schema_incompatible`; automatic `restorePrevious` does not roll back the schema, and the old binary 1.5.5 on schema 33 does not pass `checkSchemaMax` in HA. Before the first upgrade to 1.6.x, take a DB backup; upgrade only standby, then move interfaces with failover and upgrade the former owner. The flexible `ExtraEndpoint` policy is built into `wg.Manager`: on both nodes upgrade `portal-agent` from the HA bundle 1.6.1; agent 1.6.0 keeps working, but without temporary roaming and return to the preferred endpoint.

The database schema is never rolled back: destructive changes are a separate release with a manual plan.

## Operation cancellation and fail-stale

`POST /cluster/operations/{id}/cancel` with `confirm` (the operation id) and an optional `reason` records the intent to cancel an update, reboot or rollback. The operation is closed by a separate terminal state `cancelled`: this is the operator's decision, not a node error. While the flag is set, `state` stays in the current phase, and `cancelRequestedAt` shows the request. A repeated cancel is idempotent; a terminal operation responds 409 `cluster.operation_terminal`, an operation in `rebooting` responds 409 `cluster.operation_too_late` (the reboot command is already with the agent). Drain and undrain are cancelled by the opposite operation, not by cancel: the endpoint responds 409 `cluster.operation_not_cancellable`; data plane moves and role handover are not cancelled either.

Policy by phase:

| Phase | What happens |
| --- | --- |
| `pending`, `draining` | the node removes its drain and closes the operation as `cancelled`; the agent is not called |
| `installing`, `rolling-back` | best-effort: the agent call is cancelled; if installation has completed, the operation closes as `cancelled` with a warning, there is no automatic rollback |
| `verifying` | installation has taken place; `cancelled` with a warning and manual rollback |
| `rebooting` | cancellation is too late: 409, the operation completes by uptime |

Manual rollback is the existing `POST /cluster/nodes/{id}/rollback`. The portal never rolls back an installed release automatically: first the administrator checks the node version.

The operation executor holds the fence: the `cluster_operations` row stores `executor_id`, `executor_epoch` and `lease_expires_at` (TTL 30 s, heartbeat every 10 s). Every state write is conditional on the epoch and the expected phase, and the heartbeat runs separately from the long agent call (up to 20 minutes). A process that lost its lease writes nothing.

If a node disappears, the operation is closed by the stale sweep on the background leader (interval 10 s, conditional `UPDATE` with epoch, so two sweepers will not create two fails):

| Phase | Closing condition | Terminal state |
| --- | --- | --- |
| `pending` without an executor | older than 2 minutes or the node is not `online` | `failed` (`stale`/`node_offline`) |
| `draining`, `verifying` | lease expired, the node is silent for more than 60 s | `failed` (`stale`) |
| `installing`, `rolling-back` | lease expired + 60 s grace for the portal restart, the node is silent | `failed` (`stale`) |
| `rebooting` | `started_at + RebootTimeout + 2 minutes` | `failed` (`reboot_timeout`) |
| any of them with `cancelRequestedAt` | the same condition | `cancelled` |

While `reboot_until` has not expired, the sweep does not touch even an offline node: this is a normal reboot. After the operation is closed, a new lifecycle operation is allowed; the returning node does not overwrite the terminal state because its epoch is revoked (`executor_epoch + 1`). A late agent response is considered best-effort: if the release managed to install, the administrator performs a manual rollback. The fence closes the portal's writes, not the agent call already started; the agent protects itself with `update_busy` and idempotency.

## Drain and undrain

`POST /cluster/nodes/{id}/drain` moves the node to `draining` and `/readyz` to 503; data plane and VIP are not touched. After `PORTAL_HA_DRAIN_DELAY` the live handler closes open SSE streams, and new connections get 503 with `Retry-After`. `POST .../undrain` returns the node to rotation: the deadline is removed, the hub is not recreated, and browsers reconnect on their own. A repeated drain is accepted and responds with an operation; undrain during a node upgrade is rejected.

Edge case: if the `nodes.status=draining` row is left by another process or an old build, `undrain` may close as `failed 5 % node_offline`: the stale sweep considers any non-`online` node offline. Workaround: restart `portalawg3` on this node, the new process registers as `online` and removes its drain, then repeat undrain. SQL is not a supported path.

## Network: NAT and policy routing

`GET /cluster` returns a `network` block, an observation of the local portal-agent: `awgportal_shim` shim rules with packets and bytes, and policy routing entries with tables and route counts. `source` says where the data comes from:

| `source` | Meaning |
| --- | --- |
| `agent` | states and counters were read from the agent |
| `unavailable` | the agent did not respond; values are unknown, not zero |
| `unsupported` | the portal runs without an agent |

The external load balancer and router remain outside the portal's zone; the screen labels them that way.

## Failures

| Situation | What is visible |
| --- | --- |
| Signature or SHA256 mismatch | operation `failed`, `update_verify_failed`, portal not stopped |
| Schema incompatible | `failed` before installation, node on the previous version |
| Schema applied, ceiling not raised | `portal migrate` raises `cluster_meta.schema.max`; the old binary does not start on the new schema |
| Migration failed | the agent returns the previous release and starts it; operation `failed` |
| Portal does not respond after start | the agent returns the previous release; operation `failed` |
| Node went offline during the upgrade | the operation stays active until the lease and grace expire; then the stale sweep closes it as `failed` (`stale`), a new operation is allowed |
| Operator cancelled the operation | `cancelled` is not an error; if the release managed to install, a manual rollback is needed |
| Second update request | 409 `cluster.operation_busy` with the id of the active operation |
| Agent version does not match the portal | `bundle-verify-ha`/`ha-bundle-verify` are red; automatic agent upgrade is not performed, the step from section "Upgrading portal-agent" is needed |
| Manual rollback to a nested release of an old installation | `release_unknown`; automatic rollback on upgrade error works, for manual rollback reinstall the release in the flat layout |

Logs: `journalctl -u portalawg3-agent -u portalawg3 -u portalawg3-update-check`.

## Boundaries

- The agent does not run arbitrary commands: only fixed systemd units and `bin/portal migrate` as a transient unit.
- The agent does not execute the downloaded binary before installation: trust comes from the `SHA256SUMS` signature and `RELEASE.json`, and schema compatibility is checked at start.
- An API upgrade does not replace `portal-agent`: it is a separate step on standby.
- The product is operated in several production deployments; in the largest known one, about 200 peers on four interfaces, cross-address routing between networks with access groups through the portal firewall works. 99.9% availability is a projected estimate for normal operation, not a guarantee: it depends on HA PostgreSQL, power fence, the external path to the data VIP and web ingress. The release signature and network counters are verified on the customer's deployment.
