# IdP: LDAP, AD DS and Keycloak

[Русский](../IDP.md) · English

The portal does not store passwords. Sign-in goes through a provider, and the role comes from its groups.

## Role model

| Role | Group |
| --- | --- |
| `admin` | `awg3porta_admin` |
| `operator` | `awg3porta_operators` |
| `user` | `awg3porta_users` |

The names are fixed and configured in `PORTAL_LDAP_ADMIN_GROUPS`,
`PORTAL_LDAP_OPERATOR_GROUPS`, `PORTAL_LDAP_USER_GROUPS` (for Keycloak:
`PORTAL_OIDC_ADMIN_GROUPS`, `PORTAL_OIDC_OPERATOR_GROUPS`). Matching is exact,
case matters.

Rules:

- An account has exactly one role group. Permissions come only from it.
- If there are several groups, the portal takes the highest one (`admin` > `operator` > `user`) and
  logs the warning `the identity belongs to several role groups`. With
  `PORTAL_IDP_CAN_MANAGE_GROUPS=true`, extra groups are removed and
  `user.role_normalized` goes to the audit.
- If there is no role group, the `user` role applies.
- `PORTAL_LDAP_*_GROUPS` take short CN names from `memberOf`, not full
  DNs.
- Other groups of the account are left untouched.

The first administrator appears at the first sign-in: a person whose group is listed in the administrator list gets the `admin` role. Without such a group there will be no administrator, and there will be nobody to assign roles.

`PORTAL_LDAP_ADMIN_SUBJECTS` and `PORTAL_LDAP_OPERATOR_SUBJECTS` are unsuitable
for LDAP: the list is split by commas, and a DN contains commas. In LDAP the
role is granted only by groups.

## Recommended stack: AD DS + Keycloak + kc2t

The recommended stack is AD DS + Keycloak + [kc2t](https://github.com/DanilenkA/kc2t).
kc2t is a standalone product: Telegram second factor, password reset, recovery
codes and its own dashboard. portalAWG3 is a separate product: a WireGuard/AmneziaWG
panel with its own Telegram bot, connection approvals
and its own Mini App dashboard. Each product has its own bot and its own dashboard;
mixing kc2t and portalAWG3 in one bot or one dashboard is not allowed.

| Component | Responsibility | What it gives the portal |
| --- | --- | --- |
| AD DS | accounts, passwords, role groups, the `kc2tTelegramId` attribute | groups `awg3porta_*` and `kc2tTelegramId` via LDAP |
| Keycloak | OIDC provider: LDAP federation, browser flow with kc2t, claims | `preferred_username`, `groups`, `kc2tTelegramId`, `acr`, `amr` |
| kc2t | Telegram second factor, recovery codes, forgot/reset, dashboard | `acr=kc2t` in the ID token (computed by Keycloak from `acr.loa.map`) |
| portalAWG3 | OIDC client, interfaces and peers, approvals, bot, Mini App, dashboard | — |

Roles within the stack:

- AD DS is the only owner of accounts: a person is created and disabled only
  there. Keycloak does not store passwords; groups come through federation.
- Keycloak is the only OIDC provider for the portal. Its native reset is disabled
  or leads to kc2t: no emails are sent in this stack, SMTP is not needed.
- kc2t confirms the second factor in Telegram; `acr=kc2t` in the ID token
  is computed by Keycloak from the session LoA and the client's `acr.loa.map`. The portal with
  `PORTAL_AUTH_MFA_MODE=auto` trusts this value and does not ask for its own
  TOTP; other sign-ins get the local factor.
- The Telegram chat ID lives in AD DS. With `PORTAL_TELEGRAM_LINK_SOURCE=idp` the portal
  only reads the `kc2tTelegramId` claim and writes `telegram_links` on every
  sign-in, while the panel and the bot do not change the link.

The bot, approvals, Mini App and dashboard remain in portalAWG3 and do not depend on
who confirmed the sign-in. Whether a bot is needed is decided by `PORTAL_APPROVAL_MODE`, not by the
sign-in method. kc2t has its own Telegram bot and its own dashboard for the second
factor, reset and recovery: these are separate bot and dashboard, and they cannot be combined with the
bots and dashboard of portalAWG3.

`kc2tTelegramId` is the default for `PORTAL_OIDC_TELEGRAM_CLAIM` and
`PORTAL_LDAP_TELEGRAM_ATTRIBUTE`. An attribute with a different name works if it
is named the same in both parameters.

Step-by-step rollout of the stack, proxy/HA and acceptance are in
[KC2T-INTEGRATION.md](KC2T-INTEGRATION.md).

## Mode and providers

`PORTAL_AUTH_MODE` decides who can sign in. Provider settings only
describe what the portal can read, so both clients can be filled in
at the same time.

| `PORTAL_AUTH_MODE` | OIDC sign-in | LDAP sign-in |
| --- | --- | --- |
| `oidc` | yes | no |
| `ldap` | no | yes |
| `mixed` | yes | yes |
| `dev` | no | no |
| `disabled` | no | no; the authentication service is not created |

`GET /auth/providers` returns exactly what the mode allows. A disabled sign-in
responds with 404 `auth.provider_disabled` and does not create a session: hiding the provider in the
interface is not enough, the endpoint is public.

LDAP in `oidc` mode is not removed or disabled as a client. Groups, profiles and the Telegram
attribute are still read from the directory, and group writes go
through LDAP when allowed by `PORTAL_IDP_WRITE`. Only password sign-in is
disabled: otherwise the form would bypass the provider and its second factor.

## LDAP

```ini
PORTAL_AUTH_MODE=ldap
PORTAL_LDAP_URL=ldaps://dc1.example.com:636
PORTAL_LDAP_BIND_DN=cn=svc-portal,ou=services,dc=example,dc=com
PORTAL_LDAP_BIND_PASSWORD_FILE=/etc/portalawg3/ldap-pass
PORTAL_LDAP_BASE_DN=ou=people,dc=example,dc=com
PORTAL_LDAP_USER_FILTER=(uid=%s)
PORTAL_LDAP_GROUP_ATTRIBUTE=memberOf
PORTAL_LDAP_ADMIN_GROUPS=awg3porta_admin
PORTAL_LDAP_OPERATOR_GROUPS=awg3porta_operators
PORTAL_LDAP_USER_GROUPS=awg3porta_users
```

How sign-in works: the service account performs a bind and a search by the filter, then the portal
binds again with the user's password. The service account password is read from a `0600` file.

`PORTAL_LDAP_USER_FILTER` contains exactly one `%s`. For Active Directory the typical
filter is `(sAMAccountName=%s)`, login is `sAMAccountName`, name is `cn`, email is
`mail`.

`ldaps://` or `PORTAL_LDAP_START_TLS=true`. Plaintext LDAP is allowed only with
`PORTAL_LDAP_ALLOW_PLAINTEXT=true`; in this mode the user's password and the
generated temporary password travel over the network in plaintext.

### Groups in the directory

Create three groups. Example for OpenLDAP:

```ldif
dn: cn=awg3porta_admin,ou=groups,dc=example,dc=com
objectClass: groupOfNames
cn: awg3porta_admin
member: cn=admin.user,ou=people,dc=example,dc=com

dn: cn=awg3porta_operators,ou=groups,dc=example,dc=com
objectClass: groupOfNames
cn: awg3porta_operators
member: cn=ops.user,ou=people,dc=example,dc=com

dn: cn=awg3porta_users,ou=groups,dc=example,dc=com
objectClass: groupOfNames
cn: awg3porta_users
member: cn=user.one,ou=people,dc=example,dc=com
```

```bash
ldapadd -x -H ldaps://dc1.example.com -D cn=admin,dc=example,dc=com -W -f groups.ldif
```

### Role as an attribute value

In `attribute` mode the portal replaces role values of the
`PORTAL_LDAP_GROUP_ATTRIBUTE` attribute on the user entry. The example below
uses `businessCategory`:

```ldif
dn: cn=user.one,ou=people,dc=example,dc=com
changetype: modify
replace: businessCategory
businessCategory: awg3porta_users
```

```bash
ldapmodify -x -H ldaps://dc1.example.com -D cn=admin,dc=example,dc=com -W -f role.ldif
```

This mode works with OpenLDAP. The `memberOf` value as an entry attribute is
read-only: writing a role in AD DS requires a different mode.

### Role by group membership

In `memberOf` mode the portal adds and removes `member` on the group object:

```ini
PORTAL_LDAP_GROUP_MODE=memberOf
PORTAL_LDAP_GROUP_BASE_DN=ou=groups,dc=example,dc=com
```

Requirements: an `ldaps://` URL, a service account with permission to write `member` on role
groups. This mode is the only one that AD DS accepts.

## AD DS

Password reset was verified on Windows Server AD DS (2026-12-02): replacing
`unicodePwd` over LDAPS passes without `Constraint Violation`, `pwdLastSet=0`
is written, `temporary=false` gives a normal sign-in. Account creation and
role writes on a live domain were not run; they are covered by a test on an AD-compatible
server. Below is the configuration scheme and known limitations.

```ini
PORTAL_AUTH_MODE=ldap
PORTAL_LDAP_URL=ldaps://dc1.corp.example.com:636
PORTAL_LDAP_BIND_DN=cn=svc-portal,ou=services,dc=corp,dc=example,dc=com
PORTAL_LDAP_BIND_PASSWORD_FILE=/etc/portalawg3/ldap-pass
PORTAL_LDAP_BASE_DN=ou=people,dc=corp,dc=example,dc=com
PORTAL_LDAP_USER_BASE_DN=ou=people,dc=corp,dc=example,dc=com
PORTAL_LDAP_USER_FILTER=(sAMAccountName=%s)
PORTAL_LDAP_LOGIN_ATTRIBUTE=sAMAccountName
PORTAL_LDAP_NAME_ATTRIBUTE=cn
PORTAL_LDAP_EMAIL_ATTRIBUTE=mail
PORTAL_LDAP_GROUP_ATTRIBUTE=memberOf
PORTAL_LDAP_GROUP_MODE=memberOf
PORTAL_LDAP_GROUP_BASE_DN=ou=groups,dc=corp,dc=example,dc=com
PORTAL_LDAP_ADMIN_GROUPS=awg3porta_admin
PORTAL_LDAP_OPERATOR_GROUPS=awg3porta_operators
PORTAL_LDAP_USER_GROUPS=awg3porta_users
```

Service account permissions: create and modify `user` objects in the people OU, write
`unicodePwd` and `pwdLastSet`, write `member` on role groups. Delegation:
`Create User objects`, `Write userPassword`, `Write pwdLastSet`, `Write member`.
For `PORTAL_TELEGRAM_LINK_SOURCE=idp` the `svc-portalawg3` account must also be able to
read the `kc2tTelegramId` attribute on user objects: the portal requests
it in the same search as `sAMAccountName`, `cn`, `mail` and `memberOf`.

AD DS pitfalls:

- `memberOf` on a user is not writable: a role is written only in
  `memberOf` mode through the group object.
- `memberOf` returns the group DN, while the portal compares short CNs. Specify the group list
  by CN names.
- Group names in AD are case-sensitive: `awg3porta_admin` and `AWG3PORTA_ADMIN` are
  different names.
- A separate CA file cannot be configured: the domain controller certificate must be in the
  system trust store.
- The password is written only over LDAPS. Over `ldap://` `unicodePwd` is rejected.
- Password reset uses the `replace unicodePwd` operation: the new value is quoted,
  UTF-16 little endian. AD DS rejects `delete unicodePwd` with code 19
  `Constraint Violation`, so the "delete + add" pair is not used.
  Resetting someone else's password is a separate permission, "Reset user passwords and force
  password change at next logon"; `Write userPassword` alone is not enough for it.
- Forced change at first sign-in is `pwdLastSet=0`, also only over LDAPS.
  This is a separate modify, performed after the password is written successfully.
- `pwdLastSet=0` applies only to accounts whose password can expire.
  AD keeps the `DONT_EXPIRE_PASSWORD` flag (0x10000 in `userAccountControl`, "Password never
  expires") but does not require a change at sign-in. The portal
  reads the flag and in this case responds `mustChangePassword: false` so as not to
  promise what the domain will not do.
- A write error comes back as 502 `idp.write_failed`; the local state
  remains unchanged.

## Keycloak

Two independent configurations: the panel client for OIDC sign-in and the Admin API
service client for writes. The panel client is not reused.

### OIDC sign-in

```ini
PORTAL_AUTH_MODE=oidc
PORTAL_OIDC_ISSUER=https://auth.example.com/realms/portalawg3
PORTAL_OIDC_CLIENT_ID=portalawg3
PORTAL_OIDC_CLIENT_SECRET_FILE=/etc/portalawg3/oidc-secret
PORTAL_OIDC_REDIRECT_URL=https://vpn.example.com/auth/oidc/callback
PORTAL_OIDC_GROUPS_CLAIM=groups
PORTAL_OIDC_ADMIN_GROUPS=awg3porta_admin
PORTAL_OIDC_OPERATOR_GROUPS=awg3porta_operators
```

In the realm, create the client `portalawg3`:

| Parameter | Value |
| --- | --- |
| type | `confidential` |
| `standardFlowEnabled` | `true` |
| PKCE | `S256`, required |
| Valid redirect URI | `https://<portal>/auth/oidc/callback`, exact match |
| `acr.loa.map` | see below |

Client mappers:

| Mapper | Type | Setting |
| --- | --- | --- |
| `groups` | `oidc-group-membership-mapper` | `full.path=false`: the portal compares short CNs |
| `kc2tTelegramId` | `oidc-usermodel-attribute-mapper` | the `kc2tTelegramId` user attribute, into the ID token |

The `awg3porta_*` groups come from AD DS via the federation mapper (LDAP group mapper)
read-only: with `PORTAL_IDP_WRITE=false` the portal does not write to the directory. The directory
administrator group (in the example `infra_admin`) grants no roles in the portal and
is not read by the portal.

`acr.loa.map` is a client attribute that turns the authentication level into the
`acr` value:

| `acr.loa.map` | What the portal sees |
| --- | --- |
| `{"kc2t":1}` | a fresh sign-in through kc2t gives `acr=kc2t`; SSO via the Keycloak cookie gives `acr=0`, and the local factor is required |
| `{"kc2t":0}` | `acr=0` matches kc2t, so SSO is also considered a confirmed sign-in |

The first option is stricter: the second factor is asked on every new sign-in. The second
is more convenient for repeat visits during a Keycloak session, but `acr=0` stops
distinguishing a fresh confirmation from SSO. The choice is fixed in
`PORTAL_OIDC_TRUSTED_ACR`.

If `kc2tTelegramId` does not get into the Keycloak user profile, the claim will be
empty: enable the attribute in the federation LDAP mapper or allow unmanaged
attributes in the realm profile. An empty claim with `PORTAL_TELEGRAM_LINK_SOURCE=idp`
removes the link on that sign-in.

Without a group list, all accounts sign in as `user`; the administrator list is always needed.

`PORTAL_OIDC_ADMIN_SUBJECTS` and `PORTAL_OIDC_OPERATOR_SUBJECTS` are a group bypass for
individual accounts by `sub`. This is a bootstrap path when groups do not exist yet.

Logout through the provider's end-session endpoint is not implemented: signing out ends the portal session.

### Second factor at the provider

`PORTAL_AUTH_MFA_MODE=auto` skips the local TOTP/Telegram only for an OIDC sign-in
whose verified ID token contains a trusted claim:

```ini
PORTAL_AUTH_MFA_MODE=auto
PORTAL_OIDC_TRUSTED_ACR=kc2t
PORTAL_OIDC_TRUSTED_AMR=mfa,otp
```

- `PORTAL_OIDC_TRUSTED_ACR`: comma-separated `acr` values.
- `PORTAL_OIDC_TRUSTED_AMR`: comma-separated `amr` values; one
  matching array element is enough.
- An empty list means "do not trust this kind of claim".
- `auto` without an OIDC provider or with both lists empty is a startup error.

Comparison is case-insensitive, surrounding whitespace is trimmed. `acr` is read
as a string, `amr` as an array or a string: Keycloak returns `amr` as an array, while a
single method may arrive as a string.

Failure is fail-closed: a missing claim, an empty value, a parse error or a mismatch means the
local factor is required. `on` and `off` work as before: `on` requires the
local factor even with a trusted claim, `off` remains break-glass and removes the
factor from all sign-ins.

The kc2t provider completes the confirmed sign-in; Keycloak computes `acr` with the
`AcrProtocolMapper` mapper from the session authentication level and the client's `acr.loa.map`.
After OTP, Keycloak adds `otp` or `mfa` to `amr`. Verify the
actual values in your realm's ID token and put them into the lists. If the ID
token does not carry the required value, sign-in continues with the local factor instead of
failing.

### Telegram ID from the provider

The owner of the Telegram link is a deployment setting. By default the panel and the bot
write the link; in `idp` mode the directory is the only source, and manual
changes are forbidden to everyone, including the portal administrator.

```ini
PORTAL_TELEGRAM_LINK_SOURCE=idp
PORTAL_OIDC_TELEGRAM_CLAIM=kc2tTelegramId
PORTAL_LDAP_TELEGRAM_ATTRIBUTE=kc2tTelegramId
```

- `PORTAL_TELEGRAM_LINK_SOURCE`: `manual` (default) or `idp`.
- `PORTAL_OIDC_TELEGRAM_CLAIM`: the ID token claim, default `kc2tTelegramId`;
  Keycloak returns it via the realm LDAP mapper from the AD DS attribute.
- `PORTAL_LDAP_TELEGRAM_ATTRIBUTE`: the LDAP search attribute, empty by default:
  LDAP does not manage the link.

In `idp` every enabled provider must be able to restore the link: OIDC requires a
non-empty claim, LDAP a non-empty attribute. No providers or no attribute set means
the portal does not start. Otherwise the startup cleanup (below) would have left
accounts without Telegram and without a recovery path.

Value parsing is shared: whitespace is trimmed, `strconv.ParseInt`, positive
numbers only. A string or a JSON number in the claim is read the same way.
An invalid value does not crash sign-in: the link is not created, and the
`telegram.link_invalid` event goes to the audit.

Synchronization runs on every sign-in through a provider, in the same transaction as
the account write: an account without a link or a link without an account is impossible.

| Value at the provider | What happens | Audit |
| --- | --- | --- |
| valid chat, free | the row is created or updated, `source=idp`, `synced_at=now` | `telegram.link_synced` |
| a different chat instead of the previous one | the chat is replaced, the old one becomes invalid | `telegram.link_rebound` |
| chat belongs to another account | the other account's row is not changed, the own row is deleted, sign-in continues without Telegram | `telegram.link_conflict` |
| empty or no attribute | the user's row is deleted, sign-in continues without Telegram | `telegram.link_cleared`, `reason=missing` |
| invalid value | the row is deleted, sign-in continues without Telegram | `telegram.link_invalid`, then `telegram.link_cleared`, `reason=invalid` |
| DB error | sign-in is rejected, no partial link remains | — |

On startup, `PORTAL_TELEGRAM_LINK_SOURCE=idp` deletes all rows that are not
confirmed by the provider (`source<>'idp'` or `synced_at IS NULL`), with the
`telegram.link_cleared` event and `reason=idp_mode_enabled`. This is a one-time
cleanup: manual links are invalid after the mode is enabled, and the row returns at the
next sign-in through the IdP.

In `idp` the manual paths respond with 409 `telegram.managed_by_idp`:

- `POST /auth/telegram/link`: both the form with `chatId` and code issuance;
- `DELETE /auth/telegram/link`;
- `POST` and `DELETE /admin/users/{id}/telegram`: the administrator also cannot
  replace or correct the chat;
- the bot on `/start <code>` answers that the Telegram ID is assigned by the AD DS administrator,
  and the code is not consumed.

Reading does not change: `GET /auth/me` returns `telegram.managedBy`, the admin list
returns `telegramLinkSource` (`none`/`manual`/`idp`), the Mini App looks up the account by `chat_id`
regardless of `source`. The bot sends messages only to those who pressed `/start`;
a failed Mini App sign-in attempt does not create a link (403
`auth.telegram_not_linked`).

In mixed mode OIDC and LDAP write the same row: the last provider sign-in sets the chat. If one
provider has no attribute set, sign-in through it does not touch the row, but the `idp`
configuration does not allow such a mode: every enabled provider must be
configured.

### Keycloak Admin API

```ini
PORTAL_KEYCLOAK_ADMIN_URL=https://auth.example.com
PORTAL_KEYCLOAK_REALM=portalawg3
PORTAL_IDP_ADMIN_CLIENT_ID=portalawg3-admin
PORTAL_IDP_ADMIN_CLIENT_SECRET_FILE=/etc/portalawg3/kc-admin-secret
PORTAL_KEYCLOAK_INSECURE_HTTP=false
```

Client `portalawg3-admin`: `publicClient=false`, `clientAuthenticatorType=client-secret`,
`serviceAccountsEnabled=true`, `standardFlowEnabled=false`,
`directAccessGrantsEnabled=false`. Its service account gets the `realm-management` client
roles: `manage-users`, `view-users`, `query-users`,
`manage-realm` (the latter is needed to create role groups).

What the adapter does:

- creates a user (`username`, `firstName`, `lastName`, `email`) and sets a
  temporary password via `PUT /users/{id}/reset-password` with `temporary=true`;
  Keycloak itself adds `UPDATE_PASSWORD` to `requiredActions`;
- maintains exactly one role group: joins the target one, then leaves the
  other known ones; creates missing groups in the realm;
- resets the password, deletes the account, reads state for the panel.

The URL is validated at startup: only `http` or `https`, without userinfo, query or
fragment. Loopback and `0.0.0.0` are rejected; `http` requires
`PORTAL_KEYCLOAK_INSECURE_HTTP=true`. For Keycloak in a container, specify the address at which
the realm is reachable by other clients, not `127.0.0.1`.

## Writing to the directory

By default the portal only reads. Writing is enabled by a master flag and
capability flags:

```ini
PORTAL_IDP_WRITE=true
PORTAL_IDP_CAN_CREATE=true
PORTAL_IDP_CAN_RESET_PASSWORD=true
PORTAL_IDP_CAN_MANAGE_GROUPS=true
PORTAL_IDP_CAN_DELETE=true
```

Startup checks:

- a capability without the master flag stops startup;
- writing without a provider that accepts it stops startup;
- `PORTAL_AUTH_MODE=oidc` with writing requires the Keycloak Admin API;
- with `PORTAL_IDP_WRITE=true` there must be exactly one group per role, and
  the names must not coincide.

Where writes go: an account with an `ldap` identity is written to the directory, with an `oidc`
identity via the Keycloak Admin API. An account with both identities is written to LDAP:
its password lives there. New accounts in `ldap` mode are created in the directory, in
`oidc` and `mixed` modes in Keycloak if a writer is configured.

### Creating an account

`POST /admin/users` or the "Create user" button. The portal writes the entry
(`uid`, `cn`, `sn`, `mail`, `userPassword`), puts it into one role group and
creates a local profile linked to the entry. The portal generates the password and
shows it once in the response; it is not in the database, log or audit.

The parent of a new entry is `PORTAL_LDAP_USER_BASE_DN`; an empty value means
`PORTAL_LDAP_BASE_DN`. If the search starts from the directory root, specify the people
container explicitly, otherwise accounts will land in the root.

### Changing a role

`PUT /admin/users/{id}/role`. The portal removes the old role group and adds the
new one, then updates the local role snapshot. Other groups of the account remain.
You cannot demote yourself or the last active administrator. A group that does not exist
in the directory responds with 409 `idp.group_not_configured`.

### Password reset

`POST /admin/users/{id}/password/reset`, the `mode` field is required.

| `mode` | What happens |
| --- | --- |
| `temporary` | the portal generates a password, writes it to the provider and returns it once in the response |
| `link` | the portal issues a one-time signed link valid for 15 minutes and sends it to the linked chat |

The "change at sign-in" flag is set when the provider supports it: AD DS
`pwdLastSet=0`, OpenLDAP with `pwdReset=TRUE` (requires the schema and the `ppolicy` overlay),
Keycloak `temporary=true`. If the provider does not accept the flag, the response carries
`mustChangePassword: false`, and the panel explains this to the administrator. For osixia,
`pwdReset` is not set without `ppolicy`. In AD DS the flag has no effect on accounts
with `DONT_EXPIRE_PASSWORD`: the portal sees this and also responds
`mustChangePassword: false`.

In AD DS the password is changed with the `replace unicodePwd` operation over LDAPS, as a separate
`modify` from `pwdLastSet=0`. Other modes have not changed: OpenLDAP writes
`replace userPassword`.

`mode=link` requires a linked chat (409 `password_reset.telegram_required`), a
configured channel (409 `password_reset.channel_unavailable`) and
`PORTAL_PUBLIC_URL` (409 `password_reset.link_unavailable`). The link is one-time:
re-sending responds with 410, re-issuing invalidates the previous one.

`GET /admin/idp/capabilities` tells the panel what is allowed in this installation and
echoes `PORTAL_IDP_ACCOUNT_URL`, the password change page at the OIDC provider.

### Deletion

`DELETE /admin/users/{id}` requires `PORTAL_IDP_CAN_DELETE`. The portal deletes the
account at the provider and only after success the local row, its identities,
sessions, chat, link codes and recovery codes. The audit is kept.

Without the permission the response is 409 `idp.write_disabled`: deleting only the local row
is not allowed, otherwise the person would return at the next sign-in. An account with peers requires
`force=true`. You cannot delete yourself or the last active administrator.

### Disabling

`PATCH /admin/users/{id}` with `disabled` is a local portal action and works even
without IdP writes: it terminates sessions, disables peers and blocks sign-in. Enabling it
restores sign-in; peers remain disabled until enabled manually.

## Mixed mode

`PORTAL_AUTH_MODE=mixed` enables both LDAP and OIDC. Configure both providers and both
group sets. An account linked to both is written via LDAP. `/auth/providers`
shows both sign-ins; in `oidc` and `ldap` modes the second sign-in is closed even if
its settings are filled in (see "Mode and providers").

## Moving from LDAP to Keycloak

A sign-in through Keycloak creates the `provider=oidc` identity with `subject` from the ID token.
The portal profile is then looked up by login.

### How the account is matched

`UpsertIdentity` (`internal/store/users.go`) looks up by `provider` + `subject`, and
on the first sign-in through a new provider by `lower(login)`:

- the login is taken from the `preferred_username` claim;
- a match with `lower(login)` of an existing account is the only automatic
  linking mechanism;
- there is no match by email, and there is no identity merge by an administrator.

Hence the rule: the `preferred_username` mapper in Keycloak must return
`sAMAccountName` or UPN, the format that was the login in the portal. Choose the
format in advance: changing the format after OIDC is enabled creates new profiles.

If `preferred_username` matches no account, a new profile is created: its own sessions,
its own grants and its own peers. The old profile remains with its peers and
chat link, and the person sees two dashboards. This is a limitation, not a promise to
"link by email".

### Migration order

1. Dump the database and `secret.key` per [UPGRADE.md](UPGRADE.md).
2. Create the `portalawg3` client and mappers; verify that `preferred_username`,
   `groups` and `kc2tTelegramId` arrive in the ID token.
3. Test sign-in with a test account in `PORTAL_AUTH_MODE=mixed` mode: LDAP
   keeps working, OIDC is added alongside.
4. Compare logins: for every account `preferred_username` must match the
   login in the portal. Fix mismatches in AD DS or in the mapper before enabling
   `auto`.
5. Enable `PORTAL_AUTH_MFA_MODE=auto` and `PORTAL_OIDC_TRUSTED_ACR` (or `_AMR`)
   after the provider actually sets this value.
6. Switch the chat link: `PORTAL_TELEGRAM_LINK_SOURCE=idp`, with a non-empty
   `kc2tTelegramId` for everyone who needs Telegram. The first start will delete manual
   links (`telegram.link_cleared`, `reason=idp_mode_enabled`).
7. Check approvals: in `web` the bot is not needed, in `telegram` a live approver and
   a linked chat of the peer owner are needed.
8. Remove LDAP from sign-in when OIDC is stable: `PORTAL_AUTH_MODE=oidc`. In this
   mode `/auth/ldap/login` responds with 404 `auth.provider_disabled`; the
   `PORTAL_LDAP_*` block can be kept for groups, profiles and the Telegram attribute.

### Rollback

- Restore `PORTAL_TELEGRAM_LINK_SOURCE=manual`: the panel and the bot write links again.
  Rows created by the directory remain and keep working.
- Restore `PORTAL_AUTH_MFA_MODE=on`: the local TOTP/Telegram is asked on all
  sign-ins. Local factors were not deleted, so sign-in is not blocked.
- Restore `PORTAL_AUTH_MODE=ldap` or `mixed`. The `provider=oidc` identities can be
  kept, they do not interfere with LDAP sign-in. If the profiles diverged and people need to
  return to their original accounts, delete the `user_identities` rows with
  `provider='oidc'`: the next sign-in will recreate the identity by login match.
- Approvals and peers do not depend on the IdP change: they are tied to the portal profile, not
  to the provider.

## Limitations

- On Windows AD DS only password reset was verified. Account creation, role change and
  deletion were not run on a live domain.
- Forced password change depends on the directory policy: without `ppolicy` in
  OpenLDAP the flag is not set.
- Email is not sent: `PORTAL_SMTP_*` is parsed, the channel responds
  "unavailable".
- `password_reset_tokens` rows live until use, expiry or account deletion.
  There is no separate automatic cleanup.
