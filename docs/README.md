# Документация portalAWG3

Документация для администратора и интегратора. Каждый документ рассчитан на
свою задачу; читать всё подряд не нужно.

| Документ | Кому | Когда |
| --- | --- | --- |
| [INSTALL.md](INSTALL.md) | администратор сервера | первая установка из бандла |
| [UPGRADE.md](UPGRADE.md) | администратор сервера | обновление, откат, бэкап |
| [ADMIN.md](ADMIN.md) | администратор и оператор | ежедневная работа в панели |
| [CLIENTS.md](CLIENTS.md) | пользователь и администратор | клиенты WireGuard и AmneziaWG, `.conf`, QR, Amnezia JSON |
| [IDP.md](IDP.md) | администратор IdP | LDAP, AD DS, Keycloak, роли, запись в каталог |
| [TELEGRAM.md](TELEGRAM.md) | администратор | токен бота, профиль, Mini App, доставка |
| [API.md](API.md) | интегратор, разработчик | контракт 0.23.0: вход, ошибки, эндпоинты |
| [SECURITY.md](SECURITY.md) | администратор безопасности | модель угроз, секреты, hardening |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | администратор сервера | что делать, если |
| [MIGRATION-V2.md](MIGRATION-V2.md) | администратор v2 | перенос данных из awg-portal 2.x |
| [STATISTICS.md](STATISTICS.md) | администратор | периоды, агрегаты, retention |
| [ROADMAP.md](ROADMAP.md) | владелец, архитектор | направления после v1.0.3; работы не начаты |

Порядок первого чтения: `INSTALL.md` → `IDP.md` → `TELEGRAM.md` → `ADMIN.md`.
Остальное — по мере задач.

Обзор продукта, требования и ограничения — в корневом [README](../README.md).
Пример конфигурации — [deploy/env.example](../deploy/env.example).
Контракт API целиком — `api/openapi.yaml` в этом репозитории; в бандле лежит
только обзор из [API.md](API.md).
