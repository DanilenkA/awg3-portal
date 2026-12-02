# Обновление, откат и бэкап

## Перед обновлением

1. Снять дамп базы и сохранить мастер-ключ:

   ```bash
   sudo -u postgres pg_dump -Fc -d portalawg3 > /var/backups/portal-$(date +%F-%H%M).dump
   sudo install -d -m 0700 /var/backups/portalawg3-keys
   sudo cp -a /etc/portalawg3/secret.key /var/backups/portalawg3-keys/secret.key-$(date +%F)
   ```

2. Запомнить текущую версию:

   ```bash
   readlink -f /usr/local/bin/portal
   /usr/local/bin/portal -version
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

4. Включить миграции на один старт и переключить симлинки:

   ```bash
   sudo sed -i 's/^PORTAL_DB_MIGRATE_ON_START=.*/PORTAL_DB_MIGRATE_ON_START=true/' \
     /etc/portalawg3/portal.env
   sudo ln -sfn /opt/portalawg3/releases/<новая>/bin/portal /usr/local/bin/portal
   sudo ln -sfn /opt/portalawg3/releases/<новая>/bin/approver /usr/local/bin/approver
   sudo ln -sfn /opt/portalawg3/releases/<новая>/bin/amneziawg-go /usr/local/bin/amneziawg-go
   sudo systemctl start portalawg3
   ```

5. Вернуть `PORTAL_DB_MIGRATE_ON_START=false`, перезапустить портал, поднять
   бота:

   ```bash
   sudo sed -i 's/^PORTAL_DB_MIGRATE_ON_START=.*/PORTAL_DB_MIGRATE_ON_START=false/' \
     /etc/portalawg3/portal.env
   sudo systemctl restart portalawg3
   sudo systemctl start portalawg3-approver
   ```

6. Проверить схему и готовность:

   ```bash
   DSN="$(sudo cat /etc/portalawg3/db.dsn)"
   psql "$DSN" -Atc "select max(version_id) from goose_db_version"
   curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/readyz
   ```

   Ожидается `20` и `200`.

Интерфейсы при рестарте поднимаются заново: портал перечитывает состояние из
базы и применяет его к демонам. Handshake пиров прерывается на время рестарта;
клиенты переподключаются сами.

## Миграции версий

| Переход | Что добавляется |
| --- | --- |
| 13 → 14 | `peers.expires_at`, `peers.expired_at`, индекс по живым срокам |
| 14 → 15 | `peers.work_schedule`, `schedule_active`, `schedule_changed_at`, индекс |
| 15 → 16 | `peers.approval_changed_at`, заполнение из `updated_at` |
| 16 → 17 | `interfaces.dns_servers` (JSONB, CHECK на массив) |
| 17 → 18 | `interfaces.approval_applied_at`, `interfaces.peer_state_applied_at` |
| 18 → 19 | таблица `interface_grants` (гранты операторов на чужие интерфейсы) |
| 19 → 20 | частичный индекс `approval_requests_terminal_age_idx` под очистку терминальных заявок |

Все миграции применяются одним прогоном. Обновление с 13 сразу до 20 —
штатный путь; промежуточный релиз не нужен. Установка на схеме 11 сначала
проходит 11 → 13 из раздела v1.0.0, затем 13 → 20 этим прогоном.

Переход 17 → 18 отдельно: он добавляет две отметки применения на интерфейсе,
по одной на подтверждения и на состояние пира. Переход 18 → 19 добавляет одну
новую таблицу; существующие строки не меняются, интерфейсы и пиры без грантов
работают как раньше. Переход 19 → 20 меняет только индексы: таблицы
`audit_events` и `approval_requests` получают срок хранения
(`PORTAL_AUDIT_RETENTION`, `PORTAL_APPROVAL_RETENTION`), и очистка не должна
сканировать таблицу целиком. У `audit_events` подходящий индекс был с миграции
`00003`; новая миграция добавляет только индекс по
`COALESCE(decided_at, created_at)` для терминальных заявок. Данные не
переписываются. Новый бинарь требует схему не ниже 20
(`RequiredSchemaVersion`), поэтому без миграции он не стартует.

Если `PORTAL_DB_MIGRATE_ON_START=false`, портал миграции не применяет: он
проверяет версию и пишет `database schema is behind the binary` с числами
`schema_version` и `required_version`, а `/readyz` отвечает 503. Примените
миграции разовым стартом с `true` или через `goose` из исходного архива
релиза:

```bash
goose -dir migrations postgres "$DSN" status
goose -dir migrations postgres "$DSN" up
```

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

Откат с v1.1.0 на v1.0.3 при схеме 20 проходит по этому же пути: миграции
18 → 19 и 19 → 20 только добавляют таблицу `interface_grants` и индекс, старый
бинарь их не читает и стартует на схеме 20, потому что требует не ниже 18.
Гранты при этом перестают действовать: в интерфейсе v1.0.3 их нет. Чтобы вернуть
гранты, поставьте v1.1.0 обратно; таблица, индекс и строки сохранятся. Очистку
аудита и заявок старый бинарь не выполняет: история просто растёт до возврата
v1.1.0.

Если новая версия уже применила миграции, откат бинаря схему не возвращает.
`goose down` в миграциях есть, но обратный прогон удаляет таблицы вместе с
данными и штатным способом отката не считается. Рабочий путь — восстановить
дамп, снятый перед обновлением:

```bash
sudo systemctl stop portalawg3-approver portalawg3
sudo -u postgres pg_restore --clean --if-exists -d portalawg3 /var/backups/portal-<дата>.dump
sudo systemctl start portalawg3 portalawg3-approver
```

Если дампа нет и нужен именно откат схемы, `goose down` откатывает по одной
миграции:

```bash
goose -dir migrations postgres "$DSN" down
```

Повторять до нужной версии. Каждый шаг удаляет колонки вместе с данными:
сроки, расписания, DNS, watermarks и гранты не восстанавливаются; шаг 20 → 19
удаляет только индекс очистки. Поэтому откат схемы остаётся аварийным путём, а
не штатной процедурой.

Новые пиры и правила файервола, созданные после дампа, при откате теряются.
Старые конфиги клиентов продолжают работать, если ключи не менялись: ротация
ключей и импорт из v2 меняют пару, после них клиентам нужен новый `.conf`.

## Совместимость версий

Проверка готовности сравнивает версию схемы с минимумом своего релиза. Бинарь
v1.1.0 требует схему не ниже 20. Бинари v1.0.2 и v1.0.3 требуют 18 и на схеме
20 запустятся: таблицу `interface_grants` и новый индекс они не знают и не
читают, гранты в них не действуют, а очистка истории им неизвестна. Бинарь
v1.0.1 требует 13, поэтому на схеме 20 он запустится, но колонок и переходов
14–20 не знает: сроки, расписания, DNS, владельцы, точечные применения, гранты и
сроки хранения истории перестанут работать. Это не поддерживаемый режим, а
способ запуститься до восстановления дампа.

Совместимость SPA и API: сборка панели рассчитана на контракт 0.25.0. Панель от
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
