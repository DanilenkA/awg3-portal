# Документация portalAWG3

[English](en/README.md) · Русский

Документация для администратора и разработчика. Каждый документ рассчитан на
свою задачу; читать всё подряд не нужно.

| Документ | Кому | Когда |
| --- | --- | --- |
| [INSTALL.md](INSTALL.md) | администратор сервера | первая установка из бандла |
| [UPGRADE.md](UPGRADE.md) | администратор сервера | обновление, откат, бэкап |
| [ADMIN.md](ADMIN.md) | администратор и оператор | ежедневная работа в панели |
| [CLIENTS.md](CLIENTS.md) | пользователь и администратор | клиенты WireGuard и AmneziaWG, `.conf`, QR, Amnezia JSON |
| [IDP.md](IDP.md) | администратор IdP | LDAP, AD DS, Keycloak, роли, запись в каталог |
| [KC2T-INTEGRATION.md](KC2T-INTEGRATION.md) | администратор IdP и сервера | связка AD DS + Keycloak + kc2t: realm, flow, proxy, HA, приёмка; [публичный kc2t](https://github.com/DanilenkA/kc2t) |
| [TELEGRAM.md](TELEGRAM.md) | администратор | токен бота, профиль, Mini App, доставка |
| [API.md](API.md) | интегратор, разработчик | контракт 0.41.0: вход, ошибки, эндпоинты |
| [SECURITY.md](SECURITY.md) | администратор безопасности | модель угроз, секреты, hardening |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | администратор сервера | что делать, если |
| [HA-INSTALL.md](HA-INSTALL.md) | администратор сервера | установка двух нод, HA PostgreSQL, VIP |
| [HA-TOPOLOGY.md](HA-TOPOLOGY.md) | архитектор, администратор | топология, NLB и data VIP, статус, fence |
| [HA-UPGRADE.md](HA-UPGRADE.md) | администратор сервера | обновление через standby, откат, schema.max |
| [HA-AGENT.md](HA-AGENT.md) | администратор сервера | `portal-agent`: права, сокет, команды |
| [HA-RUNBOOK.md](HA-RUNBOOK.md) | администратор сервера | эксплуатация: drain, failover, БД, fence |
| [HA-ACCEPTANCE.md](HA-ACCEPTANCE.md) | администратор, приёмка | чек-лист, статус и границы приёмки |
| [MIGRATION-V2.md](MIGRATION-V2.md) | администратор v2 | перенос данных из awg-portal 2.x |
| [STATISTICS.md](STATISTICS.md) | администратор | периоды, агрегаты, retention |
| [ROADMAP.md](ROADMAP.md) | архитектор, администратор | что закрыто в v1.6.2 и что осталось |

Порядок первого чтения: `INSTALL.md` → `IDP.md` → `TELEGRAM.md` → `ADMIN.md`.
Остальное — по мере задач.

Обзор продукта, требования и ограничения — в корневом [README](../README.md).
Пример конфигурации — [deploy/env.example](../deploy/env.example).
Контракт API целиком — [api/openapi.yaml](../api/openapi.yaml); в бандле
лежит только обзор из [API.md](API.md).

kc2t — самостоятельный продукт для Telegram-второго фактора, сброса пароля,
recovery и собственного кабинета: [репозиторий](https://github.com/DanilenkA/kc2t),
[интеграция с portalAWG3](https://github.com/DanilenkA/kc2t/blob/main/docs/PORTALAWG3-INTEGRATION.md).
У kc2t свой Telegram-бот и свой кабинет; у portalAWG3 — свой бот и свой кабинет
Mini App. Смешивать оба продукта в одном боте или кабинете нельзя.
