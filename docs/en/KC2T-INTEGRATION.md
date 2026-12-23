# Integrating kc2t with AD DS, Keycloak and portalAWG3

[Русский](../KC2T-INTEGRATION.md) · English

kc2t is a standalone product (public repository
[DanilenkA/kc2t](https://github.com/DanilenkA/kc2t), current release v0.1.0);
this guide describes an optional integration with portalAWG3 and does not
restrict kc2t to a single portal.

A guide for an administrator who deploys the stack, tests sign-in and
rolls back changes without reading the source code. The basic sign-in model, roles,
`acr.loa.map`, Telegram linking and rollback are described in [IDP.md](IDP.md). This
document assembles the rollout order, component boundaries, proxy/HA and the acceptance
checklist, and refers to [IDP.md](IDP.md) instead of repeating the same sections.

The names `kc2tTelegramId` and `acr=kc2t` belong to this stack. The value
`acr=kc2t` is an example for the Keycloak mapper, not a universal standard for
any IdP.

## 1. Components and data owners

```text
Browser / Telegram Mini App
        |
        v
portalAWG3 --OIDC--> Keycloak --kc2t provider--> kc2t
   |                    |                         |
   |                    |                         +--> Telegram Bot API
   |                    +--> AD DS / LDAPS <-------+
   +--> PostgreSQL                                  |
                            kc2t --> PostgreSQL ---+
```

The diagram shows component relationships, not the sequence of all traffic. The flows are separate:

- OIDC browser flow: browser → portalAWG3 `/auth/oidc/...` → Keycloak (realm
  `<realm>`) → the `kc2t-telegram` step → kc2t. kc2t sends the confirmation via the
  Telegram Bot API, the provider polls kc2t, after confirmation Keycloak
  returns a code, and portalAWG3 verifies the ID token.
- LDAP/LDAPS: Keycloak reads AD DS through federation; kc2t reads AD DS and resets the
  password over LDAPS through the `svc-kc2t` service account. In this stack portalAWG3
  works through OIDC and gets data only from ID token claims; the portal's LDAP
  does not participate in sign-in.
- Telegram confirmation/reset: kc2t → Telegram Bot API → user chat;
  approve or the confirmation button → kc2t. The pages `/forgot`, `/forgot/wait`,
  `/reset/{token}`, `/tma` and the dashboard are served by kc2t.
- Database queries: portalAWG3 → PostgreSQL (schema 33), kc2t → PostgreSQL (schema 5),
  Keycloak → its own database. The components do not share a schema and do not read each other's databases.

| Component | Data owner | Responsibility |
| --- | --- | --- |
| AD DS | accounts, groups, the `kc2tTelegramId` attribute | authoritative Telegram ID link; only the domain administrator writes the attribute |
| Keycloak | LDAP federation, browser flow, OIDC tokens | issues tokens, runs the flow, passes claims, computes `acr` from the session LoA and the client's `acr.loa.map`; does not store passwords |
| kc2t | Telegram confirmations, reset links, recovery codes, dashboard | confirms the second factor, resets the password over LDAPS, keeps the audit, serves `/forgot`, `/reset`, `/forgot/wait`, `/tma` and the dashboard |
| portalAWG3 | profiles, roles, sessions | verifies the OIDC token, accepts only a trusted `acr`, creates or finds a profile, assigns roles by groups, uses the IdP as the Telegram link source |

**Two products — two bots and two dashboards.** kc2t is a standalone product for the
Telegram second factor, password reset, recovery and its own dashboard. It has its
own Telegram bot (token, Mini App domain and BotFather are configured separately) and
its own dashboard (browser and `/tma`). portalAWG3 is a separate product for
interfaces, peers and connection approval: it has its own Telegram bot
and its own Mini App dashboard. Mixing the two products in one bot or one
dashboard is not allowed: do not use the token of one product for the other and do not
merge their commands and buttons.

The kc2t provider does not set `acr` itself. The provider completes the
`kc2t-telegram` step and tells Keycloak the sign-in succeeded; `acr` is computed by
Keycloak's `AcrProtocolMapper` from the session authentication level (LoA) and the
client's `acr.loa.map` attribute. portalAWG3 reads `acr` from the verified ID token, not from
query parameters or userinfo.

## 2. Realm, flow and clients

Example for realm `<realm>` and a second realm `<second-realm>`:
`KC2T_REALM=<realm>`, `KC2T_ALLOWED_REALMS=<realm>,<second-realm>`, portalAWG3 issuer
`https://kc.example.com/realms/<realm>`.

- `KC2T_ALLOWED_REALMS` is an allowlist for reset/logout: the public pages
  `/forgot`, `kc2tctl reset-password --realm` and session termination. This is not a list
  of OIDC issuers. The portal issuer remains
  `https://kc.example.com/realms/<realm>`.
- The confirmed and verified scheme is realm-wide `browserFlow=kc2t browser` in
  every realm where kc2t is used. The template
  `deploy/keycloak/kc2t-realm.json.tmpl` sets `browserFlow: "kc2t browser"`;
  client-level `authenticationFlowBindingOverrides` are not required and are not used in the verified
  scheme. All browser flow clients of that realm go through the kc2t flow;
  a client that needs the stock Keycloak flow needs a separate realm.
- In the flow, `auth-cookie` and the `kc2t forms` subflow sit at the same level as
  `ALTERNATIVE`; inside the subflow, `Username Password Form` and `kc2t-telegram` are
  `REQUIRED`. A live SSO cookie skips Telegram; `prompt=login` requires
  fresh authentication. `prompt=login` is a parameter of a specific authorization
  request, not a realm setting or client attribute; the kc2t dashboard adds it
  to every request. The portalAWG3 OIDC adapter (`AuthorizationURL` in
  `internal/adapters/oidc/oidc.go`) adds only PKCE S256 and nonce and does not
  force `prompt=login` automatically. You cannot promise a fresh Telegram challenge on
  every portal sign-in. `auth-cookie` cannot be disabled globally.

Client `portalawg3`:

| Parameter | Value |
| --- | --- |
| type | `confidential` |
| standard flow | enabled |
| PKCE | `S256`, required |
| Valid redirect URI | `https://vpn.example.com/auth/oidc/callback`, exact match |
| `acr.loa.map` | `{"kc2t":1}` |

Do not add a separate hostname for each ingress: the portal and Keycloak
use one external hostname for the portal and one hostname for Keycloak.

Claims and mappers:

| Claim | Source and setting | Purpose |
| --- | --- | --- |
| `preferred_username` | LDAP federation username = `sAMAccountName` without the domain | portal profile login; `UpsertIdentity` links by `lower(login)` |
| `groups` | group mapper from AD for `cn=awg3porta_*`, `full.path=false` | portal roles: `awg3porta_admin`, `awg3porta_operators`, `awg3porta_users` |
| `kc2tTelegramId` | user attribute mapper from the same-named AD attribute | Telegram link with `PORTAL_TELEGRAM_LINK_SOURCE=idp` |
| `acr` | `acr.loa.map={"kc2t":1}` and the session LoA | trusted second factor; `amr` is not required |

- `{"kc2t":1}`: a fresh sign-in through kc2t gives LoA 1 → `acr=kc2t`. Sign-in only
  by SSO cookie gives LoA 0 → `acr=0`; Telegram is not requested again, but
  portalAWG3 with `auto` and `PORTAL_OIDC_TRUSTED_ACR=kc2t` requires its own local
  MFA. This is not a bypass of the portal's second factor.
- `{"kc2t":0}` counts both the fresh sign-in and SSO as kc2t. The value `{"kc2t":1}` is stricter:
  `acr=0` distinguishes SSO from a fresh confirmation. Changing it to `{"kc2t":0}`
  is allowed only as a deliberate administrator decision.
- `amr` is not required for the integration. The proof is the trusted `acr` from the
  verified ID token: signature, issuer, audience and nonce are verified by
  `internal/adapters/oidc/oidc.go`; a value from the query string or userinfo is not
  accepted.
- Portal roles come only from `awg3porta_admin`, `awg3porta_operators`,
  `awg3porta_users`. Other directory groups, including the directory administrator
  group, grant no roles in the portal and are not read by the portal.
- The name of the mandatory AD access group for kc2t is set by `KC2T_AD_GROUP_DN`; this is a
  deployment parameter, not a fixed product name.

## 3. portalAWG3 configuration

Example without secrets:

```ini
PORTAL_AUTH_MODE=oidc
PORTAL_AUTH_MFA_MODE=auto
PORTAL_OIDC_ISSUER=https://kc.example.com/realms/<realm>
PORTAL_OIDC_CLIENT_ID=portalawg3
PORTAL_OIDC_CLIENT_SECRET_FILE=/etc/portalawg3/oidc-secret
PORTAL_OIDC_REDIRECT_URL=https://vpn.example.com/auth/oidc/callback
PORTAL_OIDC_GROUPS_CLAIM=groups
PORTAL_OIDC_ADMIN_GROUPS=awg3porta_admin
PORTAL_OIDC_OPERATOR_GROUPS=awg3porta_operators
PORTAL_OIDC_TRUSTED_ACR=kc2t
PORTAL_OIDC_TELEGRAM_CLAIM=kc2tTelegramId
PORTAL_LDAP_TELEGRAM_ATTRIBUTE=kc2tTelegramId
PORTAL_TELEGRAM_LINK_SOURCE=idp
```

- `PORTAL_OIDC_CLIENT_SECRET_FILE` is a `0600` file with the client secret. Secrets,
  DSN, LDAP bind and other passwords are configured per [INSTALL.md](INSTALL.md) and
  [IDP.md](IDP.md); the example contains only file names.
- `PORTAL_AUTH_MODE=oidc` allows only OIDC sign-in: `POST /auth/ldap/login`
  responds with 404 `auth.provider_disabled`, and `/auth/providers` shows only
  OIDC. The `PORTAL_LDAP_*` block remains for reading groups, profile and the
  `kc2tTelegramId` attribute; see "Mode and providers" in [IDP.md](IDP.md).
- `PORTAL_AUTH_MFA_MODE=auto` requires an OIDC provider and at least one non-empty
  trust list; here it is `PORTAL_OIDC_TRUSTED_ACR=kc2t`. An empty or foreign
  `acr` leaves the local factor required (fail closed).
- The `validateTelegramLinkSource` check in `internal/platform/config/auth.go`:
  with `PORTAL_TELEGRAM_LINK_SOURCE=idp`, enabled OIDC requires a non-empty
  `PORTAL_OIDC_TELEGRAM_CLAIM`, and configured LDAP (`PORTAL_LDAP_URL`) requires
  a non-empty `PORTAL_LDAP_TELEGRAM_ATTRIBUTE`. With `PORTAL_LDAP_URL` set,
  a claim alone is not enough: the portal does not start, with the error
  `PORTAL_TELEGRAM_LINK_SOURCE=idp requires PORTAL_LDAP_TELEGRAM_ATTRIBUTE with
  PORTAL_LDAP_URL`. No separate portalAWG3 code change is needed for the stack:
  the required parameters exist in 1.5.0 and newer, and with `PORTAL_LDAP_URL` set it is enough
  to set `PORTAL_LDAP_TELEGRAM_ATTRIBUTE=kc2tTelegramId`.
- `UpsertIdentity` in `internal/store/users.go`: inside a transaction it looks up
  `user_identities` by `provider` + `subject`; if there is no identity, it looks up
  the user by `lower(login)` (`login` from `preferred_username`); if not found,
  it creates a new profile. With `preferred_username=sAMAccountName`,
  a repeated sign-in does not create a second profile. There is no automatic merge of arbitrary
  old duplicates: no match by email and no identity merge by an
  administrator is provided. Duplicates are resolved in AD or in the mapper before
  OIDC is enabled.
- If `groups` contains neither `awg3porta_admin` nor `awg3porta_operators`,
  the `user` role applies. Group lists by `sub` are a bootstrap path, not a
  replacement for AD groups.

## 4. Telegram link and migration

AD DS is the source of the Telegram link and its revocation. Only the domain
administrator writes `kc2tTelegramId`. Changing or clearing `kc2tTelegramId` and removing a
user from the mandatory AD access group close the kc2t dashboard on the
next request: `AuthorizeSession` re-checks the link, chat and group, writes
`cabinet.access_denied` on refusal and ends the session. In the portal
the link and role are updated from claims on every sign-in.

Transition `manual → idp`:

1. Dump the portal database and save `secret.key` per [UPGRADE.md](UPGRADE.md).
2. Fill in `kc2tTelegramId` for everyone who needs Telegram and make sure the
   claim reaches the ID token.
3. Enable `PORTAL_TELEGRAM_LINK_SOURCE=idp`, `PORTAL_OIDC_TELEGRAM_CLAIM` and
   the LDAP attribute if `PORTAL_LDAP_URL` is set.
4. On startup the portal deletes `telegram_links` rows that the IdP did not
   confirm (`source<>'idp'` or `synced_at IS NULL`), with the
   `telegram.link_cleared` event and `reason=idp_mode_enabled`. This is the expected
   source migration; on the next sign-in the link is restored from AD.
5. Manual paths in `idp` respond with 409 `telegram.managed_by_idp`, including
   the admin endpoint and the bot `/start <code>`.

Rollback to `manual`, `on`, `ldap`/`mixed` is described in the "Rollback" section of
[IDP.md](IDP.md). On the first start in `idp`, manual links are already deleted;
switching back does not restore them automatically. `source=idp` rows
keep working. Returning to `PORTAL_AUTH_MFA_MODE=on` enables the local
factor on all sign-ins.

Rollout order:

1. Back up the database and keys; verify that `kc2tTelegramId` is filled in.
2. AD DS: the `kc2tTelegramId` attribute, the `awg3porta_*` role groups, the mandatory
   kc2t access group.
3. Keycloak: the `portalawg3` and `kc2t-cabinet` clients, mappers, `acr.loa.map`,
   realm-wide `browserFlow=kc2t browser` (the confirmed scheme, without
   client-level overrides) and `kc2t.forgot.url` in every realm.
4. kc2t: realm and allowlist, trusted proxies, flow, theme; check `/readyz` and
   discovery.
5. portalAWG3: the configuration from section 3; portal migration as a separate step.
6. Control sign-in with a test account: claims, `acr`, link, role.
7. Switch the remaining users after a successful control check.

## 5. Reset, recovery and dashboard

- `/forgot` and `/reset/` are served by kc2t, not Keycloak. The "Forgot password?"
  link on the Keycloak login page leads to `<kc2t.forgot.url>?realm=<realm>` (kc2t
  theme); the `kc2t.forgot.url` realm attribute is set in every realm, without it
  the link is hidden.
- Reset honors `?realm=<realm>`; the realm is stored in the sealed reference,
  `password_resets`, rate limits, audit and session termination. `/forgot/wait?ref=...`
  shows `pending`, `sent` or `expired` via `<meta refresh>` without
  JavaScript. The one-time reset link is valid for 15 minutes; the form does not reveal
  whether the account exists: the response is the same for an existing and a
  missing login. Five failed submissions cancel the link; an expired or
  used link does not open the form.
- The AD password is changed over LDAPS by writing `unicodePwd` from `svc-kc2t`, which has
  only the reset/change password delegation in `OU=kc2t`. The account cannot write
  `pwdLastSet` or do a general write, so the response carries
  `forced_change:false`: the user is not required to change the password at the next
  sign-in and uses the issued one until changing it in the dashboard. `minPwdAge` in AD
  blocks a password change, not a reset; there is no need to weaken the AD policy.
- After a successful reset, kc2t terminates the Keycloak sessions of the realm the reset
  belongs to.
- Recovery codes: ten codes of 10 base32 characters each are shown once and
  checked once. Regeneration requires Telegram confirmation, revokes the
  previous set and is not available to an administrator on a user's behalf. Five wrong
  codes block entry for 15 minutes; the lockout is computed from `audit` rows and
  clears by itself, there is no unlock command. Codes are stored as HMAC-SHA256 with the
  `recovery-code.key` key outside the database.
- The kc2t dashboard and the portalAWG3 dashboard are different products with different sessions and
  different bots; signing in to the portalAWG3 Mini App does not open the kc2t dashboard, and
  vice versa. kc2t's own dashboard serves `/forgot`, `/reset`, `/forgot/wait`
  and `/tma`; portalAWG3 has its own `/tma` for peers.
- The kc2t browser dashboard and Mini App use different sessions. The browser dashboard is an
  OIDC redirect, a sealed cookie for 8 hours (`HttpOnly; Secure; SameSite=Lax`),
  the authorization request is a sealed cookie for 10 minutes. The Mini App is opened at `/tma` and
  sends `initData` to `POST /auth/tma` (HMAC with the bot token, `auth_date` no
  older than 5 minutes with a 60-second allowance), and receives the same sealed session for 2 hours.
  There is no OIDC redirect inside the Telegram WebView. Every dashboard request
  re-checks the `kc2tTelegramId` link, chat and AD group.
- Secrets, DSN, reset links, recovery codes and Telegram IDs do not appear
  in examples or logs.

## 6. Reverse proxy, Cloudflare Tunnel and trusted proxies

The verified deployment paths are Angie reverse proxy and Cloudflare Tunnel
(cloudflared). Both work with one public hostname, the same
`KC2T_PUBLIC_URL` on the nodes, realm-wide `browserFlow=kc2t browser` and the
`kc2t.forgot.url` attribute in every realm.

| Path | How it is set up | Status |
| --- | --- | --- |
| Angie | `https://kc2t.example.com` → upstream both nodes `:8090` | confirmed and verified |
| Cloudflare Tunnel | public `https://kc2t.example.com` → cloudflared on the node → node origin | confirmed and verified |
| direct origin | HTTP to the node address `<node-ip>:8090` | diagnostic origin access |
| Cloudflare → Angie | public hostname → Angie → nodes; only if such a chain is configured | conditional option |

Cloudflare → Angie is a conditional option. Do not claim it is confirmed unless the
chain is configured.

Example model:

- public HTTP on each node: `<node-ip>:8090` (`192.0.2.11:8090`,
  `192.0.2.12:8090`);
- admin and metrics: `127.0.0.1:8081`, never an Angie or
  cloudflared upstream; public vhosts and the connector respond with 404 on `/healthz`,
  `/readyz`, `/metrics`, `/admin`;
- Angie upstream: both node IPs (`192.0.2.11:8090`, `192.0.2.12:8090`), not
  loopback; `least_conn`, `max_fails=1 fail_timeout=10s`, sticky sessions are not
  needed;
- Cloudflare origin: the node IP with `httpHostHeader=kc2t.example.com`; the connector on
  each node connects to that node's `KC2T_HTTP_ADDR`;
- internal split-horizon DNS leads to Angie, external DNS leads to Cloudflare;
- `KC2T_TRUSTED_PROXIES` contains loopback (`127.0.0.1/32`, `::1/128`), the
  Angie address, the tunnel connector source address and the node's own `/32` for the local
  connector. The list is minimal: trusting a whole subnet without necessity is not
  allowed. A bare IP without a mask is rejected at startup; the mask and IPv4-mapped IPv6
  are normalized.

Client IP:

- only from a trusted transport peer does kc2t iterate sources in order
  `CF-Connecting-IP` → `X-Real-IP` → the first valid address in
  `X-Forwarded-For`. An empty or invalid value passes the turn to the next one;
  if nothing is present, the transport peer remains.
- from an untrusted peer, forwarding headers are ignored and `RemoteAddr` is used:
  the audit IP and the rate limit bucket cannot be changed by a header.
- Angie, after `real_ip_recursive on` with `set_real_ip_from` for the real previous
  hops, overwrites the incoming `CF-Connecting-IP`, `X-Real-IP`,
  `X-Forwarded-For` with the value of `$remote_addr`. `$proxy_add_x_forwarded_for` does not
  replace incoming headers and preserves spoofed values; do not use it in the Angie config.
- `proxy_next_upstream` does not include `non_idempotent`: `POST /forgot`, `/reset`,
  `/consume` and other non-idempotent POSTs must not be retried on the next
  upstream.
- reset and dashboard responses carry `Cache-Control: no-store`; external CSS requires
  `style-src 'self'` in the CSP.
- `KC2T_TRUST_PROXY=true` without a list is kept for compatibility and accepts
  only `CF-Connecting-IP`; new installations set an explicit CIDR list and keep the
  legacy flag `false`.

## 7. HA and database migrations

- HTTP and Mini App run active/active on both nodes. Sealed dashboard cookies
  with a shared `secret.key` are served by either node without sticky sessions; on
  every request the AD link and group are re-checked.
- The Telegram poller, delivery and retention are performed by a single owner of the PostgreSQL
  lease `telegram-poller`: renewal every 10 s, expiry 30 s without renewal,
  retry 1 s. The epoch grows on acquisition, renewal checks owner and epoch;
  the previous owner cannot continue after losing the lease. An advisory lock
  can speed up role handover but does not replace the lease. Graceful stop releases the
  role immediately; crash takeover is bounded by the lease TTL, up to 30 s. A second poller with the same
  token would get a `getUpdates` conflict.
- Keycloak session availability depends on its Infinispan/JGroups cluster and the shared
  Keycloak database; this is not a guarantee of the kc2t lease. The Keycloak SSO session
  and the kc2t dashboard sealed session are not interchangeable.
- kc2t uses schema 5 (`00001`…`00005`), portalAWG3 uses schema 33. These are
  different migrations and different release boundaries; rolling back the portal schema does not roll back
  kc2t, and vice versa.
- kc2t migrations are run by one one-shot migrator;
  `KC2T_DB_MIGRATE_ON_START=false` on both nodes. Re-applying does not
  change the schema; additive migrations allow the old binary to keep
  serving.
- kc2t has its own drain: `POST /admin/v1/drain` on the private listener
  (`kc2tctl drain`) turns `/readyz` into 503 while leaving `/healthz` at 200;
  `POST /admin/v1/resume` returns the node to rotation. Drain does not release the
  lease and does not abort in-flight requests; after it, the node is stopped in the normal way.
  portalAWG3 has its own drain (`/readyz` 503 and background role handover); it is a
  different product and a different `/readyz`.
- Do not copy from portalAWG3 into kc2t the data VIP, keepalived, NAT shim,
  portal-agent and WireGuard failover: kc2t has no data plane.
- Backup and rollback: the binary, JAR, env, unit, and the client and flow configuration
  are restored from backup. The database is rolled back only by a separate administrator
  decision after analyzing migrations; automatic DB rollback is not
  provided. `secret.key` and `recovery-code.key` are stored with the database backup and
  separately from the database storage.

## 8. Limitations and acceptance checklist

Limitations:

- The guide describes normative behavior and rollout order. Acceptance results for a
  specific deployment and a release sign-off are not claimed in this document.
- `prompt=login` is not added automatically by the portalAWG3 OIDC adapter: a fresh
  Telegram challenge on every portal sign-in is not guaranteed. A live Keycloak SSO cookie
  skips Telegram, and with `{"kc2t":1}` the portal requires local MFA
  because of `acr=0`.
- The portal profile is linked only by a case-insensitive match of `preferred_username` with the
  login; there is no automatic merge of old duplicates.
- Database rollback is not automated; the binary and flow are restored from backup, the
  database schema is rolled back only by a separate administrator decision.

- [ ] Fresh login with `prompt=login`: password → Telegram approve → `acr=kc2t`;
      correct `preferred_username`, `groups`, `kc2tTelegramId`.
- [ ] Repeated SSO without a new Telegram challenge; separately verified that with
      `{"kc2t":1}` the portal requires local MFA because of `acr=0`; `prompt=login`
      again requires fresh authentication.
- [ ] Reset in every realm: the link is one-time, the AD password is changed, logout
      is performed in the same realm, the form does not reveal whether the user exists.
- [ ] Recovery: the old set is revoked after regeneration, a new code works once,
      lockout triggers after five errors.
- [ ] Proxy/HA: Angie and Cloudflare Tunnel (cloudflared) serve one
      public hostname; spoofed headers from an untrusted peer are ignored, POST
      is not duplicated, rolling stop and lease handover do not leave two pollers,
      both nodes serve the dashboard.
- [ ] Permissions and isolation: admin, operator and user get their roles; realm-wide
      `browserFlow=kc2t browser` and `kc2t.forgot.url` are set; re-running the
      configuration produces no drift.

| Symptom | First check | Document |
| --- | --- | --- |
| missing Telegram link | `kc2tTelegramId` in AD and the claim in the ID token; `telegram.link_cleared`, `telegram.link_invalid`, `telegram.link_conflict` events in the audit | [IDP.md](IDP.md), [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| wrong `acr` | `acr.loa.map` of the `portalawg3` client, fresh sign-in or SSO, `acr` in the ID token | [IDP.md](IDP.md), [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| a foreign Keycloak theme breaks login | the theme lacks `login-kc2t-wait.ftl`; the fallback names the theme and `theme-merge.sh`; merge the kc2t templates or switch the realm to `kc2t`/`kc2t-v2` | kc2t documentation: KEYCLOAK |
| 502/504 through Angie | node upstream addresses and port, `KC2T_HTTP_ADDR` bind, firewall for Angie and the connector source, timeouts | kc2t documentation: REVERSE-PROXY |
| the portal does not start because of the LDAP attribute | error `PORTAL_TELEGRAM_LINK_SOURCE=idp requires ... LDAP_TELEGRAM_ATTRIBUTE`; set the attribute or remove `PORTAL_LDAP_URL` | [IDP.md](IDP.md), [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| duplicate profiles | `preferred_username` in the ID token equals `sAMAccountName`; `UpsertIdentity` looks up by `lower(login)`; old duplicates are not merged automatically | [IDP.md](IDP.md) |
| a request arrives with the wrong client IP | `KC2T_TRUSTED_PROXIES` contains the exact CIDR of the source; Angie overwrites headers with `$remote_addr`; an untrusted peer gives `RemoteAddr` | kc2t documentation: REVERSE-PROXY |

Related documents: [IDP.md](IDP.md), [INSTALL.md](INSTALL.md),
[SECURITY.md](SECURITY.md), [TELEGRAM.md](TELEGRAM.md),
[TROUBLESHOOTING.md](TROUBLESHOOTING.md), [UPGRADE.md](UPGRADE.md),
[HA-TOPOLOGY.md](HA-TOPOLOGY.md), [HA-RUNBOOK.md](HA-RUNBOOK.md),
[HA-ACCEPTANCE.md](HA-ACCEPTANCE.md).
