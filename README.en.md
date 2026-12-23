# portalAWG3

[Русский](README.md) · English

WireGuard and AmneziaWG 3.1 management panel: interfaces and peers, client
configurations, connection approval via Telegram, an nftables firewall, traffic
statistics, audit and account management in the IdP.

Release v1.6.2. API contract 0.41.0, database schema 33. Version 1.6.2
refreshes the WebUI: a dark sidebar with grouped sections, a light workspace,
unified tables and mobile cards, sectioned forms and dialogs, a peer actions
menu, and updated light and dark themes. An optional server-side per-peer
`ExtraEndpoint` (`IPv4:port`) works for WireGuard and AmneziaWG as a preferred
endpoint with temporary roaming. A valid peer from another address is
temporarily used for the connection, after activity fades the endpoint returns
to the configured endpoint, and when the preferred endpoint is unavailable there is a
fallback probe of the last roaming address. The value is stored in the database,
changes without breaking neighbors' sessions and is cleared by an atomic
replace of one peer. In the UI, the configured endpoint and the current
endpoint are shown separately; approval peers with ExtraEndpoint are
prohibited. Single-node installation is the default profile; an HA deployment
on two nodes is installed from a separate bundle.

## Features

**Interfaces and peers.** An interface is created from the panel: the portal
issues server keys, and the core starts the `amneziawg-go` userspace daemon, one
per interface. WireGuard and AmneziaWG run on the same engine. An interface has
a "Server" field (domain or IP for client configurations) and a list of DNS
servers that goes into every `.conf` as the `DNS =` line and into Amnezia JSON.
A peer gets keys and a preshared key from the portal, an address from the
interface subnet, an address limit, an owner, an expiration date and a weekly
schedule. For a WireGuard or AmneziaWG peer, an optional server-side
`ExtraEndpoint` in `IPv4:port` format can be set: a preferred endpoint with
temporary roaming; the field is unavailable for approval peers. The `user` role
sees only its own peers, `operator` sees its own interfaces, `admin` sees the
whole node; the "Interfaces" section is unavailable to the `user` role.

**Operator access.** An administrator grants an operator permission to view
someone else's interface, toggle its peers or create new peers. The levels are
independent, and view is included in any of them. A grant does not allow
changing or deleting an interface, deleting or rotating someone else's peers,
approving connections, downloading configurations or importing `.conf`. Grants
live only in the portal: they are not transferred to the IdP.

**Client files.** `.conf`, a QR code and JSON for import into Amnezia 5.x are
rendered from the same values. `.conf` is available via a signed link valid for
5 minutes: it is opened by the Telegram client, which has no session cookie.

**Connection approval.** Before approval, a new peer gets an empty address
list: the handshake is visible, traffic does not pass. The peer owner makes the
decision in the bot, in the panel or in the Mini App. The lease is sliding: 30
minutes from the last handshake, not from the decision, so a connected peer
extends it itself; after 30 minutes of silence it returns to waiting. Mode
`off` applies the peer without a request; `web` keeps the request and lease, but
without the bot and chat binding: the request is created by a button in the
panel, and the owner or admin makes the decision there. If the dashboard button
could not be sent, the request arrives with the same approval buttons without
it, then as text with an address.

**Second factor.** TOTP is mandatory for everyone, including the administrator;
when Telegram is enabled, it replaces TOTP for `operator` and `user` and works
as a second method for `admin`. Recovery codes: 5, single-use. Four wrong codes
block the account for an hour; unlocking is done in the panel or with the
`portal mfa unlock` command on the host.

**Sign-in via IdP.** `PORTAL_AUTH_MODE` sets the available sign-in methods:
`oidc` means OIDC only, `ldap` means LDAP only, `mixed` means both, `dev` means
neither. The role is assigned by the groups `awg3porta_admin`,
`awg3porta_operators`, `awg3porta_users`. The portal stores no local passwords.
A sign-in disabled by the mode responds with 404 `auth.provider_disabled`;
`PORTAL_LDAP_*` in `oidc` mode remains for groups, profile and the Telegram
attribute.

**Provider-side second factor and integration with kc2t.**
`PORTAL_AUTH_MFA_MODE=auto` removes local TOTP/Telegram only from OIDC sign-in
whose verified ID token contains a trusted `acr` or `amr`
(`PORTAL_OIDC_TRUSTED_ACR`, `PORTAL_OIDC_TRUSTED_AMR`). Without the claim, with
LDAP sign-in and in mode `on`, the factor remains local; `off` is break-glass.

The recommended combination is AD DS + Keycloak + [kc2t](https://github.com/DanilenkA/kc2t).
kc2t is a standalone product: Telegram second factor, password reset, recovery
codes and its own dashboard; it has its own Telegram bot. portalAWG3 is a
separate product: a WireGuard/AmneziaWG panel with its own bot, Mini App
dashboard and connection approval. Each product has its own bot and its own
dashboard; mixing kc2t and portalAWG3 in one bot or one dashboard is not
allowed. Details are in [docs/IDP.md](docs/en/IDP.md) and
[docs/KC2T-INTEGRATION.md](docs/en/KC2T-INTEGRATION.md); the guide on the kc2t
side is [PORTALAWG3-INTEGRATION](https://github.com/DanilenkA/kc2t/blob/main/docs/PORTALAWG3-INTEGRATION.md).

**Telegram binding from the directory.** In `PORTAL_TELEGRAM_LINK_SOURCE=idp`,
the chat ID comes from the `kc2tTelegramId` claim or the
`PORTAL_LDAP_TELEGRAM_ATTRIBUTE` attribute on every sign-in. It can only be
changed in AD DS: the panel and bot respond 409 `telegram.managed_by_idp`, and
the portal administrator can only disable the account. In `oidc` mode, the LDAP
client remains connected to read this attribute, groups and profile.

**Accounts in IdP.** When account management is enabled, the panel creates and
deletes accounts, moves them between role groups, and resets passwords in two
ways: a temporary password in the response or a single-use link in Telegram.
Disabling an account is a local portal action and works without directory write
permissions.

**Firewall.** Zones, policies, allow rules and NAT are compiled into the
`inet awgportal` table. Modes `ui`, `config`, `hybrid`; anti-leak for the
client zone; when no policy exists, traffic is not allowed. Non-egress allow
rules of the WAN zone are compiled as ingress, so the LAN behind the tunnel
gets access to sites without host rules. A NAT rule has exceptions: destinations
that masquerade does not touch; the outgoing zone can be WAN, mesh or a client
zone.

**Statistics.** Counters and handshakes are sampled every 30 seconds;
connection sessions are derived from the handshake. Periods are 24 hours, 7 and
30 days, a chart, tables of peers and interfaces, and lifetime counters on the
"Status" screen.

**Live updates.** The panel receives changes via `GET /events` (SSE) and
re-reads only affected resources: names, keys and logins are not sent in the
event. An activity pass every 5 seconds notices a new handshake; a hidden tab
does not poll data. When the stream breaks, fallback polling of the visible page
every 15 seconds is enabled.

**Audit and status.** Change audit with `request_id` for correlation with logs,
filters and pages. The "Status" screen: version, schema, readiness, firewall,
bot, number of interfaces and peers.

**Two-node cluster.** Web/API runs active/active through shared PostgreSQL:
sessions, limits and idempotency keys live in the database, and SSE is delivered
between nodes via `LISTEN/NOTIFY`. The data plane is active/backup: only the
lease owner with `epoch` brings up an interface, the second node waits without
daemons. `portal-agent` maintains daemons, the NAT shim and policy routing;
keepalived moves the data VIP according to lease markers. The data VIP belongs
to an interface group and serves all its members; a placement group keeps a set
of interfaces on one node, and the intersection of both groups becomes one
lease-unit. `approver` and background tasks are singletons via `role_leases`.
The "Cluster" screen shows nodes, owners, epoch, VIPs, operations and the real
runtime published by the owner, so standby does not invent status.
`PORTAL_WEB_INGRESS` selects ingress: `vip`, `nlb`, `cloudflared` or
`loopback`; a web VIP is mandatory only in `vip`. In `cloudflared`, the panel
listens on loopback, and `cloudflared` on each node publishes the external
hostname via Cloudflare Tunnel. The internal deployment can simultaneously work
through Angie/NLB: Angie on the node proxies to the same loopback port, NLB
balances between nodes; both paths use one public hostname and shared
PostgreSQL. Upgrade, rollback and reboot go only through standby; an operation
can be cancelled, and the executor holds a fence so that loss of a lease does
not leave a half-written state. Topology and boundaries are in
[docs/HA-TOPOLOGY.md](docs/en/HA-TOPOLOGY.md), installation in
[docs/HA-INSTALL.md](docs/en/HA-INSTALL.md).

**Import from v2.** Reading the awg-portal 2.x database in read-only mode,
preview and launch; the database is loaded from the "Import DB" menu or read by
a path on the server. Users are not imported: interfaces and peers get
`owner_user_id = NULL` and are visible to administrators. Keys are reissued, so
clients need a new `.conf`. A repeated import heals its own previous mappings: a
mapping to a deleted interface or peer is recreated or cleared, and the plan
shows the reasons.

**Mini App.** Dashboard in Telegram: own peers, downloading `.conf`, key
rotation, connection approval. Sign-in always goes through signed `initData`:
someone else's cookie session is not reused, and on a shared device the
dashboard will not show someone else's profile.

Status of operation: the product runs in several production deployments. In the
largest known production deployment: about 200 peers on four interfaces.
Cross-address routing between networks with access groups through the portal
firewall is in use; issues known from acceptance have been fixed. Availability
of 99.9% (8.76 h/year) is a projected estimate under normal operation, not a
guarantee: it depends on HA PostgreSQL, power fence, the external path to the
data VIP and web ingress.

Statuses worth knowing before installation: password reset on live AD DS has
been verified, account creation and role assignment have not been run; email
sending is not implemented; actual delivery of a reset link requires a bot with
a working token. Details are in the "Limitations" section and
[docs/HA-ACCEPTANCE.md](docs/en/HA-ACCEPTANCE.md).

## Client applications

WireGuard and AmneziaWG clients are installed separately from the panel.
Official links by platform and connection order are in
[docs/CLIENTS.md](docs/en/CLIENTS.md). The "Files" section in the panel shows the
same links. A `.conf` of one protocol is not imported into a client of the
other; Amnezia JSON opens in AmneziaVPN 5.x.

## Screenshots

Demo data from the v1.6.2 panel.

![Sign in](docs/screenshots/login.png)

![Interfaces: summary tiles and table](docs/screenshots/interfaces.png)

![Peers: filters, statuses and actions](docs/screenshots/peers.png)

![New peer: form sections](docs/screenshots/peer-dialog.png)

![Files section: client applications](docs/screenshots/files.png)

## Requirements

| Component | Requirement |
| --- | --- |
| OS | Linux x86_64, systemd; tested on Ubuntu 24.04 |
| Kernel and firewall | 6.x, nftables; there is no `iptables` mode |
| TUN | `/dev/net/tun` is available to the portal process |
| PostgreSQL | 18; the database, role and permissions are created by the administrator. Production HA requires HA PostgreSQL (Patroni + etcd + HAProxy writer or managed): a single PostgreSQL is a test deployment and a single point of failure. PgBouncer is not supported |
| IdP | LDAP, AD DS or Keycloak OIDC: the portal stores no passwords |
| External address | public HTTPS with a valid certificate: without it the Mini App does not work |
| User | `portalawg3` without a login shell: units from the bundle expect it |
| HA: nodes | two VMs or physical nodes, same version and schema, `/dev/net/tun` |
| HA: network | control network for VRRP over unicast; interface UDP ports reachable only through the data VIP |
| HA: NLB/DNS | web ingress: Angie/NLB with two upstreams or Cloudflare Tunnel (`cloudflared`); external and internal ingress can work simultaneously on one public hostname; the path to the data VIP (port mapping, port forward) is the administrator's responsibility |
| HA: fence | power fence (IPMI/Proxmox) prevents split-brain; `softdog` is a local watchdog, not a replacement |

The portal does not supply a proxy, IdP, PostgreSQL, Patroni/HAProxy, NLB,
`cloudflared` or Docker image. This is the administrator's responsibility.

## Installation

Short path on a clean server with PostgreSQL, IdP and TLS ready:

```bash
tar -xzf portalawg3-bundle.tar.gz
cd portalawg3-v1.6.2
sha256sum -c SHA256SUMS
bin/portal -version
```

Then: user, directories, secrets, `/etc/portalawg3/portal.env`, systemd units
and first start. Full guide with commands and checks:
[docs/INSTALL.md](docs/en/INSTALL.md).

After start:

```bash
curl -sS http://127.0.0.1:8080/healthz
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/readyz
```

`/healthz` responds 200 while the process is alive. `/readyz` responds 200 when
PostgreSQL is available, the schema is within the binary's range
(`RELEASE.json`), and in HA mode the node is also not in drain.

## Architecture

```text
браузер, Telegram
        │ HTTPS
        ▼
TLS-терминатор администратора (Angie, NLB или Cloudflare Tunnel)
        │ HTTP
        ▼
     portal ─────────── PostgreSQL (состояние, аудит, очередь сообщений)
        │                     │
        │ UAPI-сокеты         │ очередь
        ▼                     ▼
  amneziawg-go           approver ──── Telegram Bot API
  (по демону на             │
   интерфейс)               └── профиль бота, подтверждения, коды
        │
        ▼
   TUN + nftables
```

`portal` is the HTTP API and serves the built SPA, the owner of state.
`approver` is the only process that talks to the Bot API: it applies the bot
profile at start and on `SIGHUP`, and delivers approvals and codes from the
queue. The portal knows the bot token to verify the Mini App `initData`
signature and encrypt the queue. The `amneziawg-go` daemon creates the TUN
device and listens on the UAPI socket in `/run/portalawg3/wg`; the portal
applies the firewall via nftables.

The portal reads the bot token, master key and DSN from files with mode `0600`.

## Two distributions

One commit builds two archives. The shared `portal`, `approver` and
`amneziawg-go` are byte-for-byte identical in them; only the composition around
them differs.

| Distribution | Command | Contents | When needed |
| --- | --- | --- | --- |
| single | `make release` | portal, bot, SPA, docs, regular units | one node |
| HA | `make release-ha` | the same plus `portal-agent`, its unit, keepalived/Angie templates, inventory and `docs/HA-*.md` | two nodes, VIP, active/active web |

The single bundle does not contain `portal-agent`, keepalived or HA inventory.
The HA bundle contains no secrets: only `*.example` templates. Single
installation is in [docs/INSTALL.md](docs/en/INSTALL.md), HA in
[docs/HA-INSTALL.md](docs/en/HA-INSTALL.md), topology and boundaries in
[docs/HA-TOPOLOGY.md](docs/en/HA-TOPOLOGY.md).

In an HA deployment, a third layer appears between the portal and the core:

```text
     portal (обе ноды, сессии в PostgreSQL)
        │ Unix-сокет 0600, SO_PEERCRED
        ▼
   portal-agent (root, ограниченные capabilities)
        │
        ├── amneziawg-go по демону на интерфейс
        ├── nftables: inet awgportal, awgportal_shim (DNAT/SNAT)
        ├── ip rule + таблицы маршрутов peer-сетей
        └── маркеры lease-/dataplane-<vip>.ok → keepalived → data VIP
```

The portal decides who owns an interface (lease and `epoch` in PostgreSQL), the
agent executes `prepare`/`activate`/`deactivate` with that epoch and refuses to
work with someone else's.

## Roles and IdP

| Role | What it sees and does |
| --- | --- |
| `admin` | the whole node: interfaces, peers, firewall, accounts, audit, status, node statistics |
| `operator` | its own interfaces and their peers, statistics for them; other interfaces by administrator grant; accounts, firewall and audit are unavailable |
| `user` | its own peers and their configurations, statistics for them; the "Interfaces" section is hidden |

The role comes from one IdP role group: `awg3porta_admin`,
`awg3porta_operators`, `awg3porta_users`. The names are fixed and configured by
`PORTAL_LDAP_*_GROUPS` variables. A user has exactly one role group; with
several, the portal takes the highest and logs a warning.

Setting up LDAP, AD DS and Keycloak, service account permissions and directory
writes: [docs/IDP.md](docs/en/IDP.md).

## Configuration

All variables start with `PORTAL_`. Working values with comments and defaults
are in [deploy/env.example](deploy/env.example); secrets are shown there in
`_FILE` form. The full reference, including passing a secret as a variable
value, and the fill-in order are in [docs/INSTALL.md](docs/en/INSTALL.md).

Three things are mandatory: the PostgreSQL DSN (`PORTAL_DB_DSN` or
`PORTAL_DB_DSN_FILE`), the master key (`PORTAL_SECRET_KEY` or
`PORTAL_SECRET_KEY_FILE`, base64 of 32 bytes) and the sign-in mode
`PORTAL_AUTH_MODE` together with the selected provider's settings. The portal
checks the configuration at start and fails with a list of all errors at once.

## Operations

| Task | Document |
| --- | --- |
| Upgrade, rollback, backup, migrations | [docs/UPGRADE.md](docs/en/UPGRADE.md) |
| HA: two-node installation | [docs/HA-INSTALL.md](docs/en/HA-INSTALL.md) |
| HA: topology, VIP, PostgreSQL, boundaries | [docs/HA-TOPOLOGY.md](docs/en/HA-TOPOLOGY.md) |
| HA: upgrade via standby, rollback, cancel | [docs/HA-UPGRADE.md](docs/en/HA-UPGRADE.md) |
| HA: `portal-agent`, socket, commands | [docs/HA-AGENT.md](docs/en/HA-AGENT.md) |
| HA: operations, drain, failover, fence | [docs/HA-RUNBOOK.md](docs/en/HA-RUNBOOK.md) |
| HA: acceptance checklist | [docs/HA-ACCEPTANCE.md](docs/en/HA-ACCEPTANCE.md) |
| AD DS + Keycloak + kc2t integration | [docs/KC2T-INTEGRATION.md](docs/en/KC2T-INTEGRATION.md) |
| Daily work in the panel | [docs/ADMIN.md](docs/en/ADMIN.md) |
| Telegram: token, bot, Mini App | [docs/TELEGRAM.md](docs/en/TELEGRAM.md) |
| Symptom, cause, action | [docs/TROUBLESHOOTING.md](docs/en/TROUBLESHOOTING.md) |
| v2 database import | [docs/MIGRATION-V2.md](docs/en/MIGRATION-V2.md) |
| Statistics and aggregate rotation | [docs/STATISTICS.md](docs/en/STATISTICS.md) |
| Threat model and hardening | [docs/SECURITY.md](docs/en/SECURITY.md) |
| API and contract | [docs/API.md](docs/en/API.md) |

Logs: `journalctl -u portalawg3` and `journalctl -u portalawg3-approver`; in HA
additionally `journalctl -u portalawg3-agent` and `journalctl -u keepalived`.
Every API response carries `X-Request-ID`, the same value is written to the log
along with method, path, status and duration. In HA, responses also carry
`X-Portal-Node`.

## Upgrade

There is no auto-install. The update source is set by `PORTAL_UPDATE_URL`: an
HTTP(S) directory with `SHA256SUMS`, `SHA256SUMS.sig` and archives. For public
GitHub releases:

```dotenv
PORTAL_UPDATE_URL=https://github.com/DanilenkA/awg3-portal/releases/latest/download
```

The portal reads `SHA256SUMS` and shows the available version; `portal-agent`
downloads the single bundle, verifies the signature with the
`/etc/portalawg3/release-key.asc` key and installs only on the standby node.
The procedure is in [docs/UPGRADE.md](docs/en/UPGRADE.md) and
[docs/HA-UPGRADE.md](docs/en/HA-UPGRADE.md).

**Upgrade via Web UI.** Agent 1.5.4 installs the release into
`/opt/portalawg3/releases/<version>/bin/...` with explicit permissions `0755` for
directories and executable files and `0644` for other files; the unit's
`UMask=0077` does not affect the resulting release permissions. On a start error
or `/readyz` error, the agent returns symlinks, frontend and services to the
previous release, including the nested layout of a role installation. The first
transition to 1.5.4 from the old agent 1.5.2/1.5.3 is done once manually or with
the administrator's configuration management tools from the HA bundle; after
agent 1.5.4 is installed, further upgrades via Web UI are routine. Manual
rollback via Web UI (`POST /cluster/nodes/{id}/rollback`) supports releases in
the flat layout `releases/<version>/bin/...`; a nested release left from an old
role installation is restored automatically on a failed upgrade, but is not
selected as the target of a manual Web UI rollback.

## Source code

This repository contains the product documentation and the API contract
(`api/openapi.yaml`). The portal source code is published as a separate archive
next to each release under AGPL-3.0-only; build instructions are in the archive.

## Limitations

- AIO and compose deployment are not included in v1.6.2. The distribution is a
  bundle with binaries and units.
- Upgrades via Web UI are supported by agent 1.5.4 and newer; a node with the
  old agent 1.5.2/1.5.3 must first be upgraded manually with the HA bundle or
  with the administrator's configuration management tools. Manual Web UI
  rollback supports the flat layout `releases/<version>/bin/...`; a nested
  release of an old installation is available only for automatic rollback on
  upgrade failure.
- An HA deployment is designed for two nodes; a third node and quorum are not
  included in the distribution. Availability of 99.9% is a projected estimate
  under normal operation, not a guarantee: it depends on HA PostgreSQL, power
  fence (IPMI/Proxmox), a verified path to the data VIP and web ingress. Power
  fence is the administrator's responsibility; `softdog` does not replace it.
- Approver without a valid Telegram token does not reach `getMe`: approvals in
  HA were verified with `PORTAL_APPROVAL_MODE=off`.
- An external database without Patroni remains a single point of failure,
  split-brain duplicates the web VIP, the external path to the data VIP is
  verified by the customer; with Cloudflare Tunnel, availability also depends on
  Cloudflare and the connector on the nodes.
- PgBouncer is not supported: transaction pooling breaks `LISTEN` and session
  advisory locks. A direct DSN to PostgreSQL or HAProxy is required.
- Web ingress (NLB, Angie, Cloudflare Tunnel), router port forward and Proxmox
  nftables for the data VIP are not configured or verified by the portal: this
  is the administrator's external path.
- SMTP is reserved: `PORTAL_SMTP_*` variables are parsed and validated, the
  delivery channel responds "unavailable". Password reset goes through Telegram.
- On live AD DS, password reset has been verified. Account creation, role change
  and deletion on a live domain have not been run: they are covered by a test on
  an AD-compatible server.
- Sign-in via AD accepts one login format: `sAMAccountName` or UPN, depending on
  the setting. Both formats do not work simultaneously.
- Migration from LDAP to Keycloak links the profile only by matching login:
  `preferred_username` is compared with `lower(login)` case-insensitively. There
  is no matching by email and no identity merging, so an account with a
  different `preferred_username` gets a new profile with its own peers and chat.
- In `PORTAL_TELEGRAM_LINK_SOURCE=idp`, the portal does not assign a chat ID and
  cannot correct it: the only writer is the directory.
- An interface name in Linux is up to 15 characters, only lowercase letters,
  digits and hyphen: `_` and uppercase letters are rejected.
- When importing `.conf`, the `notes` field is not transferred: peers have no
  such column.
- Actual delivery of a reset link and codes in Telegram requires a bot with a
  working token: without a token, only failures have been verified.
- A Docker image is not included in the distribution.
- MikroTik and pfSense are not supported.
- Bot messages are in Russian only.

## Roadmap

Directions after v1.6.2. Work has not started, deadlines are not fixed; they are
not included in the current release or bundle:

- AIO Docker Compose for a clean VPS: portal, approver, PostgreSQL, IdP and TLS
  in one stack.
- A third node, quorum, power fence and active checks: two nodes with a data VIP
  are already in the distribution; external HA PostgreSQL, NLB and power fence
  are the administrator's responsibility. Availability of 99.9% remains a
  projected estimate under normal operation, not a guarantee.
- Multi-server in one stack: the portal manages several servers in different
  deployments or VPS.
- Sign-in with both login formats, interface names with `_` and uppercase
  letters, port forwarding from an external network (WAN-ingress DNAT),
  multiple uplinks and route selection, role synchronization with IdP, API
  tokens.

Details are in [docs/ROADMAP.md](docs/en/ROADMAP.md).

## License

AGPL-3.0-only, full text in [LICENSE](LICENSE).

Threat model, file permissions, hardening checklist and vulnerability reporting
procedure are in [docs/SECURITY.md](docs/en/SECURITY.md).
