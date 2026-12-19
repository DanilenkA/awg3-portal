# deploy

[Русский](README.md) · English

Files included in the bundle that describe how the portal and bot are started.
Installation is described in [docs/en/INSTALL.md](../docs/en/INSTALL.md); this
file explains what is in the directory and what requirements Telegram imposes.

## Contents

| File | Purpose |
| --- | --- |
| `env.example` | all environment variables with comments and default values |
| `systemd/portalawg3.service` | portal unit: user `portalawg3`, `CAP_NET_ADMIN`, `CAP_NET_RAW`, `StateDirectory`, `RuntimeDirectory` |
| `systemd/portalawg3-approver.service` | Telegram bot unit |
| `telegram-bot.yaml` | bot profile: name, descriptions, commands ru/en, menu button, permissions, avatar |
| `bot/avatar.png` | avatar; the path in the profile is resolved relative to the profile file |
| `systemd/portalawg3-agent.service` | `portal-agent` unit; HA bundle only |
| `ha/` | HA deployment examples; HA bundle only |

`deploy/ha/` holds samples for the administrator, not installation files. The
single bundle contains neither `ha/` nor the agent unit; they are included only
in the HA bundle `portalawg3-<version>-ha-bundle.tar.gz`, installation is in
[docs/en/HA-INSTALL.md](../docs/en/HA-INSTALL.md).

## Bot profile

The approver is the only process that talks to the Bot API. It applies the
profile at start and on `SIGHUP`: it reads the current bot state with getters
and calls a setter only when there is a difference.

```bash
sudo systemctl reload-or-restart portalawg3-approver
```

The profile is the source of truth: changes via BotFather are overwritten on
the next application. Username and token are not stored in the profile.

Default path: `telegram-bot.yaml` is searched in `../deploy`, `./deploy`,
`../share/portalawg3/deploy` relative to the approver binary and in `./deploy`
of the working directory. The layout `/usr/local/bin/approver` +
`/usr/local/deploy/telegram-bot.yaml` is found without configuration;
`PORTAL_TELEGRAM_PROFILE` sets the path explicitly.

Repeated start is idempotent: if nothing changed, the log contains
`bot profile already up to date`.

## HA deployment

`deploy/ha/` holds samples for two nodes: `network.example.yml` (agent
inventory), `agent.env.example`, keepalived configuration and lease test, Angie
upstream, health check and host shim with an nftables example. Installation is
in [docs/en/HA-INSTALL.md](../docs/en/HA-INSTALL.md), operations in
[docs/en/HA-RUNBOOK.md](../docs/en/HA-RUNBOOK.md).

- `network.example.yml`: `version: 3` with a `data_vips` block; an address
  belongs to an interface group, not a single interface. Top-level `routes`
  (`to`/`via`) set a route in the main table through another tunnel. Versions 1
  and 2 are read as before; a duplicate address between blocks is an error.
- `portal.env`: `PORTAL_WEB_INGRESS` selects ingress: `vip`, `nlb`,
  `cloudflared` or `loopback`. A web VIP is mandatory only in `vip`; in
  `cloudflared` and `loopback`, `PORTAL_HTTP_ADDR` must be a loopback address.
  `cloudflared` publishes the panel via Cloudflare Tunnel on each node; the
  internal Angie/NLB can work simultaneously, proxying to the same portal
  loopback port (or use `nlb` mode with the node address if the NLB reaches the
  portal directly). Details are in
  [docs/en/HA-INSTALL.md](../docs/en/HA-INSTALL.md).
- Keepalived moves only the data VIP. The portal does not program the web
  address in any mode.
- NAT exceptions (`except`) and egress to the client/mesh zone are configured in
  the panel, not in these files.
- `/placement-groups` is an API path. There is no separate SPA page: placement
  groups live on the "Cluster" screen and on the interfaces page.

## Domain and certificate

1. Public HTTPS address of the portal. `PORTAL_TELEGRAM_WEBAPP_URL` accepts only
   an absolute `https://`; `http://` and `localhost` are rejected.
2. A valid public CA certificate for this address with the full chain: Telegram
   does not open the Mini App with a self-signed or expired certificate.
3. Mini App domain in BotFather: `/mybots` -> bot -> Bot Settings -> Configure
   Mini App -> a domain matching the host of `PORTAL_TELEGRAM_WEBAPP_URL`. This
   step is not performed via API.

Without the third step, the profile is applied partially: the log contains
`menu_button was not applied by Telegram`, `web_app` buttons are rejected, and
messages arrive without the dashboard button. Approval decisions are still
delivered.

## Minimum variables

`portal.env`:

```text
PORTAL_PUBLIC_URL=https://vpn.example.com
PORTAL_ENDPOINT_HOST=vpn.example.com
PORTAL_DB_DSN_FILE=/etc/portalawg3/db.dsn
PORTAL_SECRET_KEY_FILE=/etc/portalawg3/secret.key
PORTAL_TELEGRAM_BOT_TOKEN_FILE=/etc/portalawg3/telegram.token
PORTAL_APPROVAL_MODE=telegram
PORTAL_SPA_DIR=/opt/portalawg3/frontend
```

`PORTAL_ENDPOINT_HOST` is needed while no interface has the "Server" field set:
without both values the portal cannot build the client `.conf`.

`approver.env`:

```text
PORTAL_DB_DSN_FILE=/etc/portalawg3/db.dsn
PORTAL_TELEGRAM_BOT_TOKEN_FILE=/etc/portalawg3/telegram.token
PORTAL_TELEGRAM_WEBAPP_URL=https://vpn.example.com/tma
PORTAL_PUBLIC_URL=https://vpn.example.com
```

`PORTAL_PUBLIC_URL` is needed not only for links in messages: without it,
`POST /peers/{id}/config-links` and password reset by link respond 409. The
token is read by both processes: the portal validates `initData`, the approver
sends messages.

The full analysis of variables is in
[docs/en/INSTALL.md](../docs/en/INSTALL.md). Configuring the bot, approval modes
and Mini App is in
[docs/en/TELEGRAM.md](../docs/en/TELEGRAM.md).
