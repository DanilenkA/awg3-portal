# What to do if

[Русский](../TROUBLESHOOTING.md) · English

Symptom → cause → action. For every case, first check the journal:
`journalctl -u portalawg3 -n 100 --no-pager` and
`journalctl -u portalawg3-approver -n 100 --no-pager`.

For symptoms of the AD DS + Keycloak + kc2t stack (`acr`, Telegram linking,
proxy, login theme), see [KC2T-INTEGRATION.md](KC2T-INTEGRATION.md).

## `/readyz` returns 503

The response body is `service.unavailable`, and the cause is in the log:

```bash
journalctl -u portalawg3 -n 50 --no-pager | grep "readiness check failed"
```

The line carries an `error` with a prefix:

| Prefix | Cause | Action |
| --- | --- | --- |
| `database:` | PostgreSQL is unavailable or the DSN is wrong | check `psql` with the same DSN, the PostgreSQL service, the role's privileges |
| `schema:` | schema version is below 32 | apply migrations: [UPGRADE.md](UPGRADE.md) |

`/healthz` still returns 200 in this case: it checks the process only.

## The portal does not start and prints a list of errors

The configuration check collects all problems at once. Typical lines:

| Message | What to fix |
| --- | --- |
| `either PORTAL_DB_DSN or PORTAL_DB_DSN_FILE is required` | set one DSN source |
| `PORTAL_DB_DSN and PORTAL_DB_DSN_FILE are set at the same time` | leave one |
| `... must be mode 0600` | `chmod 0600` on the secret file |
| `PORTAL_SECRET_KEY: must decode to 32 bytes` | the key must be base64 of 32 bytes |
| `PORTAL_AUTH_MODE=dev is allowed only on a loopback address` | listen on `127.0.0.1` or enable the IdP |
| `PORTAL_APPROVAL_MODE=telegram requires ... TOKEN` | create the token file; in `web` mode the token is not needed |
| `PORTAL_APPROVAL_MODE: unknown mode` | allowed values are `off`, `telegram`, `web` |
| `PORTAL_AUTH_MFA_MODE=auto requires the OIDC settings` | `auto` works only with an OIDC provider |
| `PORTAL_AUTH_MFA_MODE=auto requires ... TRUSTED_ACR or ... TRUSTED_AMR` | set at least one non-empty trust list |
| `PORTAL_TELEGRAM_LINK_SOURCE=idp requires an enabled OIDC or LDAP provider` | enable a provider that returns the chat ID |
| `PORTAL_TELEGRAM_LINK_SOURCE=idp requires ... OIDC_TELEGRAM_CLAIM with ... OIDC_ISSUER` | set the claim for every enabled OIDC provider |
| `PORTAL_TELEGRAM_LINK_SOURCE=idp requires ... LDAP_TELEGRAM_ATTRIBUTE with ... LDAP_URL` | set the attribute when LDAP is enabled |
| `PORTAL_IDP_CAN_* require PORTAL_IDP_WRITE=true` | enable the master flag or remove the flags |
| `PORTAL_AUTH_MODE=oidc with PORTAL_IDP_WRITE=true requires the Keycloak Admin API settings` | set `PORTAL_KEYCLOAK_*` |
| `PORTAL_SPA_DIR: ... no such file or directory` | point to a directory with `index.html` |

An empty `PORTAL_SPA_DIR` is not an error: the portal works as an API only.

## LDAP: login fails

**`auth.invalid_credentials` with valid credentials.** Check in this order:

1. Does the service account bind? Check `ldapsearch` with its DN and the password
   from the file.
2. Is the user found by the filter? `PORTAL_LDAP_USER_FILTER` must contain
   exactly one `%s`.
3. Does a second bind with the user's password succeed? Directory bind-count
   limits and `ppolicy` may lock the account.
4. `PORTAL_LDAP_*_GROUPS` contains short CNs, not DNs.

**`auth.provider_unavailable`.** The directory is unavailable, the certificate
is not verified, or `ldaps://` does not come up. For a separate CA, the system
trust store must be updated: the portal does not read its own CA file.

**The user logs in but gets the `user` role.** The group did not match.
Comparison is exact and case-sensitive. `memberOf` returns a DN, so the value in
the group list must be a short CN. Check:

```bash
ldapsearch -x -H ldaps://dc1.example.com -D "cn=svc-portal,ou=services,dc=example,dc=com" -W \
  -b "ou=people,dc=example,dc=com" "(uid=user.one)" memberOf
```

If the entry is not a member of the groups, add it:

```bash
ldapmodify -x -H ldaps://dc1.example.com -D cn=admin,dc=example,dc=com -W -f add-member.ldif
```

```ldif
dn: cn=awg3porta_users,ou=groups,dc=example,dc=com
changetype: modify
add: member
member: cn=user.one,ou=people,dc=example,dc=com
```

**`the identity belongs to several role groups`.** The account is in more than
one role group. The portal took the highest one. Remove the extra groups or
enable `PORTAL_IDP_CAN_MANAGE_GROUPS`: then the portal will remove them itself
and record `user.role_normalized`.

**AD DS: a write fails on `Add`, `modify` or `member`.** The service account
lacks delegation. It needs `Create User objects`, `Write userPassword`,
`Write pwdLastSet`, `Write member` on the people OU and on the role groups. The
password is written only over LDAPS.

**AD DS: a password reset does not require a change at login.** `pwdLastSet=0`
is set only over LDAPS and only with write permission. Check `PORTAL_LDAP_URL`.

**OpenLDAP: `mustChangePassword: false`.** The `ppolicy` overlay or the password
policy schema is missing. Without them `pwdReset` is not set: the password works,
but there will be no forced change.

## Keycloak

**The portal does not start: `keycloak base URL points at a loopback address`.**
The address is `127.0.0.1`, `localhost` or `0.0.0.0`. Specify an address where the
realm is reachable from the portal network.

**`http` is rejected.** For a private test realm, enable
`PORTAL_KEYCLOAK_INSECURE_HTTP=true`; use TLS for production.

**503 `auth.provider_unavailable` on OIDC login.** Check the issuer, availability
of the discovery document, the exact redirect URI in the client and the system
clock.

**502 `idp.write_failed` when creating an account.** The service client does not
have the `manage-users`, `view-users`, `query-users`, `manage-realm` roles. Check
the service account roles of the `portalawg3-admin` client.

**409 `idp.group_not_configured`.** The realm has no `awg3porta_*` role group.
Create it or give the client `manage-realm` so the portal creates it itself.

**Everyone logs in as `user`.** The `groups` claim does not arrive, or
`PORTAL_OIDC_ADMIN_GROUPS` and `PORTAL_OIDC_OPERATOR_GROUPS` are not set.

**404 `auth.provider_disabled` on `/auth/ldap/login`.** `PORTAL_AUTH_MODE=oidc`
is enabled: LDAP password login is closed, and `/auth/providers` shows OIDC only.
The `PORTAL_LDAP_*` block can stay for groups, profile and the Telegram
attribute. For password login, switch the mode to `mixed` or `ldap`; in `ldap`,
OIDC login is closed in the same way. Check the selected mode in
[IDP.md](IDP.md).

## Telegram

**`menu_button was not applied by Telegram`.** The Mini App domain is not set in
BotFather. `/mybots` → bot → Bot Settings → Configure Mini App → a domain equal to
the host of `PORTAL_TELEGRAM_WEBAPP_URL`. Restart the approver.

**`bot profile not loaded`.** The approver did not find the profile. The path is
next to it in the log. Check `/usr/local/deploy/telegram-bot.yaml`, the file mode
and `PORTAL_TELEGRAM_PROFILE`. Without a profile, the bot works with the BotFather
settings.

**`bot profile applied partially`.** Some setters did not succeed: a token
without bot administrator rights, an unreachable `PORTAL_TELEGRAM_API_URL`, an
avatar refusal. Fix the cause and restart the approver: applying is idempotent.

**401 `auth.webapp_invalid`.** The `initData` signature does not match. Check in
order: the domain in BotFather matches `PORTAL_TELEGRAM_WEBAPP_URL`; the token in
`portal.env` and `approver.env` is the same; the server clock is synchronised.
The client rejects data older than 4 minutes: close the Mini App and reopen it
from the bot.

**403 `auth.telegram_not_linked`.** `initData` is valid, but the chat is not
linked to the account. Link it: a code from the panel and `/start <code>` in the
chat, login in the Mini App, or a manual chat ID on the "Users" screen.

**409 `telegram.managed_by_idp`.** The directory owns the link
(`PORTAL_TELEGRAM_LINK_SOURCE=idp`). The panel, the bot and the admin endpoint do
not change the chat: edit `kc2tTelegramId` in AD DS. Access is closed by
disabling the account in the panel.

**Telegram disappeared for a person in `idp` mode.** Check in order: the
`kc2tTelegramId` attribute is filled and positive; the claim arrives in the ID
token (client mapper and LDAP federation); the audit has
`telegram.link_conflict`, which means the chat is taken by another account, and
this has to be sorted out in AD DS. The `telegram.link_invalid` event means the
value was not parsed as a number.

**409 `password_reset.telegram_required`.** The account has no linked chat. Use
`mode=temporary` or link the chat first.

**409 `password_reset.channel_unavailable`.** There is no bot token: the delivery
channel is unavailable. `GET /admin/idp/capabilities` will return
`resetLink: false`.

**409 `password_reset.link_unavailable`.** `PORTAL_PUBLIC_URL` is not set: there
is nothing to build the link from.

**503 `mfa.recovery_delivery_failed`.** The message was not sent. The state did
not change: the factor and old codes remain as they were. Check the approver, the
chat and the token.

**The bot commands do not change.** The profile is applied at startup and on
`SIGHUP`; restart the approver. Changes made through BotFather are overwritten.

## The interface does not come up

Check `journalctl -u portalawg3 -n 100`. Typical causes:

| Cause | Check | Action |
| --- | --- | --- |
| no `/dev/net/tun` | `ls -l /dev/net/tun` | enable TUN on the host or in the container |
| insufficient privileges | the log shows a refusal to create the link or socket | a drop-in with `User=root` from [INSTALL.md](INSTALL.md) |
| socket directory unavailable | `ls -ld /run/portalawg3/wg` | check `RuntimeDirectory` and the owner |
| name is taken in Linux | `ip link show <kernel_name>` | set a different `kernel_name` |
| port is in use | `ss -lunp \| grep <port>` | change the interface port |

`409 interface.kernel_name_conflict` and `interface.listen_port_conflict` also
come from the API; the error text names the conflicting value.

## Firewall

**Traffic does not pass after a rule change.** The portal works fail closed: if
there is no policy or it is `degraded`, traffic is not passed. Check the
"Firewall" tab on the "Status" screen and `nft list table inet awgportal`.

**`firewall.config_invalid`.** The YAML file was not parsed; the previous set
remains active. The line of the file is shown in the log.

**`firewall.apply_failed`.** The kernel rejected the set. The previous set remains
active. A common cause is a reference to a non-existent interface.

**409 `firewall.interface_in_use`.** The interface is attached to a zone. The
message carries `details.zone`: detach the zone and retry the deletion.

**409 `firewall.rule_read_only` in `config` or `hybrid` mode.** The object was
created from the file; edit the file and click re-apply.

**409 `firewall.mode_read_only` in `config` mode.** Writing from the panel is
forbidden by the mode itself.

**The LAN behind `wg-routers` cannot see sites.** The WAN zone `wg-routers` has
no allow rule without an output zone. A rule with `via` for a WAN zone does not
compile; you need a rule like "zone `wg-routers`, destination `192.0.2.0/24`"
and an empty output zone. Check `nft list table inet awgportal`: `forward` must
contain the line `iifname "wg-routers" ip daddr 192.0.2.0/24 … accept`.

**DNS `192.0.2.10`/`.200` respond, but the client does not accept them.** Replies
leave with the tunnel source address instead of the LAN one: the NAT rule has no
`except`. Add the addresses to "Exceptions"; the compiler will emit
`ip daddr != { … } masquerade`. An empty exception list keeps the previous
behaviour.

**NAT between tunnels is rejected.** The output zone must differ from the source
zone and be WAN, mesh or client. The error `firewall.nat_invalid` in the panel or
`firewall.config_invalid` in the file names the zone.

## Cluster and groups

**The portal does not start: `PORTAL_HA_VIP_WEB`.** `PORTAL_WEB_INGRESS=vip` mode
requires a web VIP. Set the address or choose another mode: `nlb`, `cloudflared`
or `loopback`.

**The portal does not start: `PORTAL_HTTP_ADDR must be a loopback address`.** In
`cloudflared` and `loopback` modes the panel listens on loopback only: the tunnel
connector or local proxy connects to `127.0.0.1`. For simultaneous internal access
through Angie/NLB, keep Angie on the same node and proxy to `127.0.0.1:8080`, or
switch to `PORTAL_WEB_INGRESS=nlb` with the node address and point `cloudflared`
at that address.

**Cloudflare Tunnel gives a wrong client IP or 403.** Check that
`PORTAL_TRUSTED_PROXIES` contains the connector source address (`127.0.0.1/32`
and `::1/128` for a local `cloudflared`), and that the external hostname and
`Origin` match. Do not proxy `/metrics` through the tunnel.

**`/cluster` shows `topologyMismatch`.** `ha-network.yml` on the node differs from
the database: address, uplink or `data_vips` membership. `activate` returns
`validation_failed` with the `data_vips[i]` field. Bring the file in line with the
database state or change the group through the API.

**`state=degraded` on a data VIP group.** A member did not activate, and the
address was removed. After five failures, automatic retries stop:
`POST /data-vips/{id}/retry` allows a new attempt without restarting the portal.

**`state=incomplete` on a placement group.** A member is disabled, desired down or
without a lease: the addresses of all members on the node are removed. Enable the
member and wait for `healthy`. `split` means the members ended up on different
nodes; the set will return to one node after a 2× `PORTAL_HA_RENEW_INTERVAL`
grace period or a manual failover of the group.

**409 `data_vip.members_split_owner` when creating a group.** The members are
currently on different nodes, and the group requires one owner. The fallback
procedure is to disable the interfaces (`enabled=false`), create the group, and
enable them again: this is a downtime window.

**`/placement-groups` returns HTML instead of JSON.** The path is not in
`apiOnlyPrefixes`; this was the case before 1.4.0. Check the bundle version: in
1.4.0 the path always returns JSON.

## 403 `auth.csrf_failed` on every mutation

Causes, most frequent first:

1. The proxy drops the port in `Host`: `$http_host` is needed, not `$host`.
2. `Origin` does not match the external address: the panel is open under a
   different name.
3. The `Secure` cookie is sent over http: the portal is accessed without HTTPS.
4. The request is built manually without `X-CSRF-Token`.

Separately: login or a public method returned 403 because of a cookie that is not
in the database (the dump was restored, sessions were revoked). Starting with
v1.1.0 such a cookie is treated as absent, and login succeeds; 403 remains only
for a live session without a valid token. If 403 on login persists, clear the
portal cookies in the browser and try again.

## Metrics do not respond

`/metrics` lives on a separate listener `PORTAL_METRICS_ADDR` (`127.0.0.1:9090`
by default), not on the public port. Check the scrape from inside the host:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:9090/metrics
```

- 200: the listener works.
- Connection refused: `PORTAL_METRICS_ADDR` is empty or the port is busy; check
  `journalctl -u portalawg3 | grep -i metrics`.
- The portal does not start with `PORTAL_METRICS_ADDR must be a loopback address`:
  listen only on `127.0.0.1` or `::1`, and scrape from outside through a proxy or
  SSH tunnel.
- The public port returns 401 or 404 on `/metrics`: that is expected.

## Peers and configurations

**409 `peer.config_unavailable`.** The peer has no stored private key: this
happens after importing a server configuration that contains only public keys.
Import the client `.conf` for this peer or issue keys by rotation.

**409 `peer.endpoint_unavailable`.** `PORTAL_PUBLIC_URL` is not set, so signed
links are not created.

**409 `peer.address_conflict`.** The address is taken by another peer of the same
interface.

**409 `peer.rotation_already_pending`.** Rotation is already in progress: wait for
the decision or for the request to expire (5 minutes).

**429 `peer.rotation_rate_limited`.** More than 5 rotations per peer per hour.

**A signed link does not open.** It lives for 5 minutes and is bound to the peer
and the account that created it. Issue a new one.

## Mini App

**It opens empty.** Check: `frontend/` contains `telegram-web-app.js`; the SPA is
served over https; the domain is set in BotFather; `PORTAL_SPA_DIR` points to a
directory with `index.html`.

**404 on `/tma`.** `PORTAL_SPA_DIR` is empty: the portal works as an API, and the
proxy must serve static files. Or set the directory.

**`/stats` opens as JSON.** This is an API path, not a screen. The statistics
screen is `/statistics`.

**Pages refresh, but the data is stale.** Responses for `index.html` and the API
come with `no-store`; check whether the proxy is caching.

## Statistics

**Counters are zero.** Causes, in order:

1. `PORTAL_STATS_INTERVAL=0`: the sampler is disabled, only old rows are read.
2. The peer did not transfer traffic during the period.
3. The period is shorter than needed: `24h` shows only the current hour and the
   previous 23 hours in UTC.
4. Aggregates older than `PORTAL_STATS_RETENTION_DAYS` are deleted; the all-time
   total on the "Status" screen remains because it reads `traffic_lifetime`.

**All-time counters do not grow.** `traffic_lifetime` is filled by the same
sampler. Check the interval and the `stats` logs.

**Sessions do not appear.** A session is built from handshakes: without a
handshake there is no session. Check `PORTAL_STATS_SESSION_TIMEOUT`.

**After deleting a peer, its traffic disappeared from the periods table.** This is
expected: aggregates are bound to the peer. The node's all-time total is kept in
`traffic_lifetime`.

## Audit and status

**The audit is empty.** Events are written for changes, not for reads. Login,
creation and deletion of interfaces, changes to peers, the firewall and accounts
must be visible. If it is empty, check the period filters: `from` is inclusive,
`to` is exclusive.

**An event is not linked to the log.** `request_id` in the audit equals the
response `X-Request-ID` and the `request_id` field of the `http request` line in
the journal.

**A change was not applied, and the response reports an audit write error.** The
portal writes the event in the same transaction as the change and rolls the
change back if the write fails: refusing is better than leaving a mutation
without a trace. Check the `portalawg3` privileges on the `audit_events` table,
free disk space and `journalctl -u portalawg3`, which will show the cause from
the database. After fixing it, repeat the action.

**The audit log became shorter.** `PORTAL_AUDIT_RETENTION` (365 days by default)
or `PORTAL_APPROVAL_RETENTION` for terminal requests triggered. The numbers of
deleted rows are in the `maintenance finished` line of the portal journal.
Cleanup does not touch requests awaiting a decision, whatever the retention
period.

**The "Approvals" tab shows a warning.** The approver is offline: the heartbeat
is older than 30 seconds. Check `systemctl status portalawg3-approver` and the
token.

## Upgrade and rollback

**`database schema is behind the binary`.** The portal was started with
`PORTAL_DB_MIGRATE_ON_START=false` against a new database, and migrations were
not applied. See [UPGRADE.md](UPGRADE.md).

**After rolling back the binary, the panel is blank or shows errors.** The SPA
version does not match the API version. Restore the `frontend/` directory of the
same version too.

**Schema rollback.** `goose down` drops tables along with their data. The
standard path is restoring a dump.

## Build and bundle

**`bundle: the bundle has no docs/...`.** The bundle was built without `docs/`.
Run `make release` or `make dist` from the current branch.

**`EXPECT_SPA=1, but the bundle has no frontend/index.html`.** The bundle was
built with `make dist` (without the SPA). A release needs `make release`;
`verify-release` does not rebuild `dist` and expects the SPA.

**`signature check skipped`.** The bundle is not signed. A release needs
`make sign` with the key fingerprint and `make verify-release`.

**`VERSION must look like vX.Y.Z`.** The `VERSION` file has extra characters or a
line break in a different format.

**Two builds of the same commit produce different `MANIFEST.json` or archives.**
Check `SOURCE_DATE_EPOCH`: it must be the same, and `built_at` in the manifest
equals `date -u -d @<epoch>`. Repeat `make bundle-determinism`: the target builds
the release twice and compares every file, `SHA256SUMS` and the archive.

**`bundle-verify` rebuilt the bundle.** This happens only when there is no
archive in `dist`: the check builds the missing bundle using the CI path. It does
not touch an existing `dist/portalawg3-<version>-bundle.tar.gz`, and the SPA and
signature remain. If after an older version of the script `dist` has already lost
`frontend/`, rebuild the release:
`make release && make sign RELEASE_GPG_KEY=<fingerprint>`.

**`release-check: bundle-verify changed dist`.** The check changed a file in
`dist`. The cause is a rebuild on top of a finished release. Run `make release`
again and find out which target touched `dist`: `make bundle-verify` must not do
this when the archive exists.

**The full e2e suite fails after a backend change, while the affected specs are
green.** Run `make test-e2e`: the API response shape may have changed and the
fixture no longer matches reality. Compare the fixture with the controller
response without weakening the server-side check.
