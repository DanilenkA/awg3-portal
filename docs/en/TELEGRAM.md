# Telegram: bot, token and Mini App

[Русский](../TELEGRAM.md) · English

Telegram in the portal does three things: approves connections of new peers,
delivers recovery codes and password reset links, and opens the Mini App
dashboard. The bot profile is name, descriptions, commands, avatar, menu button.

This is the portalAWG3 Telegram bot. [kc2t](https://github.com/DanilenkA/kc2t),
a standalone product for the sign-in second factor, password reset, recovery and its own
dashboard, has its own Telegram bot and its own dashboard. Do not mix kc2t and
portalAWG3 in one bot and do not use one token for two products:
details of the stack are in [KC2T-INTEGRATION.md](KC2T-INTEGRATION.md).

## Token

The token is read only from the environment:

```text
PORTAL_TELEGRAM_BOT_TOKEN_FILE=/etc/portalawg3/telegram.token
```

or from `PORTAL_TELEGRAM_BOT_TOKEN`. The file is `0600`, one line. In the panel and in
the first-run wizard there is no token field: this is a server setting, not a
panel user setting.

Both processes read the token:

- the portal, to verify the Mini App `initData` signature and build the message
  queue;
- the approver, to apply the profile, send messages and receive
  callbacks.

The value in `portal.env` and `approver.env` must be the same.

The bot is created in BotFather: `/newbot`, name and username. The username and token live
only in BotFather; they are not in `telegram-bot.yaml`.

## Modes

| `PORTAL_APPROVAL_MODE` | Behavior |
| --- | --- |
| `off` | a new peer is applied without approval; the bot is not needed |
| `telegram` | a new peer waits for the peer owner's approval in the chat; without a token the portal does not start |
| `web` | a new peer waits for approval, but everything happens in the panel: the request and the decision are available to the peer owner and admin, there is no chat message, and no token or Telegram link is needed |

In `web` mode the approval lease, request expiry, hourly limit and
`approval.expired` work the same as in `telegram`. The only difference is that the request is not
opened by a handshake and is not queued for the bot: it is created by the
"Request approval" button in the panel, and admin can decide a peer without a request.
The Mini App in this mode works only with a separately configured bot and
a linked chat.

`GET /telegram/status` in `web` responds `available=false` with `reason=web`: this is a
mode state, not a failure, and the panel displays it neutrally. In `off`
the approval endpoints respond with 409 `approval.not_required`.

Switch to `telegram` after the token file exists:
configuration validation runs at startup and fails with
`PORTAL_APPROVAL_MODE=telegram requires ...`.

The second factor does not depend on the approval mode: TOTP always works, and
Telegram as a factor requires a linked chat.

## Bot profile

`deploy/telegram-bot.yaml` is a declarative profile. The approver applies it at
startup and on `SIGHUP`:

```bash
sudo systemctl reload-or-restart portalawg3-approver
# или без systemd
sudo kill -HUP "$(pidof approver)"
```

The profile is the source of truth: changes made through BotFather are overwritten
on the next apply. The username and token are not overwritten.

What is applied: name, short description and description in the `default` and `ru`
languages, command list, menu button (`web_app` with the text "Dashboard"), avatar,
bot settings (`group_addable`, `privacy_mode`, `inline_mode`, `forum_topics`) and
default administrator rights in groups.

Repeated startup is idempotent: if nothing changed, the log shows
`bot profile already up to date` and setters are not called.

Profile path: by default the approver looks for `telegram-bot.yaml` in `../deploy`,
`./deploy`, `../share/portalawg3/deploy` relative to its binary and in `./deploy` of the
working directory. The layout `/usr/local/bin/approver` +
`/usr/local/deploy/telegram-bot.yaml` is found without configuration.
`PORTAL_TELEGRAM_PROFILE` sets the path explicitly. The avatar is specified relative to the
profile file, so the profile and `bot/avatar.png` are installed together.

## Mini App domain

`PORTAL_TELEGRAM_WEBAPP_URL` accepts only an absolute `https://`; an
`http://` or `localhost` value is ignored with a warning in the log. The dashboard button and
the menu button are taken from it.

The Mini App domain is set only in BotFather: `/mybots` → bot → Bot Settings →
Configure Mini App → a domain matching the host of `PORTAL_TELEGRAM_WEBAPP_URL`
character for character. This step is not performed through the API.

Without the domain, the profile is applied partially: the log shows
`menu_button was not applied by Telegram`, and `web_app` buttons are rejected.
The decision message is then sent again with the same
"Approve" and "Reject" buttons, but without the dashboard button: the decision reaches the
peer owner. If Telegram rejects that keyboard too, a text with the dashboard address inside is sent.
The identifier of any successful message is saved, so the queue does not send the request
a second time.

Certificate requirements: public CA, full chain, renewal configured.
Telegram does not open the Mini App with a self-signed or expired certificate.

## What the bot delivers

| Message | When | What is needed |
| --- | --- | --- |
| Connection approval | a peer with mandatory approval sees a handshake | `PORTAL_APPROVAL_MODE=telegram`, the peer owner's chat, a live approver |
| Recovery codes | first chat link, code reissue | the chat is linked |
| Password reset link | `POST /admin/users/{id}/password/reset` with `mode=link` | the chat is linked, a token, `PORTAL_PUBLIC_URL` |

Delivery is transactional. If the message is not sent, the state does not change: the chat
link is not created, the codes stay as before, the link is not issued. Wait
limits: 15 seconds for recovery codes, 5 seconds for confirmation of link sending.
A `queued` response means the message is in the queue, not delivered.

## Queue and heartbeat

The portal does not call the Bot API. It writes the message to a queue in PostgreSQL;
the approver picks it up, sends it and records the result. Consequences:

- the approver can be restarted without losing approvals: the queue is in the database;
- an approval request is created and saved even when the approver is down:
  `POST /peers/{id}/approval/request` does not fail because of a stale
  heartbeat, the message will go out when the bot comes up; the panel shows the
  request as pending sending;
- the panel shows bot availability by heartbeat: if the signal is older than
  30 seconds, `GET /telegram/status` responds `available: false` with the reason
  `heartbeat_stale`; this is a screen state, not a refusal to create a request;
- the only request creation error is that the peer owner has no linked
  chat: response 503 `telegram.unavailable` with text about linking;
- without the approver, approvals and codes are not delivered, but the panel and Mini App
  can make decisions themselves.

A request lives for `PORTAL_APPROVAL_REQUEST_TTL` (5 minutes). If the approver is unavailable
longer, the request expires and the peer owner can request again. This is the queue
limit, not a delivery guarantee.

## Lease after approval

The approval is sliding: it is valid for 30 minutes after the peer's last handshake,
not 30 minutes after the decision. WireGuard itself rekeys under traffic, so
a connected peer extends the window with new handshakes; after 30 minutes of silence the lease
is removed, the peer returns to "Waiting for approval", and traffic stops.
When the peer owner connects again, the handshake will create a new request.

There is no lease expiry notification: the chat gets no message, the peer simply
moves to waiting. The reply to approval in the bot is "Connection is active.",
then a greeting based on local time (`PORTAL_TIMEZONE`); rejection is a short
"Rejected". The login is not repeated in the message, it stays in the audit.

## Chat linking

The link owner is set by `PORTAL_TELEGRAM_LINK_SOURCE`. By default
(`manual`) all three paths below work. In `idp` mode there is one writer, the directory:
the chat ID arrives in the `kc2tTelegramId` claim or the
`PORTAL_LDAP_TELEGRAM_ATTRIBUTE` attribute on every sign-in, and linking, unlinking and editing the
chat ID respond with 409 `telegram.managed_by_idp`, including the admin endpoint and
`/start <code>`. Details and the transition order are in [IDP.md](IDP.md);
end-to-end integration of the stack with kc2t is in [KC2T-INTEGRATION.md](KC2T-INTEGRATION.md).

Three manual paths:

1. In the panel: "Link Telegram" issues a one-time code for 10 minutes; `/start <code>`
   is sent to the chat.
2. In the Mini App: the chat is linked on the first sign-in.
3. An administrator sets the chat ID manually in the "Users" screen. The `/id`
   command shows the chat ID.

Second factor rules depend on the role: for `admin` the chat is a second method alongside
TOTP, both remain usable; for `operator` and `user` the chat replaces TOTP, and the
call requires `replaceTotp=true`, otherwise the response is 409 `mfa.totp_replace_required`.

## Dashboard

The Mini App opens at `/tma`. Sign-in is by `initData` without a password. The dashboard does not
trust a cookie already in the browser: the page always exchanges the signed
`initData` for a session, and the server issues it to the account the chat is linked to.
A cookie of another account is not reused: its session is terminated, so on a shared
device the dashboard will not show someone else's profile. Re-opening the dashboard by the same
account keeps its current session; no new row appears in `sessions`. Without `initData`, or with
an expired or broken signature, the dashboard shows a sign-in error; there is no sign-in by cookie alone.

The client rejects data older than 4 minutes: Telegram reuses the open
window, and `auth_date` remains from the first launch. If the dashboard rejects, close it
and reopen it from the bot.

Diagnostics on screen: `auth_date`, age, Telegram ID, list of fields.
Error codes: `auth.webapp_invalid` — the signature did not match, `auth.telegram_not_linked`
— the chat is not linked to an account.

## What needs verification with a real token

Without the owner's token only rejections were verified. Before going into production,
verify on a live bot:

- applying the profile in full, including the avatar and menu button;
- delivery of the approval request and the decision on it;
- delivery of recovery codes on the first link;
- delivery of the reset link and opening `/reset/{token}` from a phone;
- sign-in to the Mini App on a phone, both Telegram themes, 360 px width.

## Variables

| Variable | Who reads | Meaning |
| --- | --- | --- |
| `PORTAL_TELEGRAM_BOT_TOKEN` / `_FILE` | portal, approver | bot token |
| `PORTAL_TELEGRAM_WEBAPP_URL` | approver | Mini App address, absolute `https://` |
| `PORTAL_TELEGRAM_API_URL` | portal, approver | Bot API address, default `https://api.telegram.org` |
| `PORTAL_TELEGRAM_PROFILE` | approver | profile path |
| `PORTAL_APPROVAL_MODE` | portal | `off`, `telegram` or `web` |
| `PORTAL_APPROVAL_REQUEST_TTL` | portal | request lifetime, 5 minutes |
| `PORTAL_APPROVAL_GRANT_TTL` | portal, approver | sliding lease window after the last handshake, 30 minutes |
| `PORTAL_APPROVAL_POLL_INTERVAL` | portal | approval pass interval: lease, closing requests, new requests by handshake, 10 seconds |
| `PORTAL_TIMEZONE` | approver | timezone of the greeting in the approval reply |
| `PORTAL_PUBLIC_URL` | portal | links in messages and the reset page address |
