# Upgrading, rollback, and backup

[Русский](../UPGRADE.md) · English

This guide covers a single node. An HA deployment is upgraded through the
standby node as described in [HA-UPGRADE.md](HA-UPGRADE.md), which covers the
node order, drain, rollback, signature verification, and separate
`portal-agent` upgrade. `make release-ha` places
`portalawg3-<version>-ha-bundle.tar.gz` next to the single-node bundle; a single
node does not need it.

## Before upgrading

1. Take a database dump and save the master key:

   ```bash
   sudo -u postgres pg_dump -Fc -d portalawg3 > /var/backups/portal-$(date +%F-%H%M).dump
   sudo install -d -m 0700 /var/backups/portalawg3-keys
   sudo cp -a /etc/portalawg3/secret.key /var/backups/portalawg3-keys/secret.key-$(date +%F)
   ```

2. Record the current version and schema:

   ```bash
   readlink -f /usr/local/bin/portal
   /usr/local/bin/portal -version
   psql "$(sudo cat /etc/portalawg3/db.dsn)" -Atc "select max(version_id) from goose_db_version"
   ```

3. Check free space for the dump, unpacked bundle, and old releases.

`secret.key` without a dump is useless, and a dump without the key does not
allow reading peer private keys. Store them together and off the server.

## Upgrading to a new version

Downtime: the portal is unavailable from shutdown until a successful `/readyz`,
including migrations. On a large database, the migration lengthens the window.

1. Unpack the bundle and verify it:

   ```bash
   tar -xzf portalawg3-<новая>-bundle.tar.gz
   cd portalawg3-<новая>
   sha256sum -c SHA256SUMS
   bin/portal -version
   ```

2. Place the binaries and SPA in the new release directory:

   ```bash
   sudo install -d -m 0755 /opt/portalawg3/releases/<новая>/bin
   sudo install -m 0755 bin/portal bin/approver bin/amneziawg-go /opt/portalawg3/releases/<новая>/bin/
   sudo rm -rf /opt/portalawg3/frontend/*
   sudo cp -a frontend/. /opt/portalawg3/frontend/
   sudo find /opt/portalawg3/frontend -type d -exec chmod 0755 {} +
   sudo find /opt/portalawg3/frontend -type f -exec chmod 0644 {} +
   ```

   The SPA directory is cleared before copying: otherwise files with hashes in
   their names from the previous build remain on disk forever.

3. Stop the services:

   ```bash
   sudo systemctl stop portalawg3-approver portalawg3
   ```

4. Apply migrations once with the new binary:

   ```bash
   sudo env PORTAL_DB_DSN_FILE=/etc/portalawg3/db.dsn \
     /opt/portalawg3/releases/<новая>/bin/portal migrate
   ```

   `portal migrate` takes the same advisory lock as portal startup and, under
   that lock, raises `cluster_meta.schema.max` to the applied version. Running
   it again changes nothing. The ceiling does not move down; only a schema
   rollback lowers it.

5. Switch the symlinks and start the services:

   ```bash
   sudo ln -sfn /opt/portalawg3/releases/<новая>/bin/portal /usr/local/bin/portal
   sudo ln -sfn /opt/portalawg3/releases/<новая>/bin/approver /usr/local/bin/approver
   sudo ln -sfn /opt/portalawg3/releases/<новая>/bin/amneziawg-go /usr/local/bin/amneziawg-go
   sudo systemctl start portalawg3
   sudo systemctl start portalawg3-approver
   ```

6. Check the schema and readiness:

   ```bash
   DSN="$(sudo cat /etc/portalawg3/db.dsn)"
   psql "$DSN" -Atc "select max(version_id) from goose_db_version"
   psql "$DSN" -Atc "select value from cluster_meta where key = 'schema.max'"
   curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/readyz
   ```

   Expected: `32`, `32`, and `200`.

Keep `PORTAL_DB_MIGRATE_ON_START` set to `false`: a separate step applies
migrations. If it is enabled, the portal applies migrations itself at startup,
and `portal migrate` is not needed; do not mix both paths in one upgrade.

Interfaces come up again on restart: the portal rereads state from the database
and applies it to the daemons. Peer handshakes are interrupted during the
restart; clients reconnect on their own.

## Path 1.6.1 → 1.6.2

1.6.2 is a visual redesign of the WebUI: API contract 0.41.0, database schema 33
and the agent protocol are unchanged, there are no migrations and `portal migrate`
is not required. Upgrade standby, then fail over the interfaces and upgrade the
former owner. Keep the binary, agent and `frontend/` on the same version 1.6.2:
an old SPA on a new bundle and a new SPA on an old binary have not been tested.
Schema rollback to 1.6.1 is allowed.

## Path 1.5.5 → 1.6.1

1.6.1 adds per-peer `ExtraEndpoint` for WireGuard and AmneziaWG with temporary
roaming and a fallback probe: API contract 0.41.0, database schema 33.
Migration `00033` adds `peers.extra_endpoint text NOT NULL DEFAULT ''` and a
CHECK constraint against the combination with `approval_required`; it does not
rewrite data. There are no new migrations in 1.6.1. Take a database backup
before the first upgrade. On a single node, run `portal migrate` (or a Web UI
upgrade installs and applies the migration itself); in HA, upgrade only the
standby as described in [HA-UPGRADE.md](HA-UPGRADE.md), then fail over the
interfaces and upgrade the former owner. After migration to schema 33, a manual
Web UI rollback to 1.5.5 is rejected as `schema_incompatible`; automatic
restorePrevious does not roll back the schema. The flexible `ExtraEndpoint`
policy is enforced in `wg.Manager`: in HA, upgrade `portal-agent` from the
1.6.1 HA bundle; otherwise the old agent continues to run without the new
policy. `portal-agent` is not upgraded through the Web UI; the new agent from
the HA bundle provides atomic `replace_peer`. Rolling back to 1.6.0 on schema 33
is allowed by the schema, but the SPA/API are built for contract 0.41.0: keep
the binary, agent, and `frontend/` on the same version.

## Path 1.5.4 → 1.5.5

1.5.5 fixes peer activity in HA: API contract 0.39.0 and database schema 32 are
unchanged, with no migrations. The upgrade is standard, including through the
Web UI with agent 1.5.4 or newer; `portal migrate` is not required. If the node
is still on agent 1.5.2/1.5.3, first perform the move to 1.5.4 using the next
section.

## Path 1.5.3 → 1.5.4

1.5.4 is a hotfix for the HA deployment upgrade agent: API contract 0.39.0 and
database schema 32 are unchanged, with no migrations. In an HA deployment, a
Web UI upgrade is performed by portal-agent; on a node with the old 1.5.2/1.5.3
agent, first update `portal-agent` and the unit from the 1.5.4 HA bundle
manually or through configuration management (see
[HA-UPGRADE.md](HA-UPGRADE.md)), then upgrade the portal through the Web UI.
After installing 1.5.4, release permissions and automatic rollback on failure
work as expected. Manual rollback through the Web UI supports the flat
`releases/<version>/bin/...` layout; a nested release from an old installation
is restored automatically only after a failed upgrade. `portal migrate` is not
required.

## Path 1.5.2 → 1.5.3

1.5.3 is a patch for sign-in providers and documentation: API contract 0.39.0
and database schema 32 are unchanged, with no migrations. The upgrade order is
standard; `portal migrate` can be skipped because it changes nothing. After
upgrading, verify the selected `PORTAL_AUTH_MODE`:

- `oidc`: `/auth/providers` shows only OIDC, and `POST /auth/ldap/login`
  returns 404 `auth.provider_disabled`; the `PORTAL_LDAP_*` block can stay for
  groups, profile, and the Telegram attribute.
- `ldap`: only LDAP sign-in is available; OIDC endpoints are closed.
- `mixed`: both sign-in methods are available.
- `dev`: neither is available.

Rollback: point the symlinks back to `/opt/portalawg3/releases/v1.5.2`; the
schema does not change.

## Path 1.5.1 → 1.5.2

1.5.2 is a hotfix for the upgrade agent: contract 0.39.0 and schema 32 are
unchanged, with no migrations. If the node's `portalawg3-agent` unit has no
`ReadWritePaths`, the agent cannot write to `/opt/portalawg3/releases`,
`/opt/portalawg3/frontend`, and `/usr/local/bin`, so self-update fails with
`read-only file system`. First install the fixed unit and `portal-agent` from
1.5.2 manually or through the administrator's configuration management, then
upgrade the portal through the API. After that, self-update works.

## Path 1.5.0 → 1.5.1

1.5.1 is a UI patch: API contract 0.39.0 and database schema 32 are unchanged,
with no migrations. The upgrade order is standard: unpack the bundle, verify
`SHA256SUMS`, stop the units, install the binaries and `frontend/`, switch the
symlinks, start the portal, and check `/readyz`. `portal migrate` can be skipped
because it changes nothing. Rollback: point the symlinks back to
`/opt/portalawg3/releases/v1.5.0`; the schema does not change.

## Path 1.4.0 → 1.5.0

1.4.0 runs on schema 31, and 1.5.0 requires 32. The upgrade runs in one
`portal migrate` pass; intermediate releases are not needed, and the path from
13 directly to 32 is standard.

| Transition | What is added |
| --- | --- |
| 31 → 32 | `telegram_links.source` (`manual`/`idp`) and `synced_at`: chat linking owner |

`00032` is expand-only: existing links receive `source=manual` and continue to
work. Down removes only ownership markers; the links themselves remain.

Behavioral changes:

- With `PORTAL_TELEGRAM_LINK_SOURCE=idp`, the first start deletes links that the
  directory did not confirm (`source<>'idp'` or `synced_at IS NULL`). Each
  deleted row leaves a `telegram.link_cleared` event with
  `reason=idp_mode_enabled`; the chat returns on the first sign-in through the
  IdP. Before enabling the mode, verify that the `kc2tTelegramId` claim or the
  `PORTAL_LDAP_TELEGRAM_ATTRIBUTE` attribute is populated for everyone who needs
  Telegram. End-to-end integration with kc2t, proxy/HA, and acceptance are
  covered in [KC2T-INTEGRATION.md](KC2T-INTEGRATION.md).
- `PORTAL_AUTH_MFA_MODE=auto` does not change LDAP sign-in or OIDC sign-in
  without a trusted claim: the local factor remains required. Enable `auto`
  after the provider actually sets `acr` or `amr`.
- `PORTAL_APPROVAL_MODE=web` does not require a bot token. Switching back to
  `telegram` again requires both a token and a linked chat for approver.
- Moving from LDAP to Keycloak links the profile only by matching login; the
  order and rollback are in [IDP.md](IDP.md), section "Moving from LDAP to
  Keycloak".

## Path 1.2.0 → 1.4.0

1.2.0 runs on schema 28, 1.3.0 on 29, and 1.4.0 requires 31. The upgrade runs in
one `portal migrate` pass: intermediate releases are not needed.

| Transition | What is added |
| --- | --- |
| 20 → 21 | `nodes`, `role_leases`, `node_events`, `cluster_meta`, `cluster_operations`: the foundation of the HA deployment |
| 21 → 22 | `auth_rate_limits` and `idempotency_keys`: shared sign-in limits and idempotency keys in PostgreSQL |
| 22 → 23 | `interface_leases` and `interface_node_state`: data plane lease and observed state per node |
| 23 → 24 | `telegram_updates`, request delivery claim and role in operations: the bot's singleton layer |
| 24 → 25 | `executor_id`, `executor_epoch`, `started_at`, and terminal `cancelled` on lifecycle operations |
| 25 → 26 | `interfaces.vip_address`: data plane address as the operator's intent |
| 26 → 27 | runtime in `interface_node_state`: `running`, `pid`, `listen_port`, `peer_count`, `vip_address`, `lease_epoch` |
| 27 → 28 | `interface_node_state.runtime_observed_at`: the observation's own watermark |
| 28 → 29 | `firewall_nat_rules.except_cidrs`: destinations that masquerade does not touch |
| 29 → 30 | `data_vips`, `data_vip_members`, `cluster_operations.data_vip_id`; an occupied `interfaces.vip_address` becomes a group of one |
| 30 → 31 | `placement_groups`, `placement_group_members`, `cluster_operations.placement_group_id` |

All migrations are expand-only: old rows keep their meaning, and new columns
have a default or allow `NULL`. Upgrading from 13 directly to 31 is a standard
path; an installation on schema 11 first goes through 11 → 13 from the v1.0.0
section.

Behavioral changes:

- `00026` and `00030` move the interface's data VIP into a group. Existing
  addresses continue to be served without editing `ha-network.yml`: a group of
  one is read as version 2. Merging interfaces into a shared group is a
  separate operator action; the procedure is in
  [HA-UPGRADE.md](HA-UPGRADE.md).
- `00030` requires `ha-network.yml` on both nodes to be at least `version: 2`,
  and `version: 3` for a shared group. The agent compares membership and
  returns `topologyMismatch` on a mismatch.
- `00029` adds `except` to NAT: an empty value leaves the previous behavior.

If `PORTAL_DB_MIGRATE_ON_START=false`, the portal does not apply migrations: it
checks the version and logs `database schema is behind the binary` with the
`schema_version` and `required_version` numbers, and `/readyz` returns 503.
Apply migrations with `portal migrate` or `goose` from the repository:

```bash
goose -dir migrations postgres "$DSN" status
goose -dir migrations postgres "$DSN" up
```

`goose up` does not raise `cluster_meta.schema.max`: after a manual run, run
`portal migrate`, otherwise the old ceiling remains in the database.

## Rollback to the previous bundle

If the schema has not changed, pointing the symlinks back is enough:

```bash
sudo systemctl stop portalawg3-approver portalawg3
sudo ln -sfn /opt/portalawg3/releases/<старая>/bin/portal /usr/local/bin/portal
sudo ln -sfn /opt/portalawg3/releases/<старая>/bin/approver /usr/local/bin/approver
sudo ln -sfn /opt/portalawg3/releases/<старая>/bin/amneziawg-go /usr/local/bin/amneziawg-go
sudo rm -rf /opt/portalawg3/frontend/*
sudo cp -a /opt/portalawg3/releases/<старая>/frontend/. /opt/portalawg3/frontend/ 2>/dev/null || true
sudo systemctl start portalawg3 portalawg3-approver
```

If the old version's SPA is not saved, the panel remains from the new build:
the old API does not understand its requests. Keep a copy of the `frontend/`
directory next to each release.

Rolling back from 1.4.0 to 1.2.0 in an HA deployment requires a schema
rollback: the `cluster_meta.schema.max` ceiling is above `PORTAL_SCHEMA_MAX`
for the 1.2.0 binary, and `checkSchemaMax` rejects startup. In single-node
mode, the ceiling is not checked, and the 1.2.0 binary starts on schema 31, but
it does not know data VIP groups or placement groups: their addresses stop
being served. This is not a supported mode. Schema 31 is not always reversible:

- `00031` (placement groups) rolls back cleanly: down removes only the group
  tables and the operation column.
- `00030` (data VIP groups) refuses while a group has more than one member and
  names the addresses. First `POST /data-vips/{id}/collapse` leaves the address
  on one interface, then repeat the rollback. Without collapse, reversibility
  is not promised: down would silently lose the operator's assignment and leave
  two interfaces on one address.
- `00029`…`00021` remove columns and tables together with their data: NAT
  `except`, runtime observations, leases, sign-in limits, idempotency keys, and
  operation history.

```bash
sudo systemctl stop portalawg3-approver portalawg3
goose -dir migrations postgres "$DSN" down
```

Repeat down to the required version. Each step deletes its own data. The
standard rollback is therefore to restore the dump taken before the upgrade:

```bash
sudo -u postgres pg_restore --clean --if-exists -d portalawg3 /var/backups/portal-<дата>.dump
sudo systemctl start portalawg3 portalawg3-approver
```

New peers and firewall rules created after the dump are lost on rollback. Old
client configurations continue to work if the keys have not changed: key
rotation and import from v2 change the key pair, after which clients need a new
`.conf`.

## Version compatibility

The readiness check compares the schema version with the minimum for its
release.

| Binary | Requires schema |
| --- | --- |
| 1.6.2 | at least 33 |
| 1.6.1 | at least 33 |
| 1.6.0 | at least 33 |
| 1.5.5 | at least 32 |
| 1.4.0 | at least 31 |
| 1.3.0 | at least 29 |
| 1.2.0 | at least 28 |
| 1.1.0 | at least 20 |
| 1.0.2, 1.0.3 | at least 18 |
| 1.0.1 | at least 13 |

An old binary starts on a new schema only if the `cluster_meta.schema.max`
ceiling is not above its maximum. The ceiling is checked in an HA deployment
(`checkSchemaMax`); a single node does not read it and checks only the minimum
for its version. The old binary does not know columns and tables newer than its
release: expirations, schedules, DNS, owners, grants, leases, VIP groups, and
placement groups stop working. This is not a supported mode, but a way to start
until the dump is restored.

SPA and API compatibility: the panel build targets contract 0.41.0. A panel
from a newer version with an older API responds with errors on unknown fields;
keep the binary and `frontend/` on the same version.

## Backup

What to copy:

| What | How often | Note |
| --- | --- | --- |
| database | daily and before every upgrade | `pg_dump -Fc` |
| `/etc/portalawg3/secret.key` | once and on change | without it, peer keys are unreadable |
| `/etc/portalawg3/portal.env`, `approver.env` | on every change | contain settings, not secrets |
| `deploy/telegram-bot.yaml`, `deploy/bot/avatar.png` | when the profile changes | located in `/usr/local/deploy/` |
| release `frontend/` directory | on every release | needed to roll back the panel |

Copy secrets in `/etc/portalawg3/` (`secret.key`, `db.dsn`, `telegram.token`,
LDAP, OIDC, and Keycloak passwords) to a protected location: a database dump
without them is insufficient.

Dump verification: restore it into a test database and compare the number of
interfaces, peers, and the latest schema version.

```bash
sudo -u postgres createdb portalawg3-restore
sudo -u postgres pg_restore -d portalawg3-restore /var/backups/portal-<дата>.dump
psql -d portalawg3-restore -Atc "select max(version_id) from goose_db_version"
psql -d portalawg3-restore -Atc "select count(*) from interfaces"
```

## Rollback to v2

v2 and v3 do not share a database or protocol: v2 runs on SQLite and AmneziaWG
2.0, while v3 runs on PostgreSQL and AmneziaWG 3.1. Installing v3 changes
neither the v2 database nor v2 files, so rollback comes down to returning
traffic.

1. Stop and disable the v3 services:

   ```bash
   sudo systemctl disable --now portalawg3-approver portalawg3
   ```

2. Return the external deployment to v2: point DNS or the proxy to the v2
   portal; TLS stays the same.

3. Keep the v3 dump and `secret.key`: they are needed for investigation and
   re-enabling v3.

Peers and rules created in v3 will not exist on v2. After rollback, v3 clients
receive client configurations from v2. Reverse migration of data from v3 to v2
is not implemented; v2 → v3 migration is described in
[MIGRATION-V2.md](MIGRATION-V2.md).

## Upgrade logs and diagnostics

```bash
journalctl -u portalawg3 -n 200 --no-pager
journalctl -u portalawg3-approver -n 100 --no-pager
```

Lines to look for: `database migrations applied`,
`database schema is behind the binary`, `readiness check failed`,
`interface applied`, `bot profile updated`. Failure analysis is in
[TROUBLESHOOTING.md](TROUBLESHOOTING.md).
