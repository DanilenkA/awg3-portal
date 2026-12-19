# portalAWG3 documentation

[Русский](../README.md) · English

Documentation for the administrator and developer. Each document targets its
own task; there is no need to read everything in sequence.

| Document | Audience | When |
| --- | --- | --- |
| [INSTALL.md](INSTALL.md) | server administrator | first installation from the bundle |
| [UPGRADE.md](UPGRADE.md) | server administrator | upgrade, rollback, backup |
| [ADMIN.md](ADMIN.md) | administrator and operator | daily work in the panel |
| [CLIENTS.md](CLIENTS.md) | user and administrator | WireGuard and AmneziaWG clients, `.conf`, QR, Amnezia JSON |
| [IDP.md](IDP.md) | IdP administrator | LDAP, AD DS, Keycloak, roles, directory writes |
| [KC2T-INTEGRATION.md](KC2T-INTEGRATION.md) | IdP and server administrator | AD DS + Keycloak + kc2t integration: realm, flow, proxy, HA, acceptance; [public kc2t](https://github.com/DanilenkA/kc2t) |
| [TELEGRAM.md](TELEGRAM.md) | administrator | bot token, profile, Mini App, delivery |
| [API.md](API.md) | integrator, developer | contract 0.41.0: sign-in, errors, endpoints |
| [SECURITY.md](SECURITY.md) | security administrator | threat model, secrets, hardening |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | server administrator | what to do if |
| [HA-INSTALL.md](HA-INSTALL.md) | server administrator | two-node installation, HA PostgreSQL, VIP |
| [HA-TOPOLOGY.md](HA-TOPOLOGY.md) | architect, administrator | topology, NLB and data VIP, status, fence |
| [HA-UPGRADE.md](HA-UPGRADE.md) | server administrator | upgrade via standby, rollback, schema.max |
| [HA-AGENT.md](HA-AGENT.md) | server administrator | `portal-agent`: permissions, socket, commands |
| [HA-RUNBOOK.md](HA-RUNBOOK.md) | server administrator | operations: drain, failover, DB, fence |
| [HA-ACCEPTANCE.md](HA-ACCEPTANCE.md) | administrator, acceptance | checklist, status and acceptance boundaries |
| [MIGRATION-V2.md](MIGRATION-V2.md) | v2 administrator | moving data from awg-portal 2.x |
| [STATISTICS.md](STATISTICS.md) | administrator | periods, aggregates, retention |
| [ROADMAP.md](ROADMAP.md) | architect, administrator | what is closed in v1.6.1 and what remains |

First reading order: `INSTALL.md` → `IDP.md` → `TELEGRAM.md` → `ADMIN.md`. The
rest as needed.

Product overview, requirements and limitations are in the root
[README](../../README.en.md).
Configuration example: [deploy/env.example](../../deploy/env.example).
The full API contract: [api/openapi.yaml](../../api/openapi.yaml); the bundle
contains only the overview from [API.md](API.md).

kc2t is a standalone product for Telegram second factor, password reset,
recovery and its own dashboard: [repository](https://github.com/DanilenkA/kc2t),
[integration with portalAWG3](https://github.com/DanilenkA/kc2t/blob/main/docs/PORTALAWG3-INTEGRATION.md).
kc2t has its own Telegram bot and its own dashboard; portalAWG3 has its own bot
and its own Mini App dashboard. Mixing both products in one bot or dashboard is
not allowed.
