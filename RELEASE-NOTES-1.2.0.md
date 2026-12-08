# portalAWG3 v1.2.0

Дата: 2026-12-08. Коммит: `5f09310`. Контракт API 0.33.0, схема БД 28.

Релиз добавляет HA-контур на двух нодах: второй бандл, `portal-agent`, data VIP,
singleton-роли и lifecycle обновления. Одиночная установка остаётся профилем по
умолчанию (`PORTAL_HA_ENABLED=false`) и HA-компонентов не требует.

## Highlights

- **Две поставки одного коммита.** `make release` собирает single-бандл,
  `make release-ha` — single и HA. Общие `portal`, `approver` и `amneziawg-go`
  в обоих архивах байт-в-байт одинаковы.
- **Web/API active/active.** Сессии, лимиты входа и второго фактора, ключи
  идемпотентности в PostgreSQL; SSE между нодами через `LISTEN/NOTIFY`;
  `GET /cluster`, drain/undrain, `X-Portal-Node`.
- **Data plane active/backup.** Lease с `epoch`, один владелец интерфейса,
  per-interface `vipAddress`, lease-gated keepalived, B1 закрыт сбросом
  conntrack в окне активации.
- **portal-agent.** Демоны, NAT-шим `awgportal_shim`, policy routing,
  точечные `add_peer`/`remove_peer`, update/rollback/reboot по сокету `0600`.
- **Singleton-роли.** `approver` и фоновые задачи через `role_leases` с TTL;
  потеря lease даёт шаг вниз и `cluster.role.lost`, зависший advisory lock
  переезд не блокирует.
- **Lifecycle.** Обновление, откат и перезагрузка только через standby, с
  cancel и fence исполнителя; `portal migrate` сам поднимает
  `cluster_meta.schema.max`.
- **Наблюдаемый runtime.** Владелец публикует `running/pid/port/peerCount/vip`
  в `interface_node_state`; standby читает его и честно показывает `stale`.
- **Безопасность.** `PORTAL_TRUSTED_PROXIES` для обратных прокси и
  `Idempotency-Key` для изменяющих запросов.

## Архивы

| Файл | Размер, B | SHA256 |
| --- | --- | --- |
| `portalawg3-v1.2.0-bundle.tar.gz` | 22 443 998 | `ccdd14f0a3a9870f9e71841b205491ab673f816255990f667265c30633b1b9fe` |
| `portalawg3-v1.2.0-ha-bundle.tar.gz` | 26 713 717 | `6894012a2e84ac7f37392fe53cde7d4a8dc8c9ef71955a7c96d577a1e538ddca` |
| `portalawg3-v1.2.0-src.tar.gz` | 4 149 368 | `6ce50eaf0dd62af03ebafcb1b88d91066913e861fca7a9622e4068e1c71cde6c` |

`portalawg3-bundle.tar.gz` — стабильный алиас single-архива, тот же SHA256.
`RELEASE.json` внутри архива: `commit 5f09310`, `contract 0.33.0`,
`requiredSchema 28`, `maxSchema 28`.

**Архивы подписаны.** `SHA256SUMS.sig` — отделённая GPG-подпись `SHA256SUMS`,
ключ `09D7BA4F5406DF79C1E3595D112B7601B2271A12`
(`DanilenkA (PortalAWG3_key) <gtdog@yandex.ru>`); публичная часть —
`release-key.asc`. Проверка:

```bash
gpg --import release-key.asc
gpg --verify SHA256SUMS.sig SHA256SUMS
sha256sum -c SHA256SUMS
```

Проверки состава пройдены: single 115 файлов, HA 127, `ha-bundle-verify` 129;
общие бинари и docs совпадают, single не содержит агента; подпись проверена
`gpg --verify`.

## Путь обновления

### Single-нода

1. Снять дамп базы и сохранить `secret.key`.
2. Установить бандл, заменить симлинки и юниты: [docs/UPGRADE.md](docs/UPGRADE.md).
3. Применить миграции (`portal migrate` или разовый старт с
   `PORTAL_DB_MIGRATE_ON_START=true`): схема 20 → 28.
4. Проверить `/readyz` 200 и `contractVersion` в `GET /system/status`.

### HA-контур

1. Обновляется только standby: [docs/HA-UPGRADE.md](docs/HA-UPGRADE.md).
2. Владелец data plane — после переезда интерфейсов.
3. `portal-agent` обновляется отдельным шагом: автообновление агента не
   выполняется.
4. Откат переключает симлинки и не откатывает схему.

## Breaking changes

- **Схема БД 28.** Бинарь 1.2.0 требует схему 28 и на схеме ниже 28 не
  стартует. Миграции `00021`–`00028` expand-only, данные не переписываются.
- **Контракт API 0.33.0.** Добавлены `/cluster`, роли, операции, ownership,
  drain/undrain, cancel, `vipAddress`, `Idempotency-Key`, `X-Portal-Node`.
  Удалённых полей и эндпоинтов нет; SPA и API держите одной версии.
- **Юнит портала.** `RuntimeDirectoryPreserve=yes`: `/run/portalawg3` больше не
  удаляется при остановке портала. Поведение юнита из бандла заменяет старый.
- **`PORTAL_TRUSTED_PROXIES`** по умолчанию пуст: источником остаётся адрес
  соединения. Если портал стоит за Angie/NLB/cloudflared и раньше полагался на
  `X-Forwarded-For`, задайте CIDR прокси, иначе аудит и лимиты увидят адрес
  прокси.

## Известные ограничения

- **CI GitHub Actions не участвовал.** Квота Actions storage исчерпана, а
  покупка дополнительного хранилища из региона недоступна; релиз собран и
  проверен локально (`bundle-verify` 115/127, `ha-bundle-verify` 129,
  `verify-fast`, race-short). CI-прогона на релизном коммите нет.
- **99% не заявляется.** Живая приёмка: 29 pass, 0 fail, 18 skip. Внешняя БД без
  Patroni — единая точка отказа, power fence в поставку не входит, split-brain
  дублирует web VIP, внешний путь до data VIP проверяется у администратора.
- **Skip 18:** Patroni/etcd/HAProxy/PgBouncer, подписанный update и rollback,
  agent update, offline-сценарии lifecycle и два sweeper. Причины — внешний
  контур и отсутствие релизного ключа.
- **Подписанный update не проверен живьём:** архивы подписаны и проверены
  `gpg --verify`, но живой update с подписанным архивом не выполнялся.
- **Approver без токена:** подтверждения в HA проверены при
  `PORTAL_APPROVAL_MODE=off`.
- **PgBouncer не поддерживается:** transaction pooling ломает `LISTEN` и
  session advisory locks.
- **NLB, port mapping и power fence** — зона администратора; портал их не
  настраивает и не проверяет.
- **Третий узел и 99,9%** продукт не обещает.

Полный чек-лист и статус: [docs/HA-ACCEPTANCE.md](docs/HA-ACCEPTANCE.md).
Топология и границы: [docs/HA-TOPOLOGY.md](docs/HA-TOPOLOGY.md).

## Проверка после установки

```bash
bin/portal -version
bin/portal-agent -version      # только HA-бандл: та же версия, protocol 1
sha256sum -c SHA256SUMS
curl -fsS http://127.0.0.1:8080/healthz
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/readyz
```

В HA дополнительно: `GET /cluster` → `mode: ha`, обе ноды `online`, у каждого
интерфейса один владелец lease; `/events` открывается на обеих нодах и передаёт
события между ними.
