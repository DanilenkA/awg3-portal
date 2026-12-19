# Security

[Русский](../SECURITY.md) · English

The portal manages network access and stores peer private keys. This document
describes the threat model, the measures taken and a checklist for installation.

## What is protected

| Asset | Where it is stored | How it is protected |
| --- | --- | --- |
| private keys of interfaces and peers | PostgreSQL, fields in AES-GCM | master key `secret.key` outside the database |
| account passwords | IdP | the portal does not store passwords |
| sessions | PostgreSQL, `HttpOnly` cookie | random token, CSRF, 12-hour lifetime |
| recovery codes | PostgreSQL | argon2id, single-use |
| password reset links | PostgreSQL | only sha256 of the token, 15 minutes, one-time |
| bot token | `0600` file or environment | file permissions, check at startup |
| passwords of LDAP, OIDC, Keycloak service accounts | `0600` files | file permissions, read at startup |

The master key is useless without a dump, and a dump without the key does not
allow reading peer keys. Store them together and off the server: a copy of the
database goes to backup, so the key must go there too.

## Threat model

| Threat | Mitigation |
| --- | --- |
| session cookie theft | `HttpOnly`, `Secure`, `SameSite=Lax`, CSRF bound to the token and origin |
| CSRF on mutations | `X-CSRF-Token` header plus checking `Origin` against `Host` |
| password brute force | limit of 10 attempts per 5 minutes per address and login, lockout after 4 wrong factor codes |
| recovery code brute force | single-use codes, account lockout for an hour |
| account takeover via reset | single-use link for 15 minutes, delivery only to the linked chat, limit of 20 attempts per 10 minutes |
| Mini App `initData` forgery | HMAC with the bot token, data older than 4 minutes rejected |
| reading someone else's peer | server-side filtering, another user's object returns 404 |
| access to `/metrics` from outside | separate listener on `127.0.0.1:9090`; the public port returns 401/404 |
| installer substitution on disk | sha256 in metadata, verified before every download |
| writing outside the file directory | only a base name is accepted; paths and `..` are rejected |
| SSRF through Keycloak settings | URL validation: only `http`/`https`, no userinfo, query or fragment, loopback and `0.0.0.0` rejected |
| request body overflow | 1 MiB by default, uploads bounded by `PORTAL_ARTIFACTS_MAX_BYTES` |
| API response tampering | CSP `default-src 'none'`, `nosniff`, `Referrer-Policy: no-referrer` |
| XSS in the panel | CSP `script-src 'self'`, `connect-src 'self'`, `object-src 'none'`; third-party scripts and data leakage via `fetch`/`EventSource` are forbidden |
| panel clickjacking | CSP `frame-ancestors 'none'` on all screens except `/tma`; `X-Frame-Options: DENY` |

Out of scope: host compromise, IdP compromise, an attacker with access to
`secret.key` and the dump, attacks on the network between the portal and PostgreSQL.

## Authentication and sessions

- Login only through the IdP. Modes `dev` and `disabled` are allowed only on a
  loopback address: a proxy on top of them publishes the API without login, and
  the configuration check catches this.
- The session is stored on the server; the cookie carries a random token. The
  lifetime is `PORTAL_AUTH_SESSION_TTL`, 12 hours by default.
- Cookie: `HttpOnly`, `SameSite=Lax`, `Secure` when
  `PORTAL_AUTH_SECURE_COOKIES=true` (the default). `Secure` can be disabled only
  for local debugging.
- All unsafe methods require `X-CSRF-Token`. The token is issued by `GET /auth/me`.
  If the browser sent `Origin`, it must match `Host` including the port.
- A cookie that is not in the database (the dump was restored, the session was
  revoked) is treated as absent: login and other public methods work without a
  CSRF token, which the client can no longer obtain. A valid session keeps the
  check, and mutating authenticated routes without a token still return 403.
- The second-factor challenge lives in a separate cookie
  `portalawg3_mfa` for 5 minutes; no session is created until the factor is
  passed.
- Logout deletes the session on the server, not just the cookie.

## Second factor

- TOTP is mandatory by default (`PORTAL_AUTH_MFA_MODE=on`). A new account goes
  through enrolment on first login.
- `PORTAL_AUTH_MFA_MODE=auto` skips the local factor only for an OIDC login whose
  verified ID token contains a trusted `acr` or `amr`
  (`PORTAL_OIDC_TRUSTED_ACR`, `PORTAL_OIDC_TRUSTED_AMR`). LDAP and OIDC without
  such a claim go through the local factor. A missing claim, an empty value or a
  parse error means the local factor is mandatory. `auto` does not start without
  OIDC or without at least one trust value.
- Recovery codes: 5 codes of 12 characters each, argon2id, single-use. They are
  delivered to the chat or shown once.
- TOTP activation is atomic: first the codes are delivered, then the factor and
  hashes are written in one transaction. A delivery failure leaves the account
  unchanged.
- Four wrong codes lock the account for an hour. Unlocking is done by an
  administrator in the panel or with the `portal mfa unlock` command on the host.
- `PORTAL_AUTH_MFA_MODE=off` removes the factor from all accounts. This is
  break-glass, not a permanent mode: turn it back on immediately after access is
  restored.

## Roles and isolation

End-to-end setup of the AD DS + Keycloak + kc2t stack, trusted proxies and
boundaries between components is in [KC2T-INTEGRATION.md](KC2T-INTEGRATION.md).
kc2t has its own Telegram bot and its own dashboard; portalAWG3 has its own bot and
Mini App dashboard; the two products cannot be mixed in one bot.

- The role comes from an IdP group. A role cannot be assigned locally.
- The directory administrator is responsible for the `kc2tTelegramId` attribute
  and for membership in role groups. The portal only reads the claim or attribute:
  a chat ID cannot be assigned from the panel, and manual paths return 409
  `telegram.managed_by_idp`. An error in the attribute takes Telegram away from a
  person or matches someone else's chat; both cases remain in the audit
  (`telegram.link_rebound`, `telegram.link_conflict`,
  `telegram.link_invalid`).
- Lists are filtered on the server: `operator` sees its own interfaces and
  others' interfaces by grant, `user` sees its own peers. Another user's object
  returns 404, not 403: the existence of the object is not disclosed.
- Operator grants (`view`, `toggle` peers, `create` peers) are stored in the
  portal and are not transferred to the IdP. They do not give access to keys or
  configurations: downloading `.conf`, rotation, connection approval and the
  server configuration remain with the peer owner and `admin`. Grants are managed
  only through the admin endpoints `/admin/interfaces/{id}/grants`; a change is
  recorded in the audit as `user.interface_grant_changed`.
- The peer owner can change only the "Enabled" toggle.
- Bulk actions in the panel do not bypass the rules: only accessible rows are
  selected, and only panel objects are written to the firewall.
- Deleting or disabling yourself and the last active administrator is forbidden.

## Secrets and files

- All secrets from files are read with a `0600` mode check: group and other bits
  must be zero. Otherwise the portal does not start.
- Master key: base64 of 32 bytes. The portal checks the length and decoding.
- Peer private keys are encrypted with AES-GCM; the encryption key is not stored
  in the database.
- The bot token is used to verify `initData` and as the basis for the delivery
  key.
- Passwords, temporary passwords, link tokens, recovery codes and private keys
  never get into the audit or the log. This is checked by tests.

## Network

- The portal listens on `PORTAL_HTTP_ADDR`, `127.0.0.1:8080` by default.
  Externally, only the administrator's TLS terminator is in front: Angie, NLB or
  Cloudflare Tunnel (`cloudflared`). With `cloudflared`, the portal listens on
  loopback only, TLS terminates on the Cloudflare side, and the connector
  connects to `127.0.0.1:8080`.
- An external Cloudflare Tunnel and an internal Angie/NLB can work at the same
  time on one public hostname: external DNS points to Cloudflare, internal
  split-horizon DNS points to Angie/NLB; Angie on the node proxies to the same
  loopback port of the portal.
- `PORTAL_TRUSTED_PROXIES` is a CIDR list of trusted proxies and connectors. Only
  from a trusted peer does the portal read `CF-Connecting-IP`, then `X-Real-IP`,
  then the first valid `X-Forwarded-For`; for everyone else it uses the connection
  address. Angie must overwrite client headers with `$remote_addr`, not
  `$proxy_add_x_forwarded_for`.
- If the TLS terminator is on another node, the portal listens on an address
  reachable from it, and the firewall allows the port only from its address.
  Example deployment: `0.0.0.0:8080` plus an nftables rule that accepts the port
  only from the NLB address.
- `/metrics` is not exposed externally. Scraping is served by a separate listener
  `PORTAL_METRICS_ADDR` (`127.0.0.1:9090` by default, loopback only, empty means
  disabled). The public port returns 401/404. Do not listen on an external
  address: the configuration rejects such a start.
- The portal firewall applies the `inet awgportal` table and works fail closed:
  without a policy, traffic is not passed.
- Anti-leak for the client zone: private, service, multicast and link-local
  ranges are in deny unless the administrator explicitly allowed the subnet.

## Headers

| Header | Value |
| --- | --- |
| `Content-Security-Policy` | `default-src 'none'; frame-ancestors 'none'; base-uri 'none'` for JSON and assets |
| `Content-Security-Policy` | panel: `default-src 'self'; script-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'none'; form-action 'self'; frame-ancestors 'none'` |
| `Content-Security-Policy` | `/tma`: the same policy plus `frame-ancestors 'self' https://web.telegram.org https://*.telegram.org` |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY`; removed only from the `/tma` HTML response |
| `Referrer-Policy` | `no-referrer` |
| `Cache-Control` | `no-store` for API and `index.html`; `immutable` for `/assets/*` |

The panel does not load third-party scripts and does not make requests outside
its own origin. The theme is moved to `/theme-init.js`: an embedded `<script>`
would not pass `script-src 'self'`. Styles allow `'unsafe-inline'` only for Vue
inline `style` attributes. The proxy must not override these headers.

## Audit

Changes to interfaces, peers, firewall, accounts, settings and approval
decisions are recorded. Each event carries the actor, action, resource, time and
`request_id`.

**An event and a change are one transaction.** For every mutating operation, the
`audit_events` row is written in the same transaction as the mutation itself: if
the audit write fails, the mutation is rolled back and the request returns an
error. This is how interfaces, peers, approvals, accounts and IdP profiles,
grants, firewall, v2 import, login and logout, the installer, the second factor
and peer keys work.

External effects are not part of the transaction: writing to LDAP or Keycloak,
waiting for Telegram delivery and applying rules to the kernel happen before or
after the commit. The audit records the local result (row, state, decision); a
failure event for an external call (`firewall.apply.failed`,
`mfa.delivery_failed`) is written separately, and its error is logged because
there is nothing left to roll back.

The audit record is immutable from the API: reading does not create events, and
there is no cleanup through the API. Retention is set by
`PORTAL_AUDIT_RETENTION` (365 days by default): an hourly maintenance pass
deletes older rows. Events have no hash chain and no signature: tamper-evidence
remains a next step and is not claimed in this version.

## Hardening checklist

1. `PORTAL_AUTH_MODE`: `ldap`, `oidc` or `mixed`; `dev` and `disabled` only on
   loopback.
2. `PORTAL_AUTH_SECURE_COOKIES=true`, `PORTAL_AUTH_MFA_MODE=on`.
3. Secrets in `/etc/portalawg3/` (`secret.key`, `db.dsn`, `telegram.token`,
   IdP passwords) are `0600`, owner `portalawg3`. `portal.env` and
   `approver.env` are `0600 root:root` (systemd reads them before dropping
   privileges), `agent.env` is `0640 root:portalawg3`.
4. `/etc/portalawg3` is `0750` with group `portalawg3`.
5. The proxy passes `Host $http_host` and `X-Forwarded-Proto https`.
6. `/metrics` returns 401/404 from outside and 200 on `127.0.0.1:9090` from
   inside.
7. Certificate from a public CA, renewal verified with `certbot renew --dry-run`.
8. The portal does not listen on an external address without a firewall rule.
9. `PORTAL_IDP_WRITE=false` if the panel must not modify the directory;
   `PORTAL_IDP_CAN_*` enabled only for a specific task.
10. AD DS: only `ldaps://`, `memberOf` mode, the controller certificate in the
    system trust store.
11. Keycloak: service client `portalawg3-admin` with minimal
    `realm-management` roles; `standardFlowEnabled=false`.
12. Bot token in a `0600` file only; the Mini App domain is set in BotFather.
13. Backups of the database and `secret.key` are stored together and off the
    server.
14. Logs go to journald; `journalctl -u portalawg3` is available only to the
    administrator.
15. `PORTAL_APPROVAL_MODE=telegram` or `web` for production: a connection without
    owner approval is a deliberate choice. In `web`, no message goes to the chat,
    so the owner sees a new request only in the panel.
16. Key rotation is available to the owner; the limit of 5 per hour is left as
    is.
17. `PORTAL_ARTIFACTS_MAX_BYTES` matches the expected installers.
18. `PORTAL_STATS_RETENTION_DAYS`, `PORTAL_AUDIT_RETENTION` and
    `PORTAL_APPROVAL_RETENTION` are no greater than the periods required by the
    data retention policy.

## Reporting a vulnerability

Do not open a public issue with exploitation details. Write privately to the
repository owner and include the version (`portal -version`), the configuration
without secrets and reproduction steps.
