# API: contract overview 0.41.0

[Русский](../API.md) · English

Full descriptions of schemas, fields and response codes are in `api/openapi.yaml`
of the source repository. This document explains the rules that apply to all
endpoints and gives a map by group.

The base URL is the same origin as the panel: the contract declares
`servers: [/]`. There is no separate versioning in the path; the contract version
is reported in `GET /system/status` (`contractVersion`) and in the build headers
(`portal -version`).

## Authentication

There is one scheme: a server-side session in a cookie.

| Property | Value |
| --- | --- |
| Cookie | `portalawg3_session` (the name is changed by `PORTAL_AUTH_COOKIE_NAME`) |
| Flags | `HttpOnly`, `SameSite=Lax`, `Secure` when `PORTAL_AUTH_SECURE_COOKIES` |
| Lifetime | `PORTAL_AUTH_SESSION_TTL`, 12 hours by default |
| CSRF | `X-CSRF-Token` header for all unsafe methods |
| Token source | `GET /auth/me`, `csrfToken` field |

An unsafe method without a session returns 401 `auth.required` or
`auth.session_expired`. An unsafe method with a session but without a valid CSRF
returns 403 `auth.csrf_failed`. If the browser sent `Origin`, it must match `Host`
including the port.

A cookie that is not in the database (the dump was restored, the session was
revoked) is treated as absent: public methods, including login, do not require it
and do not check CSRF. A valid session keeps the token check.

Public operations are declared in the contract as `security: []`: the `/healthz`
and `/readyz` checks, login (`/auth/providers`, `/auth/oidc/*`,
`/auth/ldap/login`, `/auth/telegram/webapp`, `/auth/telegram/link`), second-factor
steps, the reset page `/auth/password/reset/{token}`. The signed configuration
link `/peers/{id}/config?link=...` also works without a session: the token in the
query is a standalone credential.

`/metrics` is not part of the contract: it is a Prometheus service endpoint. The
portal serves it on a separate loopback listener `PORTAL_METRICS_ADDR`
(`127.0.0.1:9090` by default); the public port returns 401 or 404.

## Login

**LDAP.** `POST /auth/ldap/login` with login and password.

- Without the second factor: 200, session cookie in the response.
- With the factor enabled: 202 with a challenge description, the
  `portalawg3_mfa` cookie for 5 minutes, and an empty list of methods that are
  still available. The session is created only after the factor.
- Errors: 401 `auth.invalid_credentials`, 423 `auth.mfa_locked` with
  `details.retry_after_seconds`, 429 `auth.rate_limited`, 404
  `auth.provider_disabled`, 503 `auth.provider_unavailable`.

**OIDC.** `POST /auth/oidc/authorize` returns a URL and sets a short-lived cookie
with `state` and the PKCE verifier. The browser goes to the provider, the provider
returns it to `GET /auth/oidc/callback`; the response is 302 to
`PORTAL_AUTH_REDIRECT_URL` with `auth=ok`, `auth=mfa` or `auth_error=<code>`.

**Mini App.** `POST /auth/telegram/webapp` with `initData` returns a session. The
signature is verified with the bot token; data older than 4 minutes is rejected.
Error codes: `auth.webapp_invalid`, `auth.telegram_not_linked`,
`auth.rate_limited`.

**Second factor.** Steps:

| Method | Purpose |
| --- | --- |
| `GET /auth/mfa` | state of the factor of the current session |
| `POST /auth/mfa/totp/setup` | secret and `otpauth://` for QR |
| `POST /auth/mfa/totp/activate` | first code, enabling TOTP and issuing recovery codes |
| `POST /auth/mfa/totp/verify` | completing login with a TOTP code |
| `POST /auth/mfa/recovery` | completing login with a recovery code |
| `POST /auth/mfa/poll` | polling the login decision via Telegram |
| `POST /auth/mfa/recovery/regenerate` | new set of codes |

Four wrong codes lock the account for an hour; the lock is removed in the panel or
with the `portal mfa unlock <login>` command on the host.

**Logout.** `POST /auth/logout` deletes the session and clears the cookie.
Requires CSRF.

## Errors

Every error is an `Error` object:

```json
{
  "code": "peer.not_found",
  "message": "the peer does not exist",
  "request_id": "0193f2d4-8a1b-7c3d-9e4f-5a6b7c8d9e0f",
  "retryable": false
}
```

`code` is stable, `message` is for the developer, `details` carries context (zone
name, peer list, `retry_after_seconds`). Every response carries `X-Request-ID`;
the same value goes into the log and the audit.

Status codes are not mixed:

| Code | Meaning |
| --- | --- |
| 401 | there is no session or it has expired |
| 403 | the role or CSRF does not allow the action |
| 404 | the object does not exist or is not visible to the caller |
| 409 | state conflict: a name is taken, an operation is repeated, a rule forbids it |
| 410 | the single-use link has expired or been used |
| 413 | the body exceeds the limit |
| 422 | input validation failed; `details` lists the fields |
| 429 | a rate limit was hit; `retryable: true` |
| 502 | the IdP provider refused the write |
| 503 | a dependency is unavailable: database, IdP, bot, delivery channel |

Code groups by prefix: `auth.*`, `interface.*`, `peer.*`, `firewall.*`, `user.*`,
`idp.*`, `password_reset.*`, `telegram.*`, `approval.*`, `artifact.*`,
`import_v2.*`, `setup.*`, `validation.failed`, `service.unavailable`,
`internal.error`. The full list is in `api/openapi.yaml` in the operation
descriptions.

Codes the client looks at:

| Code | HTTP | Meaning |
| --- | --- | --- |
| `telegram.already_linked` | 409 | the chat is already linked to another account |
| `telegram.not_linked` | 404 | there is no link |
| `telegram.managed_by_idp` | 409 | the directory owns the link (`PORTAL_TELEGRAM_LINK_SOURCE=idp`); manual paths, including admin ones, are forbidden |
| `approval.not_required` | 409 | approval is disabled (`PORTAL_APPROVAL_MODE=off`) or the peer does not require it |

## Limits

| Item | Value |
| --- | --- |
| Request body | 1 MiB, except installer upload and the v2 import database |
| Installer upload | `PORTAL_ARTIFACTS_MAX_BYTES`, 256 MiB by default plus 1 MiB for multipart |
| v2 database upload | `PORTAL_IMPORT_V2_MAX_BYTES`, 64 MiB by default plus 1 MiB for multipart |
| Chart points | no more than 2000 per window; otherwise 422 `validation.failed` |
| Login | 10 attempts per 5 minutes per address and login pair |
| Second-factor steps | 3 attempts per 5 minutes |
| Reset page | 20 attempts per 10 minutes per address |
| Key rotation | 5 per peer per hour |
| Approval request | limited per peer |
| Bulk actions in the panel | 50 objects per action (client limitation) |

Limits are counted in process memory. Counters reset after a restart. In HA, the
login and second-factor windows are stored in the `auth_attempts` table and are
shared by both nodes: the ten attempts of one address and login pair are spent on
the cluster, not on a node.

## Live events (SSE)

`GET /events` is a Server-Sent Events stream for the panel and Mini App. It is an
SPA transport, not part of the JSON contract: it is not in `api/openapi.yaml`, and
generated clients do not know it.

| Property | Value |
| --- | --- |
| Authorization | normal session cookie; without a session, 401 JSON |
| `Content-Type` | `text/event-stream; charset=utf-8` |
| Cache | `Cache-Control: no-store`, `X-Accel-Buffering: no` |
| Reconnect | `retry: 3000` at the start of the stream |
| Single stream limit | 30 minutes; then the client reconnects and the session is checked again |
| Heartbeat | `heartbeat` event every 15 seconds |

Events:

| Event | Data |
| --- | --- |
| `ready` | `{"at":"..."}`: the stream is open |
| `change` | `{"resources":["peers"],"at":"..."}`, `id` is the event number |
| `heartbeat` | `{"at":"..."}` |

`change` names only the changed resources: `peers`, `interfaces`, `firewall`,
`users`, `audit`, `status`, `stats`, `files`. There are no peer names, keys or
logins in the payload: the page re-reads its own API, which checks role and owner.
An event does not replace permissions.

The server does not use `Last-Event-ID`: there is no redelivery. After a break,
the client opens the stream again and re-reads the resources of its page. The
server disconnects a slow subscriber when its buffer overflows; that is the same
path: reconnect and a full re-read.

In HA, each node holds `LISTEN portal_changes` and republishes resource names to
its subscribers: a write on node A updates a panel open on node B. The payload is
the same names and time, without data. After reconnecting, the listener sends a
full re-read of all resources, including `cluster` and `nodes`.

## Idempotency of mutating requests

`POST`, `PUT`, `PATCH` and `DELETE` may carry the header
`Idempotency-Key: <1..255 bytes>`. The key is an explicit client contract: without
it, a repeated non-idempotent request remains a repeat.

| Situation | Response |
| --- | --- |
| Same key, same method, path, query and body | saved response, `Idempotency-Replayed: true`; the handler is not executed |
| Same key, different body or path | 422 `idempotency.key_reused` |
| Same key, the first request is still running | 409 `idempotency.in_progress` and `Retry-After: 1` |
| Key older than 24 hours | the row is deleted, the request is executed as new |
| `GET` or a request without a key | the middleware does not interfere |

The key is bound to the account: two users may choose the same string. A body
larger than 1 MiB and a response larger than 1 MiB pass without being saved: the
middleware does not keep a database upload in memory. If the key table is
unavailable, the request is executed the normal way without replay; the database
failure is already visible in `/readyz`.

## Endpoint groups

Roles in the tables: `admin`, `operator`, `user` are panel roles; "peer owner" is
the account the peer is linked to; "public" means without a session; "any" means
any role with a session. Wherever an object does not belong to the caller and the
role does not grant access, the response is 404: the existence of another user's
object is not disclosed.

### System

| Method | Path | Roles | What it does |
| --- | --- | --- | --- |
| GET | `/healthz` | public | the process is alive, the database is not checked |
| GET | `/readyz` | public | PostgreSQL and schema version at least 19; otherwise 503 |

`/readyz` responds with the body `{"status":"ready","checks":{"db":"ok"}}` or the
error `service.unavailable`. The failure reason is written to the log as the line
`readiness check failed`.

### Login and sessions

| Method | Path | Roles |
| --- | --- | --- |
| GET | `/auth/providers` | public |
| POST | `/auth/oidc/authorize` | public |
| GET | `/auth/oidc/callback` | public |
| POST | `/auth/ldap/login` | public |
| GET, POST | `/auth/password/reset/{token}` | public |
| POST | `/auth/telegram/webapp` | public |
| POST | `/auth/telegram/link` | public (session or challenge cookie) |
| DELETE | `/auth/telegram/link` | any |
| POST | `/auth/logout` | any |
| GET | `/auth/me` | any |
| GET | `/auth/mfa` | any |
| POST | `/auth/mfa/poll`, `/auth/mfa/totp/verify`, `/auth/mfa/totp/setup`, `/auth/mfa/totp/activate`, `/auth/mfa/recovery` | public with challenge cookie |
| POST | `/auth/mfa/recovery/regenerate` | any |

`GET /auth/me` returns the user, role, session lifetime, chat link state,
`csrfToken` and the `setupRequired` flag for an empty portal. The
`telegram.managedBy` field (`manual` or `idp`) says who owns the link: under
`idp`, the client hides the link and unlink buttons, and manual requests receive
409 `telegram.managed_by_idp`. The admin list returns `telegramLinkSource`
(`none`/`manual`/`idp`).

### Interfaces

| Method | Path | Roles |
| --- | --- | --- |
| GET | `/interfaces` | any, the list is filtered |
| GET | `/interfaces/{id}` | admin, operator (own or `can_view` grant) |
| POST | `/interfaces` | admin, operator |
| PATCH | `/interfaces/{id}` | admin, operator (own) |
| DELETE | `/interfaces/{id}` | admin, operator (own) |
| POST | `/interfaces/{id}/apply` | admin, operator (own) |
| GET | `/interfaces/{id}/ownership` | admin |
| GET | `/interfaces/{id}/status` | admin, operator (own or `can_view` grant) |
| GET | `/interfaces/{id}/config` | admin, operator (own) |
| POST | `/interfaces/import/preview` | admin, operator |
| POST | `/interfaces/import` | admin, operator |

Every interface in the response carries an `access` object (schema
`InterfaceAccess`): `owned`, `canView`, `canTogglePeers`, `canCreatePeers`. For
`admin`, all levels are enabled, and `owned` means the actual owner; for
`operator`, the levels come from a grant on someone else's interface. `view`
reads the interface, its peers and statistics; `toggle` toggles any peers;
`create` adds new peers belonging to the operator. No level grants the right to
modify the interface, delete peers, rotate keys or access the server
configuration: those operations still require the owner or `admin`.

```json
{
  "owned": false,
  "canView": true,
  "canTogglePeers": true,
  "canCreatePeers": false
}
```

Deletion stops the interface and deletes peers; a failure to stop returns 409
`interface.stop_failed` and keeps the record. The server configuration contains
the interface private key. The interface `dns` field appears as the `DNS` line in
every client configuration; an empty array means no line.

`endpointHost` is the host clients use to connect to the interface: a domain,
IPv4 or IPv6 without a scheme, path or port. An empty value means
`PORTAL_ENDPOINT_HOST`; changing only this field does not restart the interface.
The `dns` field accepts up to 8 IPv4/IPv6 addresses; changing only `dns` also does
not restart the interface.

`vipAddress` is a shortcut for the data VIP group address: one IPv4 address
without mask or port. An empty value means the node's shared `PORTAL_HA_VIP_DATA`.
If the address already belongs to a group, the interface joins it (rights are
checked on all members); a new address creates a group of one interface with an
empty uplink, which is populated from the agent observation. The group address
cannot match the node default (409 `data_vip.address_reserved`), overlap the
members' tunnel subnets (409 `data_vip.tunnel_overlap`) or belong to another group
(409 `data_vip.address_conflict`). `vipGroupId` is the explicit form of the same
choice: both fields are allowed only when they name the same group. IPv6 data VIP
is not yet supported by the agent. In HA mode, the address is duplicated in
`interface_leases.vip_address` and appears in `ClusterLease.vipAddress`; changing
only the VIP does not restart the daemon. The group format and rules are below.

`cluster` is the HA placement and runtime published by the lease owner:
`ownerNodeId`, `backupNodeId`, `leaseState`, `epoch`, `vipAddress`,
`observedState`, `running`, `pid`, `listenPort`, `peerCount`, `observedAt`,
`stale`, `staleReason`, `lastError`. The values are the same on all nodes: standby
reads the owner's observation, not its own stored status. `stale=true` when there
is no fresh observation of the current `epoch`; runtime fields are then zero, and
the reason is in `staleReason`. In single-node mode the field is absent.

Interface import accepts `config` (server `.conf`), `clientConfigs` and an
optional `metadata`. Client files are matched by the public key derived from the
private key: from them `AllowedIPs` (split-tunnel is preserved),
`PersistentKeepalive` and DNS are transferred for comparison. The manifest fills
in what is not in `.conf`: the interface `dns` and peer fields `name`,
`ownerUserId`, `expiresAt`, `disabled`, `workSchedule`, `notes`. Peers are
matched only by `publicKey`; an unknown or duplicate key gives 422. The manifest
does not change keys, PSK, addresses or allowed IPs. `notes` is not stored (peers
have no such field) and produces `import.metadata_unsupported`.

The preview response carries `metadataPlan` with an action
`create`/`skip`/`error` for each peer; `update` is reserved. Warnings block the
run without `acceptWarnings: true`. Import codes:

| Code | Meaning |
| --- | --- |
| `import.key_ignored` | the `.conf` key is not transferred (for example, `Table`, `PostUp`) |
| `import.key_unsupported` | unknown `.conf` key |
| `import.allowed_ips_defaulted` | the client file has no `AllowedIPs`; full-tunnel remains |
| `import.invalid_value` | the value of a `.conf` key was not parsed (port, MTU, keepalive, key); the field is discarded |
| `import.endpoint_ignored` | `Endpoint` is derived from the interface and is not saved |
| `import.keepalive_mismatch` | server and client keepalive differ; the client one is used |
| `import.allowed_ips_mismatch` | when the key is linked to an existing peer, the file's allowed IPs differ from the stored ones; the stored ones remain |
| `import.dns_not_set` | DNS is present in the file, but there is no `dns` in the manifest |
| `import.dns_mismatch` | the file DNS differs from `metadata.dns`; the interface list is used |
| `import.dns_invalid` | the file DNS contains values that are not IP addresses |
| `import.metadata_key_unknown` | a manifest `publicKey` is not found among the files |
| `import.metadata_key_duplicate` | a key is duplicated in the manifest |
| `import.metadata_owner_forbidden` | an operator tries to assign someone else's account |
| `import.owner_unknown` | the owner account is not found or is disabled; the field is not applied |
| `import.metadata_invalid` | a manifest value failed validation |
| `import.metadata_unsupported` | a manifest field is not stored (`notes`) |

### Data VIP groups

| Method | Path | Roles | What it does |
| --- | --- | --- | --- |
| GET | `/data-vips` | admin; operator: groups whose every member it owns | list of groups with membership and state |
| POST | `/data-vips` | admin | create a group: `{address, uplink, note?, interfaceIds[]}` |
| POST | `/data-vips/preflight` | admin | read-only check of a plan or existing group |
| GET | `/data-vips/{id}` | as the list | one group |
| PATCH | `/data-vips/{id}` | admin | only `note`; `address`/`uplink` give 409 `data_vip.address_immutable` |
| DELETE | `/data-vips/{id}` | admin | dissolve: members return to default |
| PUT | `/data-vips/{id}/members` | admin or owner of all members before and after | replace membership, at least one member |
| POST | `/data-vips/{id}/collapse` | admin | leave the address on one interface (rollback preparation) |
| POST | `/data-vips/{id}/failover` | admin | group failover; for a member of a group with more than one member, `/interfaces/{id}/failover` redirects here |
| POST | `/data-vips/{id}/retry` | admin | reset degraded and allow a new attempt |

Group state: `healthy` (all members active on one node), `activating` (the lease
is taken, the address is coming up), `degraded` (a member did not activate, the
address is removed), `split` (members are on different nodes), `incomplete` (a
member is disabled or desired down), `standby` (there is no owner), `single` (HA
is disabled). Errors: `data_vip.not_found`, `data_vip.address_conflict`,
`data_vip.address_reserved`, `data_vip.tunnel_overlap`,
`data_vip.uplink_required`, `data_vip.uplink_mismatch`,
`data_vip.address_immutable`, `data_vip.members_required`,
`data_vip.members_split_owner`, `data_vip.member_foreign_group`,
`data_vip.group_incomplete`, `data_vip.topology_mismatch`. The address and uplink
do not change after creation: changing them means a new group and moving the
members.

### Placement groups

| Method | Path | Roles | What it does |
| --- | --- | --- | --- |
| GET | `/placement-groups` | admin; operator: groups whose every member it owns | list of groups with membership and state |
| POST | `/placement-groups` | admin; operator: if it owns all members | create a group: `{name, note?, interfaceIds[]}`, at least two members |
| POST | `/placement-groups/preflight` | admin; operator: if it owns all members | read-only check of a plan or existing group |
| GET | `/placement-groups/{id}` | as the list | one group |
| PATCH | `/placement-groups/{id}` | admin; operator: if it owns all members | name and note |
| DELETE | `/placement-groups/{id}` | admin; operator: if it owns all members | dissolve: the lease and member addresses do not change |
| PUT | `/placement-groups/{id}/members` | admin or owner of all members before and after | replace membership, at least two members |
| POST | `/placement-groups/{id}/failover` | admin or owner of all members | group failover; for a member of a group with more than one member, `/interfaces/{id}/failover` redirects here |

Group state: `healthy` (all members active on one node), `activating` (the set is
taken, addresses are coming up), `degraded` (a member did not activate),
`incomplete` (members are on different nodes, a member without an owner next to
an occupied one, or a member is disabled/desired down: the addresses of the whole
group do not come up), `standby` (there is no owner), `single` (HA is disabled).
Errors: `placement_group.not_found`, `placement_group.name_conflict`,
`placement_group.member_foreign_group`, `placement_group.member_not_owned`,
`placement_group.operation_busy`, `placement_group.incomplete`. The group does
not create a shared address: members keep their data VIPs; the only constraint is
the shared lease.

### Peers

| Method | Path | Roles |
| --- | --- | --- |
| GET | `/interfaces/{id}/peers` | admin, operator (own or `can_view` grant) |
| POST | `/interfaces/{id}/peers` | admin, operator (own or `can_create_peers` grant) |
| GET | `/peers` | any, flat list of visible peers |
| GET | `/peers/{id}` | admin, operator (own interfaces or grant), peer owner |
| PATCH | `/peers/{id}` | admin, operator (own interfaces); peer owner: only `enabled`; `can_toggle_peers` grant: only `enabled` |
| DELETE | `/peers/{id}` | admin, operator (own) |
| GET | `/peers/{id}/config` | admin, peer owner; signed link without a session |
| POST | `/peers/{id}/config-links` | admin, peer owner |
| GET | `/peers/{id}/config/amnezia` | admin, peer owner |
| POST | `/peers/import/preview` | admin, operator |
| POST | `/peers/import` | admin, operator |
| POST | `/peers/{id}/rotate-keys` | admin, peer owner |

`GET /peers` is the list used by the `user` role and the Mini App: for `user`, the
interface list is empty. `POST /peers/{id}/config-links` issues a link for 5
minutes. Rotation with `confirmVia=telegram` returns 202 and waits for the peer
owner's decision.

`ownerUserId` in `POST` sets the owner of the new peer: admin can choose any
active account, operator only itself (otherwise 403), and the `user` role does not
create peers. In `PATCH`, only admin can set the field; reassignment cancels
pending approvals of the previous owner and resets granted access, so the next
connection will ask the new owner, while keys and the configuration do not change.
A peer without an owner (v2 import) gets an owner through the same `PATCH`.
Responses carry `ownerUserId` (null means no owner) and `interfaceName`: for the
`user` role the interface list is empty, and this is the only way to see the
interface name.

`expiresAt` in `POST` and `PATCH` accepts RFC 3339; in `PATCH`, an omitted field
keeps the expiry, and an empty string removes it. The response always carries the
computed `expired`: the expiry is set and has already passed. An expired peer
remains in the database and list, but its key does not get into the running
interface. The portal scheduler re-applies affected interfaces every 30 seconds
and writes `peer.expired` once per transition; extending the expiry removes the
mark and brings the peer back.

`workSchedule` in `POST` and `PATCH` is an array of windows
`{days, start, end}`: days 1–7 from Monday, time `HH:MM` in the `PORTAL_TIMEZONE`
zone. In `PATCH`, an omitted field keeps the schedule, and an empty array makes
the peer available around the clock. A window whose end is not later than its
start crosses midnight and belongs to the start day. Overlapping windows
(including a night window Mon 20:00–08:00 and a morning window Tue 00:00–02:00),
days outside 1–7 and an invalid time give 422 `validation.failed` with the field
`workSchedule[i]…`. The response always carries the computed `inSchedule`; a peer
outside the window remains in the database, the list and `.conf` downloads, but
its key does not get into the interface. Entering and leaving a window is not
written to the audit: the transition is visible in the portal log and interface
status, while `peer.updated` with the `work_schedule` field records only a change
to the schedule itself.

### Connection approval

| Method | Path | Roles |
| --- | --- | --- |
| GET | `/telegram/status` | any |
| POST | `/peers/{id}/approval/request` | admin, peer owner |
| POST | `/peers/{id}/approval` | admin, peer owner |

`GET /telegram/status` returns `available` and a reason of `not_configured`,
`heartbeat_stale` or `web`. `reason=web` is the state of the mode
(`PORTAL_APPROVAL_MODE=web`), not a failure: there is no chat delivery in it, and
the decision is made in the panel. A stale heartbeat is a screen state, not a
failure: `POST /peers/{id}/approval/request` creates and saves the request, and
the approver will send it when it comes up. The 503 `telegram.unavailable` failure
remains only for a peer owner without a linked chat. A decision through the API is
applied even without an active request: the panel and Mini App are fallback
channels when the bot is unavailable. The decision source (`ui`, `webapp`,
`telegram`) is recorded in the audit.

The lease after approval is sliding: `PORTAL_APPROVAL_GRANT_TTL` (30 minutes) is
counted from the last handshake, not from the decision. The peer in the response
carries `online` and `lastHandshakeAt`: the indicator is calculated from
`PORTAL_STATS_SESSION_TIMEOUT` and does not match the lease. The `approval.request`
field is filled with the active request while it awaits a response, and is `null`
after expiry or decision.

### Firewall

All operations are `admin`.

| Method | Path |
| --- | --- |
| GET | `/firewall/status` |
| POST | `/firewall/reload` |
| GET, POST | `/firewall/zones` |
| GET, PATCH, DELETE | `/firewall/zones/{id}` |
| GET, POST | `/firewall/rules` |
| PATCH, DELETE | `/firewall/rules/{id}` |
| GET, POST | `/firewall/nat` |
| DELETE | `/firewall/nat/{id}` |

In `config` mode, writes return 409 `firewall.mode_read_only`, and objects from
the file return 409 `firewall.rule_read_only`. A failed re-apply leaves the
previous set active.

### Accounts

All operations are `admin`.

| Method | Path | Write permission |
| --- | --- | --- |
| GET | `/admin/idp/capabilities` | — |
| GET | `/admin/users` | — |
| POST | `/admin/users` | `PORTAL_IDP_CAN_CREATE` |
| PATCH | `/admin/users/{id}` | disabling and the factor need no permission; the role needs `PORTAL_IDP_CAN_MANAGE_GROUPS` |
| DELETE | `/admin/users/{id}` | `PORTAL_IDP_CAN_DELETE` |
| PUT | `/admin/users/{id}/role` | `PORTAL_IDP_CAN_MANAGE_GROUPS` |
| POST | `/admin/users/{id}/password/reset` | `PORTAL_IDP_CAN_RESET_PASSWORD` |
| POST, DELETE | `/admin/users/{id}/telegram` | — |
| POST | `/admin/users/{id}/mfa/disable` | — |
| POST | `/admin/users/{id}/mfa/unlock` | — |
| POST | `/admin/users/{id}/mfa/recovery/regenerate` | — |
| GET | `/admin/interfaces/{id}/grants` | — |
| PUT, DELETE | `/admin/interfaces/{id}/grants/{userId}` | — |

Interface grants (`PUT`) accept `canView`, `canTogglePeers`, `canCreatePeers`;
`canView` is implied and stored enabled if any other level is enabled. The
recipient must be an active account with the `operator` role: another role or a
disabled account returns 422 with the `userId` field. Grants are local to the
portal and are not transferred to the IdP. A change is written to the audit with
the event `user.interface_grant_changed`, including the interface and flags.

Grant objects:

```json
{
  "userId": "8f14e45f-ea6c-4c1f-9f0a-3f5f7c4a1b2d",
  "login": "ivanov",
  "displayName": "Иван Иванов",
  "role": "operator",
  "disabled": false,
  "canView": true,
  "canTogglePeers": true,
  "canCreatePeers": false
}
```

`InterfaceGrantList` is `{"items": [...]}`: all node operators plus accounts that
still have a grant (for example, after a role change). An operator without a
grant comes with all three levels `false`. `InterfaceGrantUpdate` has the same
three fields `canView`, `canTogglePeers`, `canCreatePeers`, all required. `DELETE`
is idempotent: it returns 204 for a missing grant. Errors: 404
`interface.not_found` or `user.not_found`, 422 `validation.failed` with
`details.violations[].field = "userId"`.

Grant matrix (the interface owner and `admin` keep full control):

| Action | `view` | `toggle` | `create` |
| --- | --- | --- | --- |
| Read the interface, its peers and statistics | yes | yes | yes |
| `PATCH /peers/{id}` of another user's peer | 403 | only `enabled` | 403 |
| Create a peer on the interface | 403 | 403 | yes, the owner is the operator |
| Delete or rotate another user's peer | 404 | 404 | 404 |
| Modify, delete or apply the interface, server configuration, import | 404 | 404 | 404 |
| Connection approval, configuration and config-link of another user's peer | 404 | 404 | 404 |
| `GET /stats/summary` | 403 | 403 | 403 |

`GET /admin/idp/capabilities` returns the flags `canCreate`, `canResetPassword`,
`canManageGroups`, `canDelete`, `resetLink` and `accountUrl`. The panel shows only
permitted actions. An operation without permission returns 403
`idp.write_disabled`, except deletion: there it is 409.

### Statistics

| Method | Path | Roles |
| --- | --- | --- |
| GET | `/stats/summary` | admin |
| GET | `/stats/series` | admin, operator, user |
| GET | `/stats/peers` | admin, operator, user |
| GET | `/stats/interfaces` | admin, operator; `user` receives an empty list |
| GET | `/interfaces/{id}/traffic` | admin, operator (own or `can_view` grant) |
| GET | `/interfaces/{id}/traffic/series` | admin, operator (own or `can_view` grant) |
| GET | `/peers/{id}/traffic` | admin, operator (own or grant), peer owner |
| GET | `/peers/{id}/traffic/series` | admin, operator (own or grant), peer owner |
| GET | `/peers/{id}/sessions` | admin, operator (own or grant), peer owner |

Period parameters: `period` = `24h`, `7d`, `30d`. Table sorting: `sort` = `name`,
`received`, `sent`; `order` = `asc`, `desc`. The order is set in SQL. Someone
else's `interfaceId` gives an empty result, not 404.

### Audit and status

| Method | Path | Roles |
| --- | --- | --- |
| GET | `/audit` | admin |
| GET | `/system/status` | admin |
| GET | `/cluster` | admin |
| GET | `/cluster/nodes/{id}` | admin |

`GET /cluster` returns the mode (`single` or `ha`), the node registry, the role
projection, configured VIPs, the build version and the ownership summary
(`ownership`): counters by lease state and a list of interfaces with owner,
backup, epoch and expiry. In single-node mode (`PORTAL_HA_ENABLED=false`),
`mode=single`, the `nodes`, `roles` and `ownership.leases` arrays are empty, and HA
variables are not required. `GET /cluster/nodes/{id}` adds `capabilities`,
`interfaces` (runtime and `stale` for each interface from the owner's observation)
and `health`; an unknown node in single-node mode returns 404
`cluster.node_not_found`. Both responses carry `X-Portal-Node`, the identifier of
the responding node.

`GET /interfaces/{id}/ownership` (admin) returns the interface lease:
`ownerNodeId`, `backupNodeId`, `epoch`, `state`, `leaseUntil`, `desiredState`,
`observedState` and a `nodes` array with the state per node. In single-node mode,
`mode=single`, the owner and expiry are `null`, `state=single`. An interface
without a lease row in HA is called `unbound`: no node starts its daemons.

`GET /audit` accepts `actor`, `action`, `resource`, `from`, `to`, `limit`,
`offset`; `from` is inclusive, `to` is exclusive, both RFC 3339. `total` counts
all matches, not the page. Reading the audit does not create events.

`GET /system/status` collects `healthz`, `readyz`, the number of interfaces and
peers, the firewall state, the bot heartbeat, the schema and contract versions,
and all-time traffic.

### First-run wizard

| Method | Path | Roles |
| --- | --- | --- |
| GET | `/setup` | admin |
| POST | `/setup/step` | admin |

Steps: `admin`, `provider`, `interface`, `data`, `verify`. A step that the portal
already sees as completed returns `done` with the `detected` mark. After the wizard
is completed, steps return 409 `setup.completed`. Repeating a step is idempotent.

### File catalog

| Method | Path | Roles |
| --- | --- | --- |
| GET | `/system/artifacts` | admin, operator |
| POST | `/system/artifacts` | admin |
| GET | `/system/artifacts/{id}/download` | admin, operator |

Uploading uses `multipart/form-data`. The expected sha256 can be passed in the
`sha256` field: on mismatch the response is 422 `artifact.checksum_mismatch`. The
file name must be a base name only; a path and `..` are rejected. A repeated
release gives 409 `artifact.exists`.

### v2 import

| Method | Path | Roles |
| --- | --- | --- |
| POST | `/import/v2/preview` | admin |
| POST | `/import/v2/run` | admin |

The body is `multipart/form-data` with a `file` part (a `.db`/`.sqlite` database);
the run also has an `acceptWarnings` field. The portal streams the file to a
temporary directory with `0600` permissions, checks the SQLite magic and deletes
the copy after the response in every outcome. The file name and `Content-Type`
are not used. The limit is `PORTAL_IMPORT_V2_MAX_BYTES` (64 MiB by default):
larger gives 413 `import_v2.too_large`, not SQLite gives 422
`import_v2.source_invalid`.

A request without a body is the headless path: the portal reads the file from
`PORTAL_IMPORT_V2_PATH`. Without a body and without a path: 503
`import_v2.source_unavailable`. Accounts are not imported: interfaces and peers
get `owner_user_id = NULL` and are visible only to administrators. Preview writes
nothing; the run happens in one transaction and is idempotent.

## Response headers

| Header | Where | Meaning |
| --- | --- | --- |
| `X-Request-ID` | all responses | request identifier for logs and audit |
| `X-Portal-Node` | all responses in HA | id of the node that answered the request |
| `Idempotency-Replayed` | replay with `Idempotency-Key` | the response was taken from the saved one, the handler was not executed |
| `Vary: Accept` | shared SPA and API paths | one URL serves HTML or JSON |
| `Cache-Control: no-store` | `index.html` and API | responses are not cached |
| `Cache-Control: public, max-age=31536000, immutable` | `/assets/*` | a file with a hash in its name |
| `Content-Security-Policy` | all responses | everything except own resources is forbidden; HTML additionally allows Telegram frames |
| `X-Frame-Options: DENY` | JSON and assets | except HTML |
| `Strict-Transport-Security` | all responses | one year, including subdomains |
