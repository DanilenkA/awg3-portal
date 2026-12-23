# Installing portalAWG3 from the bundle

[Русский](../INSTALL.md) · English

Guide for an administrator who has a server, PostgreSQL, an IdP, and a TLS
terminator. The portal is installed into this deployment. The portal does not
ship a proxy, IdP, PostgreSQL, or Docker image: the administrator owns these.

Tested combination: Ubuntu 24.04, kernel 6.x, nftables, PostgreSQL 18, systemd.
Other versions have not been tested.

This guide covers the single-node bundle: one node, without `portal-agent`,
keepalived, VIP, or HA inventory. Two nodes are installed from a separate
`portalawg3-<version>-ha-bundle.tar.gz` as described in
[HA-INSTALL.md](HA-INSTALL.md); both bundles are built from the same commit and
contain identical `portal`, `approver`, and `amneziawg-go` binaries.

## What is in the bundle

The bundle is built by `make release` and placed in
`dist/portalawg3-<version>-bundle.tar.gz`. Inside is the
`portalawg3-<version>/` directory:

| Path | Purpose | Where to install |
| --- | --- | --- |
| `bin/portal` | HTTP API and panel | `/usr/local/bin/portal` |
| `bin/approver` | Telegram bot: profile, approvals, codes | `/usr/local/bin/approver` |
| `bin/amneziawg-go` | AmneziaWG 3.1 userspace daemon | next to the portal |
| `frontend/` | built SPA | `/opt/portalawg3/frontend/` |
| `deploy/env.example` | environment variables with comments | template for `/etc/portalawg3/` |
| `deploy/portalawg3.service` | portal unit | `/etc/systemd/system/` |
| `deploy/portalawg3-approver.service` | bot unit | `/etc/systemd/system/` |
| `deploy/telegram-bot.yaml` | bot profile | `/usr/local/deploy/telegram-bot.yaml` |
| `deploy/bot/avatar.png` | bot avatar | `/usr/local/deploy/bot/avatar.png` |
| `docs/` | this documentation | `/usr/local/share/portalawg3/docs/` or next to the bundle |
| `VERSION`, `LICENSE`, `README.md`, `CHANGELOG.md` | version, license, changes | for reference |
| `BUNDLE.md`, `MANIFEST.json`, `SHA256SUMS` | description, sizes, checksums | for reference |

What the bundle does not include:

| Item | Where to get it |
| --- | --- |
| SQL migrations | inside the portal binary, applied through `PORTAL_DB_MIGRATE_ON_START` |
| `portal-agent`, keepalived, Angie templates, HA inventory | HA bundle `portalawg3-<version>-ha-bundle.tar.gz` and [HA-INSTALL.md](HA-INSTALL.md) |
| Proxy, certificate, IdP, PostgreSQL | administrator's infrastructure |
| Docker image | not included: the bundle and systemd are used |

## Requirements

| Component | Requirement |
| --- | --- |
| OS | Linux x86_64, systemd; tested on Ubuntu 24.04 |
| Kernel and firewall | 6.x, nftables; no `iptables` mode |
| TUN | `/dev/net/tun` is accessible to the portal process |
| PostgreSQL | 18; the administrator creates the database, role, and privileges |
| User | `portalawg3` without a login shell |
| Network | the portal listens on a local address; externally reachable only through a TLS terminator |
| External address | public HTTPS with a valid certificate: Mini App does not work without it |
| Disk | database, artifact directory (file up to 256 MiB by default), and dumps |

The portal unit grants `CAP_NET_ADMIN` and `CAP_NET_RAW`: this is enough for
nftables and UAPI. If the interface does not come up with this unit, run the
portal as root: this is a workaround, not a recommended configuration. Look for
the cause in `journalctl -u portalawg3`; a drop-in helps as a temporary measure:

```bash
sudo systemctl edit portalawg3
```

```text
[Service]
User=root
Group=root
AmbientCapabilities=
CapabilityBoundingSet=
```

```bash
sudo systemctl restart portalawg3
```

## Directories (FHS)

| Path | Owner | Mode | Contents |
| --- | --- | --- | --- |
| `/usr/local/bin/` | root | 0755 | `portal`, `approver`, `amneziawg-go` symlinks |
| `/opt/portalawg3/releases/<version>/bin/` | root | 0755 | versioned binaries |
| `/usr/local/deploy/` | root | 0755 | `telegram-bot.yaml`, `bot/avatar.png` |
| `/etc/portalawg3/` | root:portalawg3 | 0750 | `portal.env`, `approver.env`, `secret.key`, `db.dsn`, `telegram.token` |
| `/var/lib/portalawg3/` | portalawg3 | 0700 | unit state, artifact directory |
| `/var/lib/portalawg3/artifacts/` | portalawg3 | 0700 | installers from the file catalog |
| `/run/portalawg3/wg/` | portalawg3 | 0750 | daemon UAPI sockets, created by the portal |
| `/opt/portalawg3/frontend/` | root | 0755 | built SPA |

`RuntimeDirectory=portalawg3` in the unit creates `/run/portalawg3` on start.
`RuntimeDirectoryPreserve=yes` leaves the directory in place when the portal
stops: the `portal-agent` socket and keepalived markers live there. The
directory disappears only on reboot. `StateDirectory=portalawg3` creates
`/var/lib/portalawg3`.

## Step 1. Verify the bundle

```bash
tar -xzf portalawg3-v1.6.2-bundle.tar.gz
cd portalawg3-v1.6.2
sha256sum -c SHA256SUMS
bin/portal -version
```

`bin/portal -version` prints the version, commit, and build date; they must
match `BUNDLE.md`. If `SHA256SUMS.sig` and `release-key.asc` are next to the
archive, verify the signature:

```bash
gpg --import release-key.asc
gpg --verify SHA256SUMS.sig SHA256SUMS
sha256sum -c SHA256SUMS
```

## Step 2. User and directories

```bash
sudo useradd --system --home /var/lib/portalawg3 --shell /usr/sbin/nologin portalawg3
sudo install -d -m 0750 -o root -g portalawg3 /etc/portalawg3
sudo install -d -m 0755 -o root -g root /usr/local/deploy
sudo install -d -m 0755 -o root -g root /opt/portalawg3/releases /opt/portalawg3/frontend
sudo install -d -m 0700 -o portalawg3 -g portalawg3 /var/lib/portalawg3
```

The `portalawg3` group on `/etc/portalawg3` is needed not for reading secrets
(they are `0600` and owned by the service user), but for traversing the
directory: without the group bit, the service cannot even `stat` a file and
fails at startup with `permission denied`.

## Step 3. PostgreSQL

```bash
sudo -u postgres psql <<'SQL'
CREATE ROLE portalawg3 LOGIN PASSWORD 'CHANGE_ME';
CREATE DATABASE portalawg3 OWNER portalawg3;
SQL
```

Use the same password as in the DSN in step 4. The portal creates tables through
migrations; no separate schema or privileges on other databases are needed.

## Step 4. Secrets

```bash
sudo sh -c 'openssl rand -base64 32 > /etc/portalawg3/secret.key'
sudo sh -c 'printf "%s\n" "postgres://portalawg3:CHANGE_ME@127.0.0.1:5432/portalawg3?sslmode=disable" > /etc/portalawg3/db.dsn'
sudo sh -c 'printf "%s\n" "123456789:CHANGE_ME" > /etc/portalawg3/telegram.token'
sudo chown portalawg3:portalawg3 /etc/portalawg3/secret.key /etc/portalawg3/db.dsn /etc/portalawg3/telegram.token
sudo chmod 0600 /etc/portalawg3/secret.key /etc/portalawg3/db.dsn /etc/portalawg3/telegram.token
```

The portal and approver read these files themselves and fail at startup if the
mode is not `0600` (group and other bits must be zero). The service user owns
the files.

`secret.key` encrypts peer private keys in the database: losing the key makes
the stored keys unreadable. Keep a copy with the database dump.

The bot token is needed only when Telegram is enabled: Mini App `initData`
verification, approvals, and code delivery. Without a token, that line can be
omitted.

## Step 5. Environment variables

File `/etc/portalawg3/portal.env` (owned by root, `0600`). Minimum:

| Variable | Example | Meaning |
| --- | --- | --- |
| `PORTAL_HTTP_ADDR` | `127.0.0.1:8080` | API address |
| `PORTAL_METRICS_ADDR` | `127.0.0.1:9090` | loopback address for scraping `/metrics`; empty disables the listener |
| `PORTAL_DB_DSN_FILE` | `/etc/portalawg3/db.dsn` | DSN from a file |
| `PORTAL_SECRET_KEY_FILE` | `/etc/portalawg3/secret.key` | master key |
| `PORTAL_PUBLIC_URL` | `https://vpn.example.com` | external address: links to configurations and the reset page |
| `PORTAL_ENDPOINT_HOST` | `vpn.example.com` | default host in peer configurations; the interface "Server" field overrides it |
| `PORTAL_AUTH_MODE` | `ldap` | `ldap`, `oidc`, `mixed`, `dev`, `disabled` |
| `PORTAL_AUTH_MFA_MODE` | `on` | `auto` trusts the OIDC second factor, `off` is break-glass only |
| `PORTAL_SPA_DIR` | `/opt/portalawg3/frontend` | SPA directory; empty means API only |

```bash
sudo cp deploy/env.example /etc/portalawg3/portal.env
sudoedit /etc/portalawg3/portal.env
sudo chown root:root /etc/portalawg3/portal.env
sudo chmod 0600 /etc/portalawg3/portal.env
```

File `/etc/portalawg3/approver.env` (also `0600`) contains only what the bot
needs:

```text
PORTAL_DB_DSN_FILE=/etc/portalawg3/db.dsn
PORTAL_TELEGRAM_BOT_TOKEN_FILE=/etc/portalawg3/telegram.token
PORTAL_TELEGRAM_WEBAPP_URL=https://vpn.example.com/tma
PORTAL_PUBLIC_URL=https://vpn.example.com
PORTAL_APPROVAL_GRANT_TTL=30m
PORTAL_TELEGRAM_PROFILE=/usr/local/deploy/telegram-bot.yaml
PORTAL_TELEGRAM_LINK_SOURCE=manual
```

`PORTAL_TELEGRAM_PROFILE` can be omitted: approver looks for
`telegram-bot.yaml` in `../deploy`, `./deploy`, and
`../share/portalawg3/deploy` relative to its binary, so the
`/usr/local/bin/approver` + `/usr/local/deploy/telegram-bot.yaml` layout is
found automatically.

`PORTAL_TELEGRAM_WEBAPP_URL` and `PORTAL_PUBLIC_URL` must match in both files.
The bot takes the Dashboard button from the first and panel links in messages
from the second. `PORTAL_TELEGRAM_LINK_SOURCE` in `approver.env` must match
`portal.env`: in `idp` mode, the bot does not link chats and responds to
`/start <code>` by saying that the AD DS administrator assigns the Telegram ID.

### Complete variable reference

Defaults are the values used when the variable is empty. The groups match
`deploy/env.example`; secrets in the example use the `_FILE` form.

General:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_HTTP_ADDR` | `127.0.0.1:8080` | HTTP server address, `host:port` format |
| `PORTAL_METRICS_ADDR` | `127.0.0.1:9090` | separate `/metrics` listener; loopback only, empty disables it |
| `PORTAL_TRUSTED_PROXIES` | empty | comma- or space-separated CIDR addresses of the reverse proxy (cloudflared, Angie, NLB); the portal reads `CF-Connecting-IP`, `X-Real-IP`, and `X-Forwarded-For` only from them; empty uses the connection address |
| `PORTAL_LOG_LEVEL` | `info` | `debug`, `info`, `warn`, `error` |
| `PORTAL_SHUTDOWN_TIMEOUT` | `15s` | graceful shutdown wait |
| `PORTAL_TIMEZONE` | system timezone | IANA timezone for peer schedules and bot preferences; empty uses the host timezone |
| `PORTAL_SPA_DIR` | empty | directory of the built SPA with `index.html` at its root; empty means API only |

PostgreSQL:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_DB_DSN` | none | connection string; mutually exclusive with `PORTAL_DB_DSN_FILE` |
| `PORTAL_DB_DSN_FILE` | none | `0600` file containing the DSN |
| `PORTAL_DB_MAX_OPEN_CONNS` | `10` | pool: open connections |
| `PORTAL_DB_MAX_IDLE_CONNS` | `5` | pool: idle connections, no more than open connections |
| `PORTAL_DB_CONN_MAX_LIFETIME` | `30m` | connection lifetime |
| `PORTAL_DB_MIGRATE_ON_START` | `false` | apply migrations at startup |

Secrets:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_SECRET_KEY` | none | master key, base64 of 32 bytes; mutually exclusive with `_FILE` |
| `PORTAL_SECRET_KEY_FILE` | none | `0600` file containing the master key |

HA (values are needed only when `PORTAL_HA_ENABLED=true`; in single-node mode
none of them is required):

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_HA_ENABLED` | `false` | enables the HA profile and startup checks |
| `PORTAL_NODE_ID` | none | stable node identifier, not `local` |
| `PORTAL_HA_PEERS` | none | other nodes, comma-separated; do not include this node |
| `PORTAL_HA_LEASE_TTL` | `30s` | lease duration without renewal |
| `PORTAL_HA_RENEW_INTERVAL` | `10s` | renewal interval, shorter than the TTL |
| `PORTAL_HA_STATUS_STALE_AFTER` | `30s` | age of published runtime after which the status becomes `stale`; greater than `PORTAL_HA_RENEW_INTERVAL` |
| `PORTAL_HA_DRAIN_DELAY` | `15s` | draining delay |
| `PORTAL_SCHEMA_MAX` | binary maximum (`32`) | schema ceiling, not above the value built into the binary |
| `PORTAL_HA_AGENT_SOCKET` | `/run/portalawg3/agent.sock` | `portal-agent` socket; checked at startup |
| `PORTAL_WEB_INGRESS` | `vip` | how clients enter the panel: `vip`, `nlb`, `cloudflared`, or `loopback` |
| `PORTAL_HA_VIP_WEB` | none | web ingress address: required for `vip`, optional hint (NLB address) for `nlb`, must be empty for `cloudflared`/`loopback`; the portal does not program it |
| `PORTAL_HA_VIP_DATA` | none | internal data plane VIP |

PostgreSQL is required for production HA: Patroni + etcd + HAProxy writer (or a
managed HA cluster). A single PostgreSQL instance is for test deployments only.
PgBouncer is not supported: transaction pooling breaks `LISTEN` and session
advisory locks.

AmneziaWG:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_AWG_BINARY` | file next to the portal | path to `amneziawg-go` |
| `PORTAL_AWG_SOCKET_DIR` | `/run/portalawg3/wg` | UAPI socket directory, absolute path |
| `PORTAL_AWG_START_TIMEOUT` | `10s` | daemon startup wait |
| `PORTAL_AWG_STOP_TIMEOUT` | `5s` | daemon stop wait |
| `PORTAL_ENDPOINT_HOST` | empty | default host in peer configurations; the interface can override it. Domain, IPv4, or IPv6 only, without scheme, path, or port: the port comes from the interface port |

Firewall:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_FIREWALL_MODE` | `ui` | `ui`, `config`, `hybrid` |
| `PORTAL_FIREWALL_CONFIG` | empty | YAML rules file for `config` and `hybrid` modes |
| `PORTAL_FIREWALL_ZONE` | `clients` | default zone for rules from the file |
| `PORTAL_FIREWALL_ALLOW` | empty | comma-separated CIDR list instead of a file; mutually exclusive with `PORTAL_FIREWALL_CONFIG` |

Statistics:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_STATS_INTERVAL` | `30s` | counter sampling interval; `0` disables the sampler |
| `PORTAL_STATS_SESSION_TIMEOUT` | `3m` | handshake idle time after which the session is closed |
| `PORTAL_STATS_RETENTION_DAYS` | `30` | days to keep aggregates, 1–3650 |

History and audit:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_AUDIT_RETENTION` | `365` | days to keep the audit log, 1–3650 |
| `PORTAL_APPROVAL_RETENTION` | `180` | days to keep resolved, expired, and canceled connection approval requests, 1–3650; pending requests are not deleted |

Both cleanups run in the same hourly pass as statistics: it starts at startup
and repeats every hour; the numbers of deleted rows appear in the
`maintenance finished` line.

File catalog and import:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_ARTIFACTS_DIR` | `data/artifacts` | installer directory; set an absolute path for the service |
| `PORTAL_ARTIFACTS_MAX_BYTES` | `268435456` | single upload limit, 1–2147483648 |
| `PORTAL_IMPORT_V2_PATH` | empty | absolute path to a copy of the awg-portal 2.x sqlite database for headless import; empty means import is available only by uploading a file from the panel |
| `PORTAL_IMPORT_V2_MAX_BYTES` | `67108864` | upload size limit for the import database, bytes; larger returns 413 `import_v2.too_large` |

Sign-in and connection approvals:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_AUTH_MODE` | `disabled` | `disabled`, `dev`, `oidc`, `ldap`, `mixed` |
| `PORTAL_AUTH_DEV_USER` | empty | login for `dev` mode, required in that mode |
| `PORTAL_AUTH_SESSION_TTL` | `12h` | session lifetime |
| `PORTAL_AUTH_SECURE_COOKIES` | `true` | `Secure` flag on cookies |
| `PORTAL_AUTH_REDIRECT_URL` | `/` | where to return the browser after OIDC |
| `PORTAL_AUTH_COOKIE_NAME` | `portalawg3_session` | session cookie name |
| `PORTAL_AUTH_MFA_MODE` | `on` | `on`, `auto`, or `off`; `auto` trusts the OIDC second factor by claim, `off` removes the second factor for everyone |
| `PORTAL_PUBLIC_URL` | empty | external HTTPS address: signed links and the reset page |
| `PORTAL_APPROVAL_MODE` | `off` | `off`, `telegram`, or `web`; `web` approves in the panel without a bot or Telegram linking |
| `PORTAL_APPROVAL_REQUEST_TTL` | `5m` | connection approval request lifetime |
| `PORTAL_APPROVAL_GRANT_TTL` | `30m` | sliding lease window after the peer's last handshake |
| `PORTAL_APPROVAL_POLL_INTERVAL` | `10s` | connection approval pass interval: lease, closing requests, new requests based on handshakes |
| `PORTAL_ROTATION_REQUEST_TTL` | `5m` | key rotation request lifetime |
| `PORTAL_ROTATION_RATE_PER_HOUR` | `5` | rotation limit per peer per hour |
| `PORTAL_IDP_ACCOUNT_URL` | empty | password change page at the OIDC provider |
| `PORTAL_OIDC_TRUSTED_ACR` | empty | `acr` values that prove a second factor; only for `PORTAL_AUTH_MFA_MODE=auto` |
| `PORTAL_OIDC_TRUSTED_AMR` | empty | comma-separated `amr` values; only for `PORTAL_AUTH_MFA_MODE=auto` |

`auto` requires an OIDC provider and at least one non-empty trust list;
otherwise the portal does not start. Details on claim comparison and fail-closed
behavior are in [IDP.md](IDP.md), section "Second factor at the provider".

Writing to the IdP:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_IDP_WRITE` | `false` | master switch for directory writes |
| `PORTAL_IDP_CAN_CREATE` | `false` | create accounts from the panel |
| `PORTAL_IDP_CAN_RESET_PASSWORD` | `false` | reset password |
| `PORTAL_IDP_CAN_MANAGE_GROUPS` | `false` | move between role groups |
| `PORTAL_IDP_CAN_DELETE` | `false` | delete accounts |

LDAP:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_LDAP_URL` | empty | `ldaps://`, `ldap://`; empty disables the provider |
| `PORTAL_LDAP_BIND_DN` | empty | service account for bind and search |
| `PORTAL_LDAP_BIND_PASSWORD` | empty | service account password; `PORTAL_LDAP_BIND_PASSWORD_FILE` is also available |
| `PORTAL_LDAP_BASE_DN` | empty | search base |
| `PORTAL_LDAP_USER_BASE_DN` | equal to `BASE_DN` | parent of the account the portal creates |
| `PORTAL_LDAP_USER_FILTER` | none | search filter with one `%s`, required |
| `PORTAL_LDAP_LOGIN_ATTRIBUTE` | `uid` | login attribute |
| `PORTAL_LDAP_NAME_ATTRIBUTE` | `cn` | name attribute |
| `PORTAL_LDAP_EMAIL_ATTRIBUTE` | `mail` | email attribute |
| `PORTAL_LDAP_GROUP_ATTRIBUTE` | `memberOf` | group attribute for reading the role |
| `PORTAL_LDAP_GROUP_MODE` | `attribute` | `attribute` or `memberOf` for writing the role |
| `PORTAL_LDAP_GROUP_BASE_DN` | equal to `BASE_DN` | where groups live in `memberOf` mode |
| `PORTAL_LDAP_ADMIN_GROUPS` | `awg3porta_admin` | `admin` role group |
| `PORTAL_LDAP_OPERATOR_GROUPS` | `awg3porta_operators` | `operator` role group |
| `PORTAL_LDAP_USER_GROUPS` | `awg3porta_users` | `user` role group |
| `PORTAL_LDAP_ADMIN_SUBJECTS` | empty | DN exceptions for `admin`; not suitable for LDAP, see `IDP.md` |
| `PORTAL_LDAP_OPERATOR_SUBJECTS` | empty | same for `operator` |
| `PORTAL_LDAP_START_TLS` | `false` | StartTLS on `ldap://` |
| `PORTAL_LDAP_ALLOW_PLAINTEXT` | `false` | allow plaintext LDAP |
| `PORTAL_LDAP_TELEGRAM_ATTRIBUTE` | empty | chat ID attribute for `PORTAL_TELEGRAM_LINK_SOURCE=idp`; for AD DS, `kc2tTelegramId` |

OIDC:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_OIDC_ISSUER` | empty | issuer URL; empty disables the provider |
| `PORTAL_OIDC_CLIENT_ID` | empty | panel client |
| `PORTAL_OIDC_CLIENT_SECRET` | empty | client secret; `PORTAL_OIDC_CLIENT_SECRET_FILE` is also available |
| `PORTAL_OIDC_REDIRECT_URL` | empty | exact redirect URI registered in the IdP |
| `PORTAL_OIDC_GROUPS_CLAIM` | `groups` | claim containing groups |
| `PORTAL_OIDC_SCOPES` | `openid`, `profile`, `email` | comma-separated scope list |
| `PORTAL_OIDC_ADMIN_GROUPS` | empty | `admin` role groups |
| `PORTAL_OIDC_OPERATOR_GROUPS` | empty | `operator` role groups |
| `PORTAL_OIDC_ADMIN_SUBJECTS` | empty | `sub` exceptions for `admin` |
| `PORTAL_OIDC_OPERATOR_SUBJECTS` | empty | `sub` exceptions for `operator` |
| `PORTAL_OIDC_INSECURE_HTTP` | `false` | allow an `http` issuer |
| `PORTAL_OIDC_TELEGRAM_CLAIM` | `kc2tTelegramId` | chat ID claim for `PORTAL_TELEGRAM_LINK_SOURCE=idp` |

Keycloak Admin API:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_KEYCLOAK_ADMIN_URL` | empty | Keycloak base URL; empty disables the writer |
| `PORTAL_KEYCLOAK_REALM` | none | realm for written accounts, required with the URL |
| `PORTAL_IDP_ADMIN_CLIENT_ID` | none | service client with `realm-management` roles |
| `PORTAL_IDP_ADMIN_CLIENT_SECRET` | none | client secret; `PORTAL_IDP_ADMIN_CLIENT_SECRET_FILE` is also available |
| `PORTAL_KEYCLOAK_INSECURE_HTTP` | `false` | allow `http` (private test realm) |

Telegram:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_TELEGRAM_BOT_TOKEN` | empty | bot token; `PORTAL_TELEGRAM_BOT_TOKEN_FILE` is also available |
| `PORTAL_TELEGRAM_WEBAPP_URL` | empty | Mini App URL, absolute `https://` only; read by approver |
| `PORTAL_TELEGRAM_API_URL` | `https://api.telegram.org` | Bot API URL; read by portal and approver |
| `PORTAL_TELEGRAM_PROFILE` | search next to the binary | path to `telegram-bot.yaml` |
| `PORTAL_TELEGRAM_LINK_SOURCE` | `manual` | who owns chat linking: `manual` (panel and bot) or `idp` (directory, read-only; manual paths return 409 `telegram.managed_by_idp`) |

Email (reserved, no delivery):

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORTAL_SMTP_HOST` | empty | without it, the other values must be empty |
| `PORTAL_SMTP_PORT` | empty | SMTP port |
| `PORTAL_SMTP_USER` | empty | SMTP user |
| `PORTAL_SMTP_PASSWORD` | empty | password; `PORTAL_SMTP_PASSWORD_FILE` is also available |
| `PORTAL_SMTP_FROM` | empty | sender address |

`PORTAL_TELEGRAM_WEBAPP_URL` is read by approver: the bot takes the Dashboard
button from it. The portal does not read this address.

## Step 6. Migrations

The schema is upgraded to version 33. The bundle does not contain SQL files:
the portal applies them itself.

```bash
sudo sed -i 's/^PORTAL_DB_MIGRATE_ON_START=.*/PORTAL_DB_MIGRATE_ON_START=true/' \
  /etc/portalawg3/portal.env
DSN="$(sudo cat /etc/portalawg3/db.dsn)"
```

The `DSN` variable lives in the administrator's shell until the session ends.

After the first successful start, set it back to `false`: upgrades apply
migrations as a separate step ([UPGRADE.md](UPGRADE.md)). If you need manual
control, `goose` from the repository applies migrations:

```bash
goose -dir migrations postgres "$DSN" status
goose -dir migrations postgres "$DSN" up
```

Version check:

```bash
psql "$DSN" -Atc "select max(version_id) from goose_db_version"
```

Expected: `33`.

Data VIP groups and placement groups (1.4.0) are created in the panel, without
environment variables. Overlap between these groups is allowed: both groups are
merged into one lease-unit, and one node serves all their interfaces. The
dialogs show a merge warning before preflight and submit; there is no
prohibition, but you choose membership with the merge in mind.

## Step 7. Binaries and units

```bash
cd /tmp/portalawg3-v1.6.2
sudo install -d -m 0755 /opt/portalawg3/releases/v1.6.2/bin
sudo install -m 0755 bin/portal bin/approver bin/amneziawg-go /opt/portalawg3/releases/v1.6.2/bin/
sudo ln -sfn /opt/portalawg3/releases/v1.6.2/bin/portal /usr/local/bin/portal
sudo ln -sfn /opt/portalawg3/releases/v1.6.2/bin/approver /usr/local/bin/approver
sudo ln -sfn /opt/portalawg3/releases/v1.6.2/bin/amneziawg-go /usr/local/bin/amneziawg-go
sudo install -m 0644 deploy/telegram-bot.yaml /usr/local/deploy/telegram-bot.yaml
sudo install -D -m 0644 deploy/bot/avatar.png /usr/local/deploy/bot/avatar.png
```

The profile and avatar must be stored together: the `bot/avatar.png` path in the
profile is resolved relative to the profile itself.

Units:

```bash
sudo install -m 0644 deploy/portalawg3.service /etc/systemd/system/portalawg3.service
sudo install -m 0644 deploy/portalawg3-approver.service /etc/systemd/system/portalawg3-approver.service
sudo systemctl daemon-reload
sudo systemctl enable portalawg3 portalawg3-approver
```

`bin/amneziawg-go` is looked up next to the portal; the symlink in
`/usr/local/bin` is for manual runs. The daemon is built with the socket
directory `/run/portalawg3/wg`; if you change `PORTAL_AWG_SOCKET_DIR`, rebuild
the daemon with the same value.

## Step 8. SPA

The built SPA is included in the bundle; Node is not needed on the target
machine:

```bash
cd /tmp/portalawg3-v1.6.2
sudo install -d -m 0755 /opt/portalawg3/frontend
sudo rm -rf /opt/portalawg3/frontend/*
sudo cp -a frontend/. /opt/portalawg3/frontend/
sudo find /opt/portalawg3/frontend -type d -exec chmod 0755 {} +
sudo find /opt/portalawg3/frontend -type f -exec chmod 0644 {} +
```

The portal serves it when `PORTAL_SPA_DIR` is non-empty. Path resolution order:

- always API: `/auth`, `/telegram`, `/admin`, `/system`, `/setup`, `/stats`,
  `/healthz`, `/readyz`, `/metrics`, `/events`, the signed link
  `/peers/{id}/config`, and imports `/interfaces/import` and `/peers/import`;
- by `Accept` header: `/interfaces`, `/peers`, `/firewall`, `/users`, `/audit`
  return HTML for `Accept: text/html`, JSON otherwise; the response carries
  `Vary: Accept`;
- everything else: `index.html`. A missing file under `/assets/` returns 404
  without an HTML fallback, otherwise the module would be cached as a page for
  a year.

An HTML response receives the panel's `Content-Security-Policy`:
`script-src 'self'`, `connect-src 'self'`, `frame-ancestors 'none'`. The
exception is `/tma`: this screen allows `frame-ancestors` for
`web.telegram.org` and `*.telegram.org`, and `X-Frame-Options` is removed only
for it; otherwise the Mini App does not open in an iframe. The theme is loaded
through the `/theme-init.js` file: an inline `<script>` would not pass
`script-src 'self'`.

An empty `PORTAL_SPA_DIR` leaves the portal in API-only mode: the
administrator's proxy then serves static files using the configuration from
step 10.

Building from source is needed only when working on a branch:

```bash
cd frontend
npm ci
npm run build
```

The build needs Node.js 24 or newer (`frontend/package.json`, `node` field). By
default, the build calls the API on the same origin. `VITE_API_BASE_URL` is
needed only when the UI and API are hosted separately, and it breaks the
same-origin cookie policy.

## Step 9. First start

```bash
sudo systemctl start portalawg3
sudo systemctl status portalawg3
curl -sS http://127.0.0.1:8080/healthz
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/readyz
```

`/healthz` returns 200 while the process is alive. `/readyz` returns 200 when
PostgreSQL is available and the schema is at least 32; otherwise 503 with code
`service.unavailable`. The failure reason is written to the log on the
`readiness check failed` line with a `database:` or `schema:` prefix.

## Step 10. TLS terminator and single origin

The portal serves HTTP on a local address. The administrator's proxy or NLB
fronts it externally: TLS, certificate, restrictions, and one origin for the
panel and API.

Deployment requirements:

1. A public DNS name and a valid public CA certificate for that name. Telegram
   does not open a Mini App with a self-signed or expired certificate, and
   clients cannot build a chain without the intermediate certificate.
2. One origin for the SPA and API: the frontend uses
   `credentials: same-origin`, and the session cookie and CSRF are bound to
   this origin.
3. `Host` is passed with the port (`$http_host`). The portal compares `Origin`
   with `Host` during CSRF validation; with `$host`, the port is lost, and any
   mutation receives 403 `auth.csrf_failed`.
4. `X-Forwarded-Proto: https`. The portal sets `Secure` on cookies by default.
5. `/metrics` is not published: the portal serves it on a separate listener at
   `PORTAL_METRICS_ADDR` (default `127.0.0.1:9090`), and the public port
   returns 401 or 404. The proxy rule below is kept as a second barrier.
6. The proxy request body limit is higher than the upload limit: an installer
   up to 256 MiB plus multipart overhead.

Example for Angie or nginx:

### Cloudflare Tunnel (`cloudflared`)

Instead of Angie or in front of it, you can publish the panel through
Cloudflare Tunnel: `cloudflared` on the node proxies the public
`https://<hostname>` to `http://127.0.0.1:8080`. TLS terminates on the
Cloudflare side; the portal listens on loopback and does not expose the HTTP
port externally. In `portal.env`, set
`PORTAL_PUBLIC_URL=https://<hostname>` and add the connector source to
`PORTAL_TRUSTED_PROXIES` (`127.0.0.1/32` and `::1/128` for a local connector,
or the address or a narrow subnet for a container). Do not proxy `/metrics`
through the tunnel and do not expose `PORTAL_HTTP_ADDR` to the LAN or the
Internet.

### Cloudflare Tunnel and Angie/NLB at the same time

An external Cloudflare Tunnel and an internal Angie/NLB can run at the same
time on one public hostname:

- external users come through Cloudflare to `cloudflared` on each node, and
  the connector proxies to local `127.0.0.1:8080`;
- internal users follow split-horizon DNS to Angie/NLB; Angie on each node
  listens on the internal address and proxies to the same `127.0.0.1:8080`,
  and the NLB balances between Angie on both nodes.

Both paths reach one portal HTTP listener and one PostgreSQL, so web/API
remains active/active. In `PORTAL_TRUSTED_PROXIES`, list the loopback addresses
of local Angie and `cloudflared` (`127.0.0.1/32`, `::1/128`). If the NLB
connects directly to the portal without local Angie, use
`PORTAL_WEB_INGRESS=nlb` with the node address in `PORTAL_HTTP_ADDR`, point
`cloudflared` to the same address, and add the connector source to trusted
proxies. The TLS terminator and DNS are the administrator's responsibility.

```nginx
server {
    listen 80;
    server_name vpn.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/html;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name vpn.example.com;

    ssl_certificate     /etc/letsencrypt/live/vpn.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/vpn.example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    client_max_body_size 300m;

    location = /metrics {
        return 404;
    }

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The proxy does not set `X-Frame-Options`: Telegram opens the Mini App in an
iframe, and the portal's CSP grants frame permission.

The proxy passes the client address in a header, but the portal trusts the
header only from a trusted peer. Set `PORTAL_TRUSTED_PROXIES` to the proxy
address: `127.0.0.1/32` for Angie on the same host and local `cloudflared`,
`::1/128` for IPv6 loopback, or the address or a narrow subnet of a connector
in another container. The portal takes `CF-Connecting-IP` (Cloudflare Tunnel),
otherwise `X-Real-IP`, otherwise the first valid address in
`X-Forwarded-For`. Without the variable or with a foreign address, the
connection address remains the source: audit, sign-in limits and Mini App,
session IP, and access log receive the peer, so direct access to the portal
cannot be passed off as another address through a header. In Angie, overwrite
client headers with `$remote_addr`, not `$proxy_add_x_forwarded_for`.

Check and enable:

```bash
sudo angie -t && sudo systemctl reload angie
sudo nginx -t && sudo systemctl reload nginx
```

If the proxy is on another node (for example, a shared NLB), the portal listens
on an address reachable by that node, and the firewall allows the port only
from its address. Example deployment: `PORTAL_HTTP_ADDR=0.0.0.0:8080` plus an
nftables rule that accepts 8080 only from the NLB address and from loopback.

If the proxy serves static files itself (`PORTAL_SPA_DIR` is empty), it needs
`root` pointing to the build directory, `try_files` for navigation, a separate
rule for `/assets/` with `try_files $uri =404`, and `Accept` handling for
shared paths: the same logic the portal already implements. Setting
`PORTAL_SPA_DIR` is simpler.

Certificate: renewal does not reload the proxy by itself; add a deploy hook:

```bash
sudo certbot certonly --webroot -w /var/www/html -d vpn.example.com
sudo sh -c 'printf "%s\n" "deploy-hook = systemctl reload angie" >> /etc/letsencrypt/cli.ini'
sudo certbot renew --dry-run
```

## Step 11. Bot and first sign-in

```bash
sudo systemctl start portalawg3-approver
sudo journalctl -u portalawg3-approver -n 50 --no-pager
```

The log must contain `bot profile updated` or
`bot profile already up to date`. Full setup for the bot, Mini App domain, and
connection approval mode is in [TELEGRAM.md](TELEGRAM.md).

First sign-in: open `/`, authenticate through the IdP, and register TOTP. If the
account already has a linked Telegram chat, recovery codes arrive in the chat;
otherwise they are shown once in the panel.

With `PORTAL_TELEGRAM_LINK_SOURCE=idp`, the directory assigns the chat: linking
appears on the first sign-in through the IdP from the `kc2tTelegramId`
attribute, the link and unlink buttons in the panel are hidden, and admin
buttons return 409 `telegram.managed_by_idp`. Starting with this mode deletes
manual links once (audit `telegram.link_cleared`, reason `idp_mode_enabled`).
Details, including chat conflicts between accounts, are in [IDP.md](IDP.md).

The first administrator appears on the first sign-in: the account whose group
is listed in `PORTAL_LDAP_ADMIN_GROUPS` (or in the OIDC administrator groups)
receives the `admin` role. Without such a group, there will be no
administrator, and no one will be able to assign roles.

Administrator break-glass:

```bash
sudo sh -c 'set -a; . /etc/portalawg3/portal.env; set +a; /usr/local/bin/portal mfa disable <login>'
sudo sh -c 'set -a; . /etc/portalawg3/portal.env; set +a; /usr/local/bin/portal mfa unlock <login>'
```

`mfa disable` removes the second factor from the account; `mfa unlock` removes
the lockout after four invalid codes. A second way to sign in when all factors
are lost is `PORTAL_AUTH_MFA_MODE=off` and a portal restart. `auto` is not
suitable for this: it removes the local factor only for OIDC sign-ins with a
trusted claim.

## Post-installation checks

| What | How | Expected |
| --- | --- | --- |
| Version | `curl -sS http://127.0.0.1:8080/healthz` | 200, version and commit in the body |
| Readiness | `curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/readyz` | 200 |
| Schema | `psql "$DSN" -Atc "select max(version_id) from goose_db_version"` | 32 |
| External sign-in | `curl -sS -o /dev/null -w '%{http_code}\n' https://vpn.example.com/healthz` | 200 |
| Mini App | `curl -sS -o /dev/null -w '%{http_code} %{content_type}\n' https://vpn.example.com/tma` | 200 `text/html` |
| Screen via direct address | `curl -sS -o /dev/null -w '%{http_code} %{content_type}\n' -H 'Accept: text/html' https://vpn.example.com/login` | 200 `text/html` |
| Shared path | `/peers` with `Accept: text/html` and with `Accept: application/json` | 200 `text/html` and 401 `application/json` |
| Assets | `curl -sSI https://vpn.example.com/assets/<hash>.js` | 200, `Cache-Control: public, max-age=31536000, immutable` |
| API without a session | `curl -sS -o /dev/null -w '%{http_code} %{content_type}\n' https://vpn.example.com/peers` | 401 `application/json` |
| Metrics externally | `curl -sS -o /dev/null -w '%{http_code}\n' https://vpn.example.com/metrics` | 401 or 404 |
| Metrics internally | `curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:9090/metrics` | 200 if the listener is enabled |
| Panel sign-in | browser, `/login`, IdP account | 202 for LDAP sign-in, then TOTP, then the panel |
| CSRF | mutation in the panel | 204, no 403 |
| Interface | create an interface, `ip link show <kernel_name>` | link is up, handshake is in progress |
| Firewall | `sudo nft list table inet awgportal` | table and chains are present |
| `.conf` | download at the peer | `text/plain` file, client's `wg show` sees the handshake |
| QR and Amnezia JSON | peer buttons | code is readable by the client, file imports into Amnezia 5.x |
| File catalog | upload a file larger than 1 MiB, download it with your role | sha256 matches |
| Bot | `/start`, "Dashboard" button | greeting, Mini App opens |
| Connection approval | connect a pending peer | request in the chat, "Yes" unblocks it, handshake succeeds |
| Audit | `audit` screen | sign-in, creation, change, deletion, bot decisions |

Checking `.conf` without a browser: the signed link is valid for 5 minutes.

```bash
curl -sS "https://vpn.example.com/peers/<id>/config?link=<токен>" | head -5
```

For CSRF testing, a negative check is useful: a request with a foreign `Origin`
must receive 403, not 204.

## Next steps

| Task | Document |
| --- | --- |
| Configure the IdP and roles | [IDP.md](IDP.md) |
| Deploy the AD DS + Keycloak + kc2t stack | [KC2T-INTEGRATION.md](KC2T-INTEGRATION.md) |
| Configure the bot and Mini App | [TELEGRAM.md](TELEGRAM.md) |
| Understand screens and daily operations | [ADMIN.md](ADMIN.md) |
| Upgrade and rollback | [UPGRADE.md](UPGRADE.md) |
| Symptom, cause, action | [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
