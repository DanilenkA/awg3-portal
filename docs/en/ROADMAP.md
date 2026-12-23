# Roadmap

[Русский](../ROADMAP.md) · English

Below is what is closed by v1.6.2 and which directions remain open. Deadlines
and estimates are not fixed; open items are not included in the current release
or bundle.

## Closed

### v1.6.2

**Quiet Console WebUI.** Visual redesign of the panel without changing the API,
database schema or product logic: new light and dark theme tokens, local Manrope
and JetBrains Mono fonts, a dark sidebar with grouped sections, and a light
header with breadcrumbs. All pages and dialogs moved to the shared components
for tables, tabs, tiles, filters and forms; on mobile, tables turn into cards.
Peer actions are grouped in the "More" menu while every operation is kept. API
contract 0.41.0, schema 33, no migrations.

### v1.6.1

**Flexible ExtraEndpoint.** The optional per-peer `ExtraEndpoint` works for
WireGuard and AmneziaWG as a preferred endpoint: a valid packet from another
address temporarily switches the endpoint, activity extends the roaming window,
after activity fades the Manager returns the endpoint to `ExtraEndpoint` with a
single UAPI set; if the preferred endpoint is unavailable, a fallback probe of
the last roaming address is performed. The policy lives in `wg.Manager` on top
of the stock `amneziawg-go`, without a daemon fork and without new migrations.
API contract 0.41.0, schema 33, the client `.conf` does not change;
approval+endpoint is still prohibited.

### v1.6.0

**WireGuard ExtraEndpoint.** The optional server-side per-peer endpoint
`IPv4:port` is stored in `peers.extra_endpoint` (schema 33) and applies to
WireGuard interfaces. Change A→B is done with a targeted `AddPeer` without
resetting neighbors; clearing A→empty is done with an atomic remove+add of one
peer (`replace_peer`) in the new agent, the old agent gets a fallback of full
apply. In the UI, the field and the read-only "Current endpoint" are shown
separately; approval peers with ExtraEndpoint are prohibited by a CHECK
constraint and the API. API contract 0.40.0, the client `.conf` does not change.

### v1.5.5

**Peer activity in HA.** The interface owner publishes a snapshot of handshakes
to `cluster_meta`, standby nodes read it with `nodeId`/`epoch` validation and,
if absent, use the stored handshake from `peer_traffic`. For rotation, failover,
group failover and connection approval, a strict live status request is
preserved; an agent or daemon error is not masked by a historical snapshot. The
"Peers" page is protected from being overwritten by a stale response. The
contract and schema did not change.

### v1.5.4

**Update agent.** The release tree gets explicit `0755`/`0644` permissions
regardless of `UMask=0077`; the agent recognizes flat and nested layouts of the
current release and, on a start error or `/readyz` error, returns symlinks,
frontend and services to the previous release. An indeterminate current release
is rejected before stopping services. Manual Web UI rollback supports the flat
layout `releases/<version>/bin/...`; a nested release from an old installation is
automatic rollback only. The contract and schema did not change.

### v1.5.3

**Sign-in providers obey the mode.** `PORTAL_AUTH_MODE=oidc` no longer shows
LDAP sign-in and closes `POST /auth/ldap/login` (404 `auth.provider_disabled`);
in `ldap`, OIDC sign-in is closed, in `mixed` both are available, in `dev`
neither is. The LDAP client in `oidc` remains for groups, profile and the
Telegram attribute. `/setup` and wizard facts show the same provider set as
`/auth/providers`. The API contract and database schema did not change.

### v1.5.2

**Update agent.** The `portalawg3-agent.service` unit allows writes only to
`/opt/portalawg3/releases`, `/opt/portalawg3/frontend` and `/usr/local/bin`;
without this, `ProtectSystem=strict` broke self-update with
`read-only file system`. A check was added to `check-ha-templates`. The contract
and schema did not change.

### v1.5.1

**Interface.** Fixed the sticky header and user menu jump on a scrolled page;
dialogs, tables and mobile cards fit the viewport at 360/390/768/1280; an e2e
regression was added. The API contract and database schema did not change.

### v1.5.0

**Provider-side second factor.** `PORTAL_AUTH_MFA_MODE=auto` trusts `acr`/`amr`
from the verified ID token and leaves local TOTP/Telegram for LDAP and for
sign-ins without the claim. The portal reads `PORTAL_OIDC_TRUSTED_ACR` and
`PORTAL_OIDC_TRUSTED_AMR`; `off` remains break-glass.

**Telegram ID from the directory.** `PORTAL_TELEGRAM_LINK_SOURCE=idp` makes
AD DS the sole owner of the binding: the `kc2tTelegramId` claim or the
`PORTAL_LDAP_TELEGRAM_ATTRIBUTE` attribute is applied on every sign-in, schema
32 stores `source` and `synced_at`, manual paths respond 409
`telegram.managed_by_idp`.

**Connection approval without a bot.** `PORTAL_APPROVAL_MODE=web` keeps the
request, limit and 30-minute lease and moves the decision to the panel; no bot
or bound chat is needed.

### v1.4.0

**Data VIP groups.** One address serves several interfaces: `data_vips` and
`data_vip_members`, derived ownership via a lease of all members, AND-health of
markers, `ha-network.yml` `version: 3`, API `/data-vips` and a card on the
"Cluster" screen.

**Placement groups.** A set of interfaces always lives on one node and keeps
its addresses; `ClaimPlacement` takes the whole set in one transaction.
Intersection with a data VIP group merges both groups into one lease-unit, and
the panel warns about this before preflight and submit.

**Routes through another tunnel.** Top-level `routes` in `ha-network.yml`
(`version: 2`): the agent sets a route in the main table with `protocol 200` and
removes only its own routes on `deactivate`.

**LAN ingress and NAT `except`.** Non-egress allow rules of the `wan` zone are
compiled into `forward` as ingress; the NAT rule gained exceptions and egress to
the client/mesh zone.

**Web ingress modes.** `PORTAL_WEB_INGRESS=vip|nlb|cloudflared|loopback`; a web
VIP is mandatory only in `vip`.

**Repeated v2 import.** Self-heal of mappings: a mapping to a deleted interface
or peer is recreated or cleared with a report event; preview shows
create/update/remove.

### v1.2.0

**HA deployment.** Two distributions from one commit, `portal-agent`, data VIP,
singleton roles via `role_leases`, upgrade lifecycle via standby, SSE between
nodes via `LISTEN/NOTIFY`.

### v1.1.0

**Operator access to other interfaces.** Three levels (`view`, `toggle` peers,
`create` peers) on another user's interface, the `interface_grants` table,
schema 19 (in v1.1.0 the schema reached 20 because of the history cleanup
index), contract 0.25.0. Grants do not allow changing or deleting an interface,
deleting or rotating peers owned by others, approving connections,
configurations or import.

## Login and interface names

- Sign-in via AD accepts one login format: `sAMAccountName` or UPN, depending on
  the setting. Support for both formats simultaneously is needed.
- An interface name in Linux is limited to `^[a-z][a-z0-9-]{0,14}$`: `_` and
  uppercase letters are rejected. It needs to be decided whether to extend the
  rule or transliterate the name.

## WAN ingress: port forwarding

Ingress rules of the WAN zone and NAT exceptions were closed in 1.3.0. Not
covered is port forwarding from an external network: DNAT with destination
selection, rules for traffic that does not come from a VPN interface, and
verification on a live kernel. A zone model for WAN and rule ordering are
needed.

## Routing: multiple uplinks

A route in the main table through another tunnel was closed in 1.3.0. What
remains is multiple uplinks simultaneously, route selection by source and fwmark
for server traffic beyond the default route.

## Role synchronization with IdP

The role comes from an IdP group at sign-in. Reverse synchronization (the portal
changes the group, the IdP applies the change without the next sign-in) and
periodic state reconciliation are not implemented; currently directory writes
happen only on administrator action.

## API tokens

Access to the API without a cookie session for integrations and monitoring:
token issuance, scope of permissions, expiration, revocation. Currently the only
way is a user session, and `/metrics` is not part of the contract.

## AIO Docker Compose

One stack for a clean VPS: portal, approver, PostgreSQL, IdP/Keycloak and TLS
terminator, one `.env`, `minimal` and `ldap` profiles, a setup container for
secrets, migrations and the first administrator. Currently the distribution is
a bundle for a deployment where PostgreSQL, IdP and TLS already exist.

## Third node, power fence and the 99.9% forecast

Two nodes, VIP and lease were closed in 1.2.0–1.4.0. Open: a third node and
quorum, power fence (IPMI/Proxmox) in the distribution, active Angie checks, a
verified external HA PostgreSQL. Availability of 99.9% is a projected estimate
under normal operation, not a guarantee: it depends on HA PostgreSQL, power
fence, the external path to the data VIP and web ingress; without power fence
the split-brain risk remains.

## Multi-server in one stack

The portal manages several servers in different deployments or VPS: node
identity, interface placement, remote agents or tunnels, a single panel and
correct behavior when one node fails. Currently one portal serves one node.
