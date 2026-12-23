# Обновление, откат и бэкап

[English](en/UPGRADE.md) · Русский

Это руководство описывает single-ноду. HA-контур обновляется через standby по
[HA-UPGRADE.md](HA-UPGRADE.md): там порядок нод, drain, откат, проверка подписи
и отдельное обновление `portal-agent`. В `make release-ha` рядом с single
лежит `portalawg3-<версия>-ha-bundle.tar.gz`; для single-ноды он не нужен.

## Перед обновлением

1. Снять дамп базы и сохранить мастер-ключ:

   ```bash
   sudo -u postgres pg_dump -Fc -d portalawg3 > /var/backups/portal-$(date +%F-%H%M).dump
   sudo install -d -m 0700 /var/backups/portalawg3-keys
   sudo cp -a /etc/portalawg3/secret.key /var/backups/portalawg3-keys/secret.key-$(date +%F)
   ```

2. Запомнить текущую версию и схему:

   ```bash
   readlink -f /usr/local/bin/portal
   /usr/local/bin/portal -version
   psql "$(sudo cat /etc/portalawg3/db.dsn)" -Atc "select max(version_id) from goose_db_version"
   ```

3. Проверить свободное место под дамп, распакованный бандл и старые релизы.

`secret.key` без дампа бесполезен, дамп без ключа не даёт прочитать приватные
ключи пиров. Храните их вместе и вне сервера.

## Обновление на новую версию

Простой: портал недоступен от остановки до успешного `/readyz`, вместе с
миграциями. На большой базе миграция удлиняет окно.

1. Распаковать бандл и проверить его:

   ```bash
   tar -xzf portalawg3-<новая>-bundle.tar.gz
   cd portalawg3-<новая>
   sha256sum -c SHA256SUMS
   bin/portal -version
   ```

2. Разложить бинари и SPA в новый каталог релиза:

   ```bash
   sudo install -d -m 0755 /opt/portalawg3/releases/<новая>/bin
   sudo install -m 0755 bin/portal bin/approver bin/amneziawg-go /opt/portalawg3/releases/<новая>/bin/
   sudo rm -rf /opt/portalawg3/frontend/*
   sudo cp -a frontend/. /opt/portalawg3/frontend/
   sudo find /opt/portalawg3/frontend -type d -exec chmod 0755 {} +
   sudo find /opt/portalawg3/frontend -type f -exec chmod 0644 {} +
   ```

   Каталог SPA очищается перед копированием: файлы с хешем в имени от прошлой
   сборки иначе остаются на диске навсегда.

3. Остановить сервисы:

   ```bash
   sudo systemctl stop portalawg3-approver portalawg3
   ```

4. Применить миграции один раз новым бинарём:

   ```bash
   sudo env PORTAL_DB_DSN_FILE=/etc/portalawg3/db.dsn \
     /opt/portalawg3/releases/<новая>/bin/portal migrate
   ```

   `portal migrate` берёт тот же advisory-lock, что и старт портала, и в нём же
   поднимает `cluster_meta.schema.max` до применённой версии. Повторный запуск
   ничего не меняет. Вниз потолок не двигается: его снижает только откат схемы.

5. Переключить симлинки и запустить:

   ```bash
   sudo ln -sfn /opt/portalawg3/releases/<новая>/bin/portal /usr/local/bin/portal
   sudo ln -sfn /opt/portalawg3/releases/<новая>/bin/approver /usr/local/bin/approver
   sudo ln -sfn /opt/portalawg3/releases/<новая>/bin/amneziawg-go /usr/local/bin/amneziawg-go
   sudo systemctl start portalawg3
   sudo systemctl start portalawg3-approver
   ```

6. Проверить схему и готовность:

   ```bash
   DSN="$(sudo cat /etc/portalawg3/db.dsn)"
   psql "$DSN" -Atc "select max(version_id) from goose_db_version"
   psql "$DSN" -Atc "select value from cluster_meta where key = 'schema.max'"
   curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/readyz
   ```

   Ожидается `32`, `32` и `200`.

`PORTAL_DB_MIGRATE_ON_START` держите `false`: миграции применяет отдельный шаг.
Если он включён, портал применит миграции сам при старте, и `portal migrate`
не нужен; смешивать оба пути в одном обновлении не стоит.

Интерфейсы при рестарте поднимаются заново: портал перечитывает состояние из
базы и применяет его к демонам. Handshake пиров прерывается на время рестарта;
клиенты переподключаются сами.

## Путь 1.6.1 → 1.6.2

1.6.2 — визуальный редизайн WebUI: контракт API 0.41.0, схема БД 33 и
протокол агента те же, миграций нет; `portal migrate` не требуется.
Обновляйте standby, затем переведите интерфейсы failover и обновите бывшего
владельца. Держите бинарь, агент и `frontend/` одной версии 1.6.2: старый SPA
на новом бандле и новый SPA на старом бинаре не проверялись. Откат по схеме
на 1.6.1 допустим.

## Путь 1.5.5 → 1.6.1

1.6.1 — пер-пировый `ExtraEndpoint` для WireGuard и AmneziaWG с временным
roaming и fallback-пробой: контракт API 0.41.0, схема БД 33. Миграция `00033`
добавляет `peers.extra_endpoint text NOT NULL DEFAULT ''` и CHECK-ограничение
против комбинации с `approval_required`, данные не переписывает; в 1.6.1 новых
миграций нет. Перед первым обновлением снимите бэкап БД. В single-node
выполните `portal migrate` (или обновление через Web UI ставит и применяет
миграцию само); в HA обновляйте только standby по [HA-UPGRADE.md](HA-UPGRADE.md),
затем переведите интерфейсы failover и обновите бывшего владельца. После
миграции до схемы 33 ручной Web UI-откат на 1.5.5 отклоняется как
`schema_incompatible`; автоматический restorePrevious не откатывает схему.
Политика гибкого `ExtraEndpoint` выполняется в `wg.Manager`: в HA обновите
`portal-agent` из HA-бандла 1.6.1, иначе старый агент продолжит работать без
новой политики. `portal-agent` через Web UI не обновляется; новый агент из
HA-бандла даёт атомарный `replace_peer`. Откат на 1.6.0 на схеме 33 допустим по
схеме, но SPA/API рассчитаны на контракт 0.41.0: держите бинарь, агент и
`frontend/` одной версии.

## Путь 1.5.4 → 1.5.5

1.5.5 — исправление активности пиров в HA: контракт API 0.39.0 и схема БД 32
те же, миграций нет. Обновление обычное, в том числе через Web UI при агенте
1.5.4 и новее; `portal migrate` не требуется. Если узел всё ещё на агенте
1.5.2/1.5.3, сначала выполните переход на 1.5.4 по следующему разделу.

## Путь 1.5.3 → 1.5.4

1.5.4 — hotfix агента обновления HA-контура: контракт API 0.39.0 и схема БД
32 те же, миграций нет. В HA-контуре обновление через Web UI выполняет
portal-agent; на узле со старым агентом 1.5.2/1.5.3 сначала вручную или
средствами управления конфигурацией обновите `portal-agent` и unit из
HA-бандла 1.5.4 (см. [HA-UPGRADE.md](HA-UPGRADE.md)), затем обновляйте портал
через Web UI. После установки 1.5.4 права релиза и автоматический откат при
ошибке работают штатно. Ручной откат через Web UI поддерживает плоскую
раскладку `releases/<версия>/bin/...`; вложенный релиз старой установки
восстанавливается автоматически только при неудачном обновлении. `portal
migrate` не требуется.

## Путь 1.5.2 → 1.5.3

1.5.3 — патч провайдеров входа и документации: контракт API 0.39.0 и схема БД
32 те же, миграций нет. Порядок обновления обычный, `portal migrate` можно не
запускать: он ничего не изменит. После обновления проверьте выбранный
`PORTAL_AUTH_MODE`:

- `oidc` — `/auth/providers` показывает только OIDC, `POST /auth/ldap/login`
  отвечает 404 `auth.provider_disabled`; блок `PORTAL_LDAP_*` можно оставить для
  групп, профиля и атрибута Telegram.
- `ldap` — доступен только LDAP-вход, OIDC-эндпоинты закрыты.
- `mixed` — доступны оба входа.
- `dev` — ни одного.

Откат — вернуть симлинки на `/opt/portalawg3/releases/v1.5.2`; схема не
меняется.

## Путь 1.5.1 → 1.5.2

1.5.2 — hotfix агента обновления: контракт 0.39.0 и схема 32 те же, миграций
нет. Если на ноде юнит `portalawg3-agent` без `ReadWritePaths`, агент не может
писать в `/opt/portalawg3/releases`, `/opt/portalawg3/frontend` и
`/usr/local/bin`, поэтому self-update падает с `read-only file system`. Сначала
поставьте исправленный unit и `portal-agent` из 1.5.2 вручную или средствами
управления конфигурацией администратора, затем обновляйте портал через API.
После этого self-update работает.

## Путь 1.5.0 → 1.5.1

1.5.1 — патч интерфейса: контракт API 0.39.0 и схема БД 32 те же, миграций нет.
Порядок обновления обычный: распаковать бандл, проверить `SHA256SUMS`,
остановить юниты, поставить бинари и `frontend/`, переключить симлинки,
запустить портал и проверить `/readyz`. `portal migrate` можно не запускать:
он ничего не изменит. Откат — вернуть симлинки на
`/opt/portalawg3/releases/v1.5.0`; схема не меняется.

## Путь 1.4.0 → 1.5.0

1.4.0 работает на схеме 31, 1.5.0 требует 32. Обновление идёт одним прогоном
`portal migrate`; промежуточные релизы не нужны, и путь с 13 сразу до 32 —
штатный.

| Переход | Что добавляется |
| --- | --- |
| 31 → 32 | `telegram_links.source` (`manual`/`idp`) и `synced_at`: владелец привязки чата |

`00032` expand-only: существующие привязки получают `source=manual` и
продолжают работать. Down снимает только маркеры владения, сами привязки
остаются.

Что меняется по поведению:

- При `PORTAL_TELEGRAM_LINK_SOURCE=idp` первый старт удаляет привязки, которые
  каталог не подтверждал (`source<>'idp'` или `synced_at IS NULL`). Каждая
  удалённая строка оставляет событие `telegram.link_cleared` с
  `reason=idp_mode_enabled`; chat вернётся при первом входе через IdP. Перед
  включением режима проверьте, что claim `kc2tTelegramId` или атрибут
  `PORTAL_LDAP_TELEGRAM_ATTRIBUTE` заполнен у всех, кому нужен Telegram.
  Сквозная интеграция с kc2t, proxy/HA и приёмка — в
  [KC2T-INTEGRATION.md](KC2T-INTEGRATION.md).
- `PORTAL_AUTH_MFA_MODE=auto` не меняет вход через LDAP и OIDC без доверенного
  claim: локальный фактор остаётся обязательным. Включайте `auto` после того,
  как провайдер действительно ставит `acr` или `amr`.
- `PORTAL_APPROVAL_MODE=web` не требует токена бота. Обратное переключение на
  `telegram` снова требует и токен, и привязанный чат approver.
- Переход с LDAP на Keycloak связывает профиль только по совпадению логина;
  порядок и откат — в [IDP.md](IDP.md), раздел «Переход с LDAP на Keycloak».

## Путь 1.2.0 → 1.4.0

1.2.0 работает на схеме 28, 1.3.0 — на 29, 1.4.0 требует 31. Обновление
проходит одним прогоном `portal migrate`: промежуточные релизы не нужны.

| Переход | Что добавляется |
| --- | --- |
| 20 → 21 | `nodes`, `role_leases`, `node_events`, `cluster_meta`, `cluster_operations` — основа HA-контура |
| 21 → 22 | `auth_rate_limits` и `idempotency_keys`: общие лимиты входа и ключи идемпотентности в PostgreSQL |
| 22 → 23 | `interface_leases` и `interface_node_state`: lease data plane и наблюдённое состояние по нодам |
| 23 → 24 | `telegram_updates`, claim доставки заявок и роль в операциях — singleton-слой бота |
| 24 → 25 | `executor_id`, `executor_epoch`, `started_at` и терминальный `cancelled` у lifecycle-операций |
| 25 → 26 | `interfaces.vip_address`: адрес data plane как намерение оператора |
| 26 → 27 | runtime в `interface_node_state`: `running`, `pid`, `listen_port`, `peer_count`, `vip_address`, `lease_epoch` |
| 27 → 28 | `interface_node_state.runtime_observed_at` — собственный watermark наблюдения |
| 28 → 29 | `firewall_nat_rules.except_cidrs`: назначения, которые masquerade не трогает |
| 29 → 30 | `data_vips`, `data_vip_members`, `cluster_operations.data_vip_id`; занятый `interfaces.vip_address` становится группой из одного |
| 30 → 31 | `placement_groups`, `placement_group_members`, `cluster_operations.placement_group_id` |

Все миграции expand-only: старые строки сохраняют смысл, новые колонки имеют
default или допускают `NULL`. Обновление с 13 сразу до 31 — штатный путь;
установка на схеме 11 сначала проходит 11 → 13 из раздела v1.0.0.

Что меняется по поведению:

- `00026` и `00030` переносят data VIP интерфейса в группу. Существующие
  адреса продолжают обслуживаться без правки `ha-network.yml`: группа из
  одного читается как версия 2. Объединение интерфейсов в общую группу —
  отдельное действие оператора, порядок — в [HA-UPGRADE.md](HA-UPGRADE.md).
- `00030` требует, чтобы `ha-network.yml` на обеих нодах был не ниже
  `version: 2`; для общей группы — `version: 3`. Агент сверяет состав и отдаёт
  `topologyMismatch` при расхождении.
- `00029` добавляет `except` к NAT: пустое значение оставляет прежнее
  поведение.

Если `PORTAL_DB_MIGRATE_ON_START=false`, портал миграции не применяет: он
проверяет версию и пишет `database schema is behind the binary` с числами
`schema_version` и `required_version`, а `/readyz` отвечает 503. Примените
миграции через `portal migrate` или `goose` из репозитория:

```bash
goose -dir migrations postgres "$DSN" status
goose -dir migrations postgres "$DSN" up
```

`goose up` не поднимает `cluster_meta.schema.max`: после ручного прогона
выполните `portal migrate`, иначе старый потолок останется в базе.

## Откат на предыдущий бандл

Если схема не менялась, достаточно вернуть симлинки:

```bash
sudo systemctl stop portalawg3-approver portalawg3
sudo ln -sfn /opt/portalawg3/releases/<старая>/bin/portal /usr/local/bin/portal
sudo ln -sfn /opt/portalawg3/releases/<старая>/bin/approver /usr/local/bin/approver
sudo ln -sfn /opt/portalawg3/releases/<старая>/bin/amneziawg-go /usr/local/bin/amneziawg-go
sudo rm -rf /opt/portalawg3/frontend/*
sudo cp -a /opt/portalawg3/releases/<старая>/frontend/. /opt/portalawg3/frontend/ 2>/dev/null || true
sudo systemctl start portalawg3 portalawg3-approver
```

Если SPA старой версии не сохранён, панель останется от новой сборки: API
старой версии её запросов не знает. Держите копию каталога `frontend/` рядом с
каждым релизом.

Откат с 1.4.0 на 1.2.0 в HA-контуре требует отката схемы: потолок
`cluster_meta.schema.max` выше `PORTAL_SCHEMA_MAX` бинаря 1.2.0, и
`checkSchemaMax` отклоняет старт. В одиночном режиме потолок не проверяется, и
бинарь 1.2.0 на схеме 31 запустится, но групп data VIP и групп размещения не
знает: их адреса перестанут обслуживаться. Это не поддерживаемый режим.
Схема 31 обратима не всегда:

- `00031` (группы размещения) откатывается чисто: down удаляет только таблицы
  групп и колонку операции.
- `00030` (группы data VIP) отказывает, пока есть группа больше одного члена,
  и называет адреса. Сначала `POST /data-vips/{id}/collapse` оставляет адрес на
  одном интерфейсе, затем повторите откат. Без collapse обратимость не
  обещается: down молча потерял бы привязку оператора и оставил два интерфейса
  на одном адресе.
- `00029`…`00021` удаляют колонки и таблицы вместе с данными: `except` у NAT,
  runtime-наблюдения, lease, лимиты входа, ключи идемпотентности, историю
  операций.

```bash
sudo systemctl stop portalawg3-approver portalawg3
goose -dir migrations postgres "$DSN" down
```

Повторять до нужной версии. Каждый шаг удаляет свои данные. Поэтому штатный
откат — восстановить дамп, снятый перед обновлением:

```bash
sudo -u postgres pg_restore --clean --if-exists -d portalawg3 /var/backups/portal-<дата>.dump
sudo systemctl start portalawg3 portalawg3-approver
```

Новые пиры и правила файервола, созданные после дампа, при откате теряются.
Старые конфиги клиентов продолжают работать, если ключи не менялись: ротация
ключей и импорт из v2 меняют пару, после них клиентам нужен новый `.conf`.

## Совместимость версий

Проверка готовности сравнивает версию схемы с минимумом своего релиза.

| Бинарь | Требует схему |
| --- | --- |
| 1.6.2 | не ниже 33 |
| 1.6.1 | не ниже 33 |
| 1.6.0 | не ниже 33 |
| 1.5.5 | не ниже 32 |
| 1.4.0 | не ниже 31 |
| 1.3.0 | не ниже 29 |
| 1.2.0 | не ниже 28 |
| 1.1.0 | не ниже 20 |
| 1.0.2, 1.0.3 | не ниже 18 |
| 1.0.1 | не ниже 13 |

Старый бинарь на новой схеме запускается, только если потолок
`cluster_meta.schema.max` не выше его максимума. Потолок проверяется в
HA-контуре (`checkSchemaMax`); одиночная нода его не читает и проверяет только
минимум своей версии. Колонок и таблиц новее своего релиза старый бинарь не
знает: сроки, расписания, DNS, владельцы, гранты, lease, группы VIP и групп
размещения перестают работать. Это не поддерживаемый режим, а способ
запуститься до восстановления дампа.

Совместимость SPA и API: сборка панели рассчитана на контракт 0.41.0. Панель от
новой версии с API старой версии отвечает ошибками на незнакомых полях; держите
бинарь и `frontend/` одной версии.

## Бэкап

Что копировать:

| Что | Как часто | Замечание |
| --- | --- | --- |
| база | ежедневно и перед каждым обновлением | `pg_dump -Fc` |
| `/etc/portalawg3/secret.key` | один раз и при смене | без него ключи пиров нечитаемы |
| `/etc/portalawg3/portal.env`, `approver.env` | при каждом изменении | содержат настройки, не секреты |
| `deploy/telegram-bot.yaml`, `deploy/bot/avatar.png` | при изменении профиля | лежат в `/usr/local/deploy/` |
| каталог `frontend/` релиза | при каждом релизе | нужен для отката панели |

Секреты в `/etc/portalawg3/` (`secret.key`, `db.dsn`, `telegram.token`, пароли
LDAP, OIDC, Keycloak) копируйте в защищённое место: дамп базы без них
недостаточен.

Проверка дампа: разверните его на тестовой базе и сравните число интерфейсов,
пиров и последнюю версию схемы.

```bash
sudo -u postgres createdb portalawg3-restore
sudo -u postgres pg_restore -d portalawg3-restore /var/backups/portal-<дата>.dump
psql -d portalawg3-restore -Atc "select max(version_id) from goose_db_version"
psql -d portalawg3-restore -Atc "select count(*) from interfaces"
```

## Откат на v2

v2 и v3 не связаны базой и протоколом: v2 работает на SQLite и AmneziaWG 2.0,
v3 на PostgreSQL и AmneziaWG 3.1. Установка v3 не меняет ни базу v2, ни файлы
v2, поэтому откат сводится к возврату трафика.

1. Остановить и отключить сервисы v3:

   ```bash
   sudo systemctl disable --now portalawg3-approver portalawg3
   ```

2. Вернуть внешний контур на v2: DNS или прокси направляются на v2-портал, TLS
   остаётся прежним.

3. Сохранить дамп v3 и `secret.key`: они нужны для разбора и повторного
   включения v3.

Пиров и правил, созданных в v3, на v2 не будет. После отката клиентам v3
выдаются конфиги из v2. Обратный перенос данных из v3 в v2 не реализован;
перенос v2 → v3 описан в [MIGRATION-V2.md](MIGRATION-V2.md).

## Логи и диагностика обновления

```bash
journalctl -u portalawg3 -n 200 --no-pager
journalctl -u portalawg3-approver -n 100 --no-pager
```

Строки, которые стоит искать: `database migrations applied`,
`database schema is behind the binary`, `readiness check failed`,
`interface applied`, `bot profile updated`. Разбор отказов —
в [TROUBLESHOOTING.md](TROUBLESHOOTING.md).
