# API: обзор контракта 0.41.0

[English](en/API.md) · Русский

Полное описание схем, полей и кодов ответов — в `api/openapi.yaml` исходного
репозитория. Этот документ объясняет правила, которые действуют на всех
эндпоинтах, и даёт карту по группам.

Базовый URL — тот же origin, что у панели: контракт объявляет `servers: [/]`.
Отдельного версионирования в пути нет; версия контракта сообщается в
`GET /system/status` (`contractVersion`) и в заголовках сборки
(`portal -version`).

## Аутентификация

Схема одна: серверная сессия в cookie.

| Свойство | Значение |
| --- | --- |
| Cookie | `portalawg3_session` (имя меняется `PORTAL_AUTH_COOKIE_NAME`) |
| Флаги | `HttpOnly`, `SameSite=Lax`, `Secure` при `PORTAL_AUTH_SECURE_COOKIES` |
| Время жизни | `PORTAL_AUTH_SESSION_TTL`, по умолчанию 12 часов |
| CSRF | заголовок `X-CSRF-Token` для всех небезопасных методов |
| Источник токена | `GET /auth/me`, поле `csrfToken` |

Небезопасный метод без сессии отвечает 401 `auth.required` или
`auth.session_expired`. Небезопасный метод с сессией, но без верного CSRF —
403 `auth.csrf_failed`. Если браузер прислал `Origin`, он должен совпадать с
`Host` вместе с портом.

Cookie, которой нет в базе (дамп восстановили, сессию отозвали), считается
отсутствующей: публичные методы, включая вход, её не требуют и не проверяют
CSRF. Валидная сессия сохраняет проверку токена.

Публичные операции объявлены в контракте как `security: []`: проверки
`/healthz` и `/readyz`, вход (`/auth/providers`, `/auth/oidc/*`,
`/auth/ldap/login`, `/auth/telegram/webapp`, `/auth/telegram/link`), шаги второго
фактора, страница сброса `/auth/password/reset/{token}`. Подписанная ссылка на
конфиг `/peers/{id}/config?link=...` тоже работает без сессии: токен в query —
самостоятельное удостоверение.

`/metrics` не входит в контракт: это служебный эндпоинт Prometheus. Портал
отдаёт его отдельным loopback-listener `PORTAL_METRICS_ADDR` (по умолчанию
`127.0.0.1:9090`); публичный порт отвечает 401 или 404.

## Вход

**LDAP.** `POST /auth/ldap/login` с логином и паролем.

- Без второго фактора — 200, cookie сессии в ответе.
- С включённым фактором — 202 с описанием челленджа, cookie
  `portalawg3_mfa` на 5 минут и пустой список методов, которые ещё доступны.
  Сессия создаётся только после фактора.
- Ошибки: 401 `auth.invalid_credentials`, 423 `auth.mfa_locked` с
  `details.retry_after_seconds`, 429 `auth.rate_limited`, 404
  `auth.provider_disabled`, 503 `auth.provider_unavailable`.

**OIDC.** `POST /auth/oidc/authorize` возвращает URL и ставит короткоживущую
cookie со `state` и PKCE verifier. Браузер уходит на провайдера, провайдер
возвращает его на `GET /auth/oidc/callback`; ответ 302 на
`PORTAL_AUTH_REDIRECT_URL` с `auth=ok`, `auth=mfa` или `auth_error=<код>`.

**Mini App.** `POST /auth/telegram/webapp` с `initData` возвращает сессию.
Подпись проверяется токеном бота; данные старше 4 минут отклоняются. Коды
ошибок: `auth.webapp_invalid`, `auth.telegram_not_linked`, `auth.rate_limited`.

**Второй фактор.** Шаги:

| Метод | Назначение |
| --- | --- |
| `GET /auth/mfa` | состояние фактора текущей сессии |
| `POST /auth/mfa/totp/setup` | секрет и `otpauth://` для QR |
| `POST /auth/mfa/totp/activate` | первый код, включение TOTP и выдача кодов восстановления |
| `POST /auth/mfa/totp/verify` | завершение входа кодом TOTP |
| `POST /auth/mfa/recovery` | завершение входа кодом восстановления |
| `POST /auth/mfa/poll` | опрос решения по входу через Telegram |
| `POST /auth/mfa/recovery/regenerate` | новый набор кодов |

Четыре неверных кода блокируют аккаунт на час; блокировка снимается в панели или
командой `portal mfa unlock <login>` на хосте.

**Выход.** `POST /auth/logout` удаляет сессию и очищает cookie. Требует CSRF.

## Ошибки

Любая ошибка — объект `Error`:

```json
{
  "code": "peer.not_found",
  "message": "the peer does not exist",
  "request_id": "0193f2d4-8a1b-7c3d-9e4f-5a6b7c8d9e0f",
  "retryable": false
}
```

`code` стабилен, `message` — для разработчика, `details` несёт контекст (имя
зоны, список пиров, `retry_after_seconds`). Каждый ответ несёт `X-Request-ID`;
то же значение попадает в лог и в аудит.

Коды состояния не смешиваются:

| Код | Смысл |
| --- | --- |
| 401 | сессии нет или она истекла |
| 403 | роль или CSRF не позволяют действие |
| 404 | объекта нет или он не виден вызывающему |
| 409 | конфликт состояния: занятое имя, повторная операция, запрет по правилу |
| 410 | одноразовая ссылка истекла или использована |
| 413 | тело больше лимита |
| 422 | входные данные не прошли проверку; `details` перечисляет поля |
| 429 | сработал предел частоты; `retryable: true` |
| 502 | провайдер IdP отказал в записи |
| 503 | зависимость недоступна: база, IdP, бот, канал доставки |

Группы кодов по префиксу: `auth.*`, `interface.*`, `peer.*`, `firewall.*`,
`user.*`, `idp.*`, `password_reset.*`, `telegram.*`, `approval.*`, `artifact.*`,
`import_v2.*`, `setup.*`, `validation.failed`, `service.unavailable`,
`internal.error`. Полный список — в `api/openapi.yaml` в описаниях операций.

Коды, на которые смотрит клиент:

| Код | HTTP | Смысл |
| --- | --- | --- |
| `telegram.already_linked` | 409 | чат уже привязан к другой учётке |
| `telegram.not_linked` | 404 | привязки нет |
| `telegram.managed_by_idp` | 409 | привязкой владеет каталог (`PORTAL_TELEGRAM_LINK_SOURCE=idp`); ручные пути, включая админские, запрещены |
| `approval.not_required` | 409 | подтверждение отключено (`PORTAL_APPROVAL_MODE=off`) или пир его не требует |

## Пределы

| Что | Значение |
| --- | --- |
| Тело запроса | 1 MiB, кроме загрузки установщика и базы импорта v2 |
| Загрузка установщика | `PORTAL_ARTIFACTS_MAX_BYTES`, по умолчанию 256 MiB плюс 1 MiB на multipart |
| Загрузка базы v2 | `PORTAL_IMPORT_V2_MAX_BYTES`, по умолчанию 64 MiB плюс 1 MiB на multipart |
| Точки графика | не больше 2000 на окно; иначе 422 `validation.failed` |
| Вход | 10 попыток на 5 минут на пару адрес и логин |
| Шаги второго фактора | 3 попытки на 5 минут |
| Страница сброса | 20 попыток на 10 минут на адрес |
| Ротация ключей | 5 на пир в час |
| Запрос подтверждения | ограничен на пир |
| Массовые действия в панели | 50 объектов за одно действие (ограничение клиента) |

Лимиты считаются в памяти процесса. После рестарта счётчики обнуляются. В HA
окна входа и второго фактора лежат в таблице `auth_attempts` и общие для обеих
нод: десять попыток одной пары адрес и логин тратятся на кластер, а не на узел.

## Живые события (SSE)

`GET /events` — поток Server-Sent Events для панели и Mini App. Это транспорт
SPA, а не часть JSON-контракта: в `api/openapi.yaml` его нет, сгенерированные
клиенты его не знают.

| Свойство | Значение |
| --- | --- |
| Авторизация | обычная сессионная cookie; без сессии 401 JSON |
| `Content-Type` | `text/event-stream; charset=utf-8` |
| Кэш | `Cache-Control: no-store`, `X-Accel-Buffering: no` |
| Переподключение | `retry: 3000` в начале потока |
| Предел одного потока | 30 минут; затем клиент переподключается и сессия проверяется снова |
| Heartbeat | событие `heartbeat` каждые 15 секунд |

События:

| Событие | Данные |
| --- | --- |
| `ready` | `{"at":"..."}` — поток открыт |
| `change` | `{"resources":["peers"],"at":"..."}`, `id` — номер события |
| `heartbeat` | `{"at":"..."}` |

`change` называет только изменившиеся ресурсы: `peers`, `interfaces`,
`firewall`, `users`, `audit`, `status`, `stats`, `files`. Ни имён пиров, ни
ключей, ни логинов в payload нет: страница сама перечитывает свой API, который
проверяет роль и владельца. Событие не заменяет права.

`Last-Event-ID` сервер не использует: повторной доставки нет. После обрыва
клиент открывает поток заново и перечитывает ресурсы своей страницы. Медленного
подписчика сервер отключает, когда его буфер переполняется; это тот же путь:
переподключение и полное перечитывание.

В HA каждая нода держит `LISTEN portal_changes` и переиздаёт имена ресурсов
своим подписчикам: запись на ноде A обновляет панель, открытую на ноде B.
Payload — те же имена и время, без данных. После переподключения listener
присылает полное перечитывание всех ресурсов, включая `cluster` и `nodes`.

## Идемпотентность изменяющих запросов

`POST`, `PUT`, `PATCH` и `DELETE` могут нести заголовок
`Idempotency-Key: <1..255 байт>`. Ключ — явный контракт клиента: без него
повтор неидемпотентного запроса остаётся повтором.

| Ситуация | Ответ |
| --- | --- |
| Тот же ключ, тот же метод, путь, query и тело | сохранённый ответ, `Idempotency-Replayed: true`; обработчик не выполняется |
| Тот же ключ, другое тело или путь | 422 `idempotency.key_reused` |
| Тот же ключ, первый запрос ещё выполняется | 409 `idempotency.in_progress` и `Retry-After: 1` |
| Ключ старше 24 часов | строка удаляется, запрос выполняется как новый |
| `GET` или запрос без ключа | middleware не вмешивается |

Ключ привязан к учётной записи: два пользователя могут выбрать одинаковую
строку. Тело больше 1 MiB и ответ больше 1 MiB проходят без сохранения:
middleware не держит в памяти загрузку базы. Если таблица ключей недоступна,
запрос выполняется обычным путём без повтора; отказ БД уже виден в `/readyz`.

## Группы эндпоинтов

Роли в таблицах: `admin`, `operator`, `user` — роли панели; «владелец» — учётка,
к которой привязан пир; «публичный» — без сессии; «любая» — любая роль с
сессией. Везде, где объект не принадлежит вызывающему и роль не даёт доступа,
ответ 404: наличие чужого объекта не раскрывается.

### Система

| Метод | Путь | Роли | Что делает |
| --- | --- | --- | --- |
| GET | `/healthz` | публичный | процесс жив, база не проверяется |
| GET | `/readyz` | публичный | PostgreSQL и схема не ниже 19; иначе 503 |

`/readyz` отвечает телом `{"status":"ready","checks":{"db":"ok"}}` или ошибкой
`service.unavailable`. Причина отказа пишется в лог строкой
`readiness check failed`.

### Вход и сессии

| Метод | Путь | Роли |
| --- | --- | --- |
| GET | `/auth/providers` | публичный |
| POST | `/auth/oidc/authorize` | публичный |
| GET | `/auth/oidc/callback` | публичный |
| POST | `/auth/ldap/login` | публичный |
| GET, POST | `/auth/password/reset/{token}` | публичный |
| POST | `/auth/telegram/webapp` | публичный |
| POST | `/auth/telegram/link` | публичный (сессия или cookie челленджа) |
| DELETE | `/auth/telegram/link` | любая |
| POST | `/auth/logout` | любая |
| GET | `/auth/me` | любая |
| GET | `/auth/mfa` | любая |
| POST | `/auth/mfa/poll`, `/auth/mfa/totp/verify`, `/auth/mfa/totp/setup`, `/auth/mfa/totp/activate`, `/auth/mfa/recovery` | публичный с cookie челленджа |
| POST | `/auth/mfa/recovery/regenerate` | любая |

`GET /auth/me` возвращает пользователя, роль, срок сессии, состояние привязки
чата, `csrfToken` и флаг `setupRequired` для пустого портала. Поле
`telegram.managedBy` (`manual` или `idp`) говорит, кто владеет привязкой: при
`idp` клиент скрывает кнопки привязки и отвязки, а ручные запросы получают 409
`telegram.managed_by_idp`. Admin-список отдаёт `telegramLinkSource`
(`none`/`manual`/`idp`).

### Интерфейсы

| Метод | Путь | Роли |
| --- | --- | --- |
| GET | `/interfaces` | любая, список фильтруется |
| GET | `/interfaces/{id}` | admin, operator (свои или грант `can_view`) |
| POST | `/interfaces` | admin, operator |
| PATCH | `/interfaces/{id}` | admin, operator (свои) |
| DELETE | `/interfaces/{id}` | admin, operator (свои) |
| POST | `/interfaces/{id}/apply` | admin, operator (свои) |
| GET | `/interfaces/{id}/ownership` | admin |
| GET | `/interfaces/{id}/status` | admin, operator (свои или грант `can_view`) |
| GET | `/interfaces/{id}/config` | admin, operator (свои) |
| POST | `/interfaces/import/preview` | admin, operator |
| POST | `/interfaces/import` | admin, operator |

Каждый интерфейс в ответе несёт объект `access` (схема `InterfaceAccess`):
`owned`, `canView`, `canTogglePeers`, `canCreatePeers`. У `admin` все уровни
включены, `owned` означает фактического владельца; у `operator` уровни приходят
из гранта на чужой интерфейс. `view` читает интерфейс, его пиры и статистику;
`toggle` переключает любые пиры; `create` добавляет новых пиров, принадлежащих
оператору. Ни один уровень не даёт прав на изменение интерфейса, удаление
пиров, ротацию ключей или серверный конфиг: эти операции по-прежнему требуют
владельца или `admin`.

```json
{
  "owned": false,
  "canView": true,
  "canTogglePeers": true,
  "canCreatePeers": false
}
```

Удаление останавливает интерфейс и удаляет пиров; отказ остановки — 409
`interface.stop_failed` с сохранением записи. Конфиг сервера содержит приватный
ключ интерфейса. Поле `dns` интерфейса попадает строкой `DNS` в каждый клиентский
конфиг; пустой массив означает отсутствие строки.

`endpointHost` — хост, по которому клиенты подключаются к интерфейсу: домен,
IPv4 или IPv6 без схемы, пути и порта. Пустое значение означает
`PORTAL_ENDPOINT_HOST`; смена только этого поля не перезапускает интерфейс.
Поле `dns` принимает до 8 адресов IPv4/IPv6; смена только `dns` тоже не
перезапускает интерфейс.

`vipAddress` — shortcut адреса группы data VIP: один IPv4-адрес без маски и
порта. Пустое значение означает общий `PORTAL_HA_VIP_DATA` узла. Если адрес уже
принадлежит группе, интерфейс входит в неё (проверяются права на всех членов);
новый адрес создаёт группу из одного интерфейса с пустым uplink, который
добирается из наблюдения агента. Адрес группы не может совпадать с default
узла (409 `data_vip.address_reserved`), пересекать tunnel-подсети членов
(409 `data_vip.tunnel_overlap`) или принадлежать другой группе
(409 `data_vip.address_conflict`). `vipGroupId` — явная форма того же выбора:
оба поля допустимы только когда называют одну группу. IPv6 data VIP пока не
поддерживается агентом. В HA-режиме адрес дублируется в
`interface_leases.vip_address` и попадает в `ClusterLease.vipAddress`; смена
только VIP не перезапускает демон. Формат и правила групп — ниже.

`cluster` — HA-размещение и runtime, который опубликовал владелец лизы:
`ownerNodeId`, `backupNodeId`, `leaseState`, `epoch`, `vipAddress`,
`observedState`, `running`, `pid`, `listenPort`, `peerCount`, `observedAt`,
`stale`, `staleReason`, `lastError`. Значения одинаковы на всех нодах: standby
читает наблюдение владельца, а не свой сохранённый статус. `stale=true`, когда
свежего наблюдения текущего `epoch` нет; runtime-поля тогда нулевые, причина —
в `staleReason`. В одиночном режиме поле отсутствует.

Импорт интерфейса принимает `config` (серверный `.conf`), `clientConfigs` и
необязательный `metadata`. Клиентские файлы сопоставляются по публичному ключу,
выведенному из приватного: из них переносятся `AllowedIPs` (split-tunnel
сохраняется), `PersistentKeepalive` и DNS для сверки. Манифест закрывает то, чего
в `.conf` нет: `dns` интерфейса и поля пиров `name`, `ownerUserId`, `expiresAt`,
`disabled`, `workSchedule`, `notes`. Пиры сопоставляются только по `publicKey`;
неизвестный или повторённый ключ — 422. Ключи, PSK, адреса и allowed IPs
манифест не меняет. `notes` не хранится (у пиров нет поля) и даёт
`import.metadata_unsupported`.

Ответ preview несёт `metadataPlan` с действием `create`/`skip`/`error` по
каждому пиру; `update` зарезервирован. Предупреждения блокируют запуск без
`acceptWarnings: true`. Коды импорта:

| Код | Смысл |
| --- | --- |
| `import.key_ignored` | ключ `.conf` не переносится (например, `Table`, `PostUp`) |
| `import.key_unsupported` | неизвестный ключ `.conf` |
| `import.allowed_ips_defaulted` | в клиентском файле нет `AllowedIPs`; остаётся full-tunnel |
| `import.invalid_value` | значение ключа `.conf` не разобрано (порт, MTU, keepalive, ключ); поле отброшено |
| `import.endpoint_ignored` | `Endpoint` выводится из интерфейса и не сохраняется |
| `import.keepalive_mismatch` | серверный и клиентский keepalive расходятся; используется клиентский |
| `import.allowed_ips_mismatch` | при привязке ключа к существующему пиру allowed IPs файла расходятся с сохранёнными; сохранённые остаются |
| `import.dns_not_set` | DNS есть в файле, но в манифесте нет `dns` |
| `import.dns_mismatch` | DNS файла расходится с `metadata.dns`; используется список интерфейса |
| `import.dns_invalid` | в DNS файла есть значения, не являющиеся IP-адресами |
| `import.metadata_key_unknown` | `publicKey` манифеста не найден среди файлов |
| `import.metadata_key_duplicate` | ключ повторён в манифесте |
| `import.metadata_owner_forbidden` | operator пытается назначить чужой аккаунт |
| `import.owner_unknown` | аккаунт владельца не найден или отключён; поле не применено |
| `import.metadata_invalid` | значение манифеста не прошло проверку |
| `import.metadata_unsupported` | поле манифеста не хранится (`notes`) |

### Группы data VIP

| Метод | Путь | Роли | Что делает |
| --- | --- | --- | --- |
| GET | `/data-vips` | admin; operator — группы, всеми членами которых владеет | список групп с составом и состоянием |
| POST | `/data-vips` | admin | создать группу: `{address, uplink, note?, interfaceIds[]}` |
| POST | `/data-vips/preflight` | admin | read-only проверка плана или существующей группы |
| GET | `/data-vips/{id}` | как список | одна группа |
| PATCH | `/data-vips/{id}` | admin | только `note`; `address`/`uplink` — 409 `data_vip.address_immutable` |
| DELETE | `/data-vips/{id}` | admin | распустить: члены возвращаются на default |
| PUT | `/data-vips/{id}/members` | admin или владелец всех членов до и после | заменить состав, минимум один член |
| POST | `/data-vips/{id}/collapse` | admin | оставить адрес на одном интерфейсе (подготовка отката) |
| POST | `/data-vips/{id}/failover` | admin | переезд группы; член группы >1 перенаправляет сюда же `/interfaces/{id}/failover` |
| POST | `/data-vips/{id}/retry` | admin | сбросить degraded и разрешить новую попытку |

Состояние группы: `healthy` (все члены active у одного узла), `activating`
(lease взят, адрес поднимается), `degraded` (член не активировался, адрес
снят), `split` (члены у разных узлов), `incomplete` (член выключен или desired
down), `standby` (владельца нет), `single` (HA выключен). Ошибки:
`data_vip.not_found`, `data_vip.address_conflict`, `data_vip.address_reserved`,
`data_vip.tunnel_overlap`, `data_vip.uplink_required`,
`data_vip.uplink_mismatch`, `data_vip.address_immutable`,
`data_vip.members_required`, `data_vip.members_split_owner`,
`data_vip.member_foreign_group`, `data_vip.group_incomplete`,
`data_vip.topology_mismatch`. Адрес и uplink после создания не меняются: смена —
новая группа и переезд членов.

### Группы размещения

| Метод | Путь | Роли | Что делает |
| --- | --- | --- | --- |
| GET | `/placement-groups` | admin; operator — группы, всеми членами которых владеет | список групп с составом и состоянием |
| POST | `/placement-groups` | admin; operator — если владеет всеми членами | создать группу: `{name, note?, interfaceIds[]}`, минимум два члена |
| POST | `/placement-groups/preflight` | admin; operator — если владеет всеми членами | read-only проверка плана или существующей группы |
| GET | `/placement-groups/{id}` | как список | одна группа |
| PATCH | `/placement-groups/{id}` | admin; operator — если владеет всеми членами | название и заметка |
| DELETE | `/placement-groups/{id}` | admin; operator — если владеет всеми членами | распустить: lease и адреса членов не меняются |
| PUT | `/placement-groups/{id}/members` | admin или владелец всех членов до и после | заменить состав, минимум два члена |
| POST | `/placement-groups/{id}/failover` | admin или владелец всех членов | переезд группы; член группы >1 перенаправляет сюда же `/interfaces/{id}/failover` |

Состояние группы: `healthy` (все члены active у одного узла), `activating`
(набор взят, адреса поднимаются), `degraded` (член не активировался),
`incomplete` (члены у разных узлов, член без владельца рядом с занятым или член
выключен/desired down: адреса всей группы не поднимаются), `standby`
(владельца нет), `single` (HA выключен). Ошибки: `placement_group.not_found`,
`placement_group.name_conflict`, `placement_group.member_foreign_group`,
`placement_group.member_not_owned`, `placement_group.operation_busy`,
`placement_group.incomplete`. Группа не создаёт общий адрес: члены сохраняют
свои data VIP, ограничение — только совместный lease.

### Пиры

| Метод | Путь | Роли |
| --- | --- | --- |
| GET | `/interfaces/{id}/peers` | admin, operator (свои или грант `can_view`) |
| POST | `/interfaces/{id}/peers` | admin, operator (свои или грант `can_create_peers`) |
| GET | `/peers` | любая, плоский список по видимым пирам |
| GET | `/peers/{id}` | admin, operator (свои интерфейсы или грант), владелец |
| PATCH | `/peers/{id}` | admin, operator (свои интерфейсы); владелец — только `enabled`; грант `can_toggle_peers` — только `enabled` |
| DELETE | `/peers/{id}` | admin, operator (свои) |
| GET | `/peers/{id}/config` | admin, владелец; подписанная ссылка без сессии |
| POST | `/peers/{id}/config-links` | admin, владелец |
| GET | `/peers/{id}/config/amnezia` | admin, владелец |
| POST | `/peers/import/preview` | admin, operator |
| POST | `/peers/import` | admin, operator |
| POST | `/peers/{id}/rotate-keys` | admin, владелец |

`GET /peers` — список, на котором работает роль `user` и Mini App: у `user`
список интерфейсов пуст. `POST /peers/{id}/config-links` отдаёт ссылку на
5 минут. Ротация с `confirmVia=telegram` отвечает 202 и ждёт решения владельца.

`ownerUserId` в `POST` задаёт владельца нового пира: admin выбирает любой
активный аккаунт, operator — только себя (иначе 403), роль `user` пиров не
создаёт. В `PATCH` поле принимает только admin; переназначение отменяет
ожидающие подтверждения прежнего владельца и сбрасывает выданный доступ, поэтому
следующее подключение спросит нового владельца, а ключи и конфиг не меняются.
Пир без владельца (импорт v2) получает владельца тем же `PATCH`. Ответы несут
`ownerUserId` (null — владельца нет) и `interfaceName`: у роли `user` список
интерфейсов пуст, и это единственный способ увидеть имя интерфейса.

`expiresAt` в `POST` и `PATCH` принимает RFC 3339; в `PATCH` отсутствие поля
сохраняет срок, пустая строка снимает его. Ответ всегда несёт вычисленный
`expired`: срок задан и уже прошёл. Истёкший пир остаётся в базе и списке, но
его ключ не попадает в работающий интерфейс. Планировщик портала раз в 30 секунд
переприменяет затронутые интерфейсы и пишет `peer.expired` один раз на переход;
продление снимает отметку и возвращает пира.

`workSchedule` в `POST` и `PATCH` — массив окон
`{days, start, end}`: дни 1–7 от понедельника, время `HH:MM` в поясе
`PORTAL_TIMEZONE`. В `PATCH` отсутствие поля сохраняет расписание, пустой
массив делает пира круглосуточным. Окно, у которого конец не позже начала,
идёт через полночь и относится ко дню начала. Пересекающиеся окна (в том числе
ночное окно Пн 20:00–08:00 и утреннее Вт 00:00–02:00), дни вне 1–7 и неверное
время — 422 `validation.failed` с полем `workSchedule[i]…`. Ответ всегда несёт
вычисленный `inSchedule`; пир вне окна остаётся в базе, списке и скачивании
`.conf`, но его ключ не попадает в интерфейс. Вход и выход из окна не пишутся
в аудит: переход виден в логе портала и в статусе интерфейса, а `peer.updated`
с полем `work_schedule`
фиксирует только изменение самого расписания.

### Подтверждение подключений

| Метод | Путь | Роли |
| --- | --- | --- |
| GET | `/telegram/status` | любая |
| POST | `/peers/{id}/approval/request` | admin, владелец |
| POST | `/peers/{id}/approval` | admin, владелец |

`GET /telegram/status` отвечает `available` и причиной `not_configured`,
`heartbeat_stale` или `web`. `reason=web` — состояние режима
(`PORTAL_APPROVAL_MODE=web`), а не отказ: доставки в чат в нём нет, решение
принимается в панели. Устаревший heartbeat — состояние экрана, а не отказ:
`POST /peers/{id}/approval/request` создаёт и сохраняет запрос, и approver
отправит его, когда поднимется. Отказ 503 `telegram.unavailable` остаётся только
для владельца без привязанного чата. Решение через API применяется и без
активного запроса: панель и Mini App — резервные каналы, когда бот недоступен.
Источник решения (`ui`, `webapp`, `telegram`) фиксируется в аудите.

Аренда после подтверждения скользящая: `PORTAL_APPROVAL_GRANT_TTL` (30 минут)
отсчитывается от последнего handshake, а не от решения. Пир в ответе несёт
`online` и `lastHandshakeAt`: индикатор считается по
`PORTAL_STATS_SESSION_TIMEOUT` и не совпадает с арендой. Поле
`approval.request` заполнено активным запросом, пока он ждёт ответа, и `null`
после истечения или решения.

### Файервол

Все операции — `admin`.

| Метод | Путь |
| --- | --- |
| GET | `/firewall/status` |
| POST | `/firewall/reload` |
| GET, POST | `/firewall/zones` |
| GET, PATCH, DELETE | `/firewall/zones/{id}` |
| GET, POST | `/firewall/rules` |
| PATCH, DELETE | `/firewall/rules/{id}` |
| GET, POST | `/firewall/nat` |
| DELETE | `/firewall/nat/{id}` |

В режиме `config` записи отвечают 409 `firewall.mode_read_only`, объекты из файла
— 409 `firewall.rule_read_only`. Переприменение с ошибкой оставляет прежний
набор активным.

### Учётные записи

Все операции — `admin`.

| Метод | Путь | Право записи |
| --- | --- | --- |
| GET | `/admin/idp/capabilities` | — |
| GET | `/admin/users` | — |
| POST | `/admin/users` | `PORTAL_IDP_CAN_CREATE` |
| PATCH | `/admin/users/{id}` | отключение и фактор — без права; роль — `PORTAL_IDP_CAN_MANAGE_GROUPS` |
| DELETE | `/admin/users/{id}` | `PORTAL_IDP_CAN_DELETE` |
| PUT | `/admin/users/{id}/role` | `PORTAL_IDP_CAN_MANAGE_GROUPS` |
| POST | `/admin/users/{id}/password/reset` | `PORTAL_IDP_CAN_RESET_PASSWORD` |
| POST, DELETE | `/admin/users/{id}/telegram` | — |
| POST | `/admin/users/{id}/mfa/disable` | — |
| POST | `/admin/users/{id}/mfa/unlock` | — |
| POST | `/admin/users/{id}/mfa/recovery/regenerate` | — |
| GET | `/admin/interfaces/{id}/grants` | — |
| PUT, DELETE | `/admin/interfaces/{id}/grants/{userId}` | — |

Гранты интерфейса (`PUT`) принимают `canView`, `canTogglePeers`,
`canCreatePeers`; `canView` подразумевается и хранится включённым, если включён
любой другой уровень. Получатель — только активный аккаунт роли `operator`:
другая роль или отключённый аккаунт отвечают 422 с полем `userId`. Гранты
локальны для портала и не переносятся в IdP. Изменение пишется в аудит событием
`user.interface_grant_changed` с интерфейсом и флагами.

Объекты грантов:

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

`InterfaceGrantList` — `{"items": [...]}`: все операторы узла плюс аккаунты,
у которых остался грант (например, после смены роли). Оператор без гранта
приходит с тремя уровнями `false`. `InterfaceGrantUpdate` — те же три поля
`canView`, `canTogglePeers`, `canCreatePeers`, все обязательны. `DELETE`
идемпотентен: отсутствующего гранта отвечает 204. Ошибки: 404
`interface.not_found` или `user.not_found`, 422 `validation.failed` с
`details.violations[].field = "userId"`.

Матрица грантов (владелец интерфейса и `admin` сохраняют полный контроль):

| Действие | `view` | `toggle` | `create` |
| --- | --- | --- | --- |
| Читать интерфейс, его пиры и статистику | да | да | да |
| `PATCH /peers/{id}` чужого пира | 403 | только `enabled` | 403 |
| Создать пир на интерфейсе | 403 | 403 | да, владелец — оператор |
| Удалить или ротировать чужой пир | 404 | 404 | 404 |
| Изменить, удалить, применить интерфейс, серверный конфиг, импорт | 404 | 404 | 404 |
| Подтверждение подключения, конфиг и config-link чужого пира | 404 | 404 | 404 |
| `GET /stats/summary` | 403 | 403 | 403 |

`GET /admin/idp/capabilities` возвращает флаги `canCreate`, `canResetPassword`,
`canManageGroups`, `canDelete`, `resetLink` и `accountUrl`. Панель показывает
только разрешённые действия. Операция без права отвечает 403
`idp.write_disabled`, кроме удаления: там 409.

### Статистика

| Метод | Путь | Роли |
| --- | --- | --- |
| GET | `/stats/summary` | admin |
| GET | `/stats/series` | admin, operator, user |
| GET | `/stats/peers` | admin, operator, user |
| GET | `/stats/interfaces` | admin, operator; `user` получает пустой список |
| GET | `/interfaces/{id}/traffic` | admin, operator (свои или грант `can_view`) |
| GET | `/interfaces/{id}/traffic/series` | admin, operator (свои или грант `can_view`) |
| GET | `/peers/{id}/traffic` | admin, operator (свои или грант), владелец |
| GET | `/peers/{id}/traffic/series` | admin, operator (свои или грант), владелец |
| GET | `/peers/{id}/sessions` | admin, operator (свои или грант), владелец |

Параметры периода: `period` = `24h`, `7d`, `30d`. Сортировка таблиц: `sort` =
`name`, `received`, `sent`; `order` = `asc`, `desc`. Порядок задаётся в SQL.
Чужой `interfaceId` даёт пустой результат, не 404.

### Аудит и состояние

| Метод | Путь | Роли |
| --- | --- | --- |
| GET | `/audit` | admin |
| GET | `/system/status` | admin |
| GET | `/cluster` | admin |
| GET | `/cluster/nodes/{id}` | admin |

`GET /cluster` отдаёт режим (`single` или `ha`), реестр узлов, проекцию ролей,
настроенные VIP, версию сборки и сводку владения (`ownership`): счётчики по
состояниям lease и список интерфейсов с owner, backup, epoch и сроком. В
одиночном режиме (`PORTAL_HA_ENABLED=false`) `mode=single`, массивы `nodes`,
`roles` и `ownership.leases` пустые, HA-переменные не обязательны.
`GET /cluster/nodes/{id}` добавляет `capabilities`, `interfaces` (runtime и
`stale` по каждому интерфейсу из наблюдения владельца) и `health`; неизвестный
узел в одиночном режиме отвечает 404 `cluster.node_not_found`. Оба ответа несут
`X-Portal-Node` — идентификатор ответившей ноды.

`GET /interfaces/{id}/ownership` (admin) отдаёт lease интерфейса: `ownerNodeId`,
`backupNodeId`, `epoch`, `state`, `leaseUntil`, `desiredState`, `observedState`
и массив `nodes` с состоянием по каждой ноде. В одиночном режиме `mode=single`,
владелец и срок — `null`, `state=single`. Интерфейс без строки lease в HA
называется `unbound`: его демоны не запускает ни одна нода.

`GET /audit` принимает `actor`, `action`, `resource`, `from`, `to`, `limit`,
`offset`; `from` включительно, `to` исключительно, оба RFC 3339. `total`
считает все совпадения, а не страницу. Чтение аудита не создаёт событий.

`GET /system/status` собирает `healthz`, `readyz`, число интерфейсов и пиров,
состояние файервола, heartbeat бота, версию схемы и контракта, трафик за всё
время.

### Мастер первого запуска

| Метод | Путь | Роли |
| --- | --- | --- |
| GET | `/setup` | admin |
| POST | `/setup/step` | admin |

Шаги: `admin`, `provider`, `interface`, `data`, `verify`. Шаг, который портал уже
видит выполненным, отвечает `done` с пометкой `detected`. После завершения
мастера шаги отвечают 409 `setup.completed`. Повтор шага идемпотентен.

### Каталог файлов

| Метод | Путь | Роли |
| --- | --- | --- |
| GET | `/system/artifacts` | admin, operator |
| POST | `/system/artifacts` | admin |
| GET | `/system/artifacts/{id}/download` | admin, operator |

Загрузка — `multipart/form-data`. Ожидаемый sha256 можно передать полем
`sha256`: при несовпадении ответ 422 `artifact.checksum_mismatch`. Имя файла —
только базовое имя; путь и `..` отклоняются. Повтор релиза — 409
`artifact.exists`.

### Импорт v2

| Метод | Путь | Роли |
| --- | --- | --- |
| POST | `/import/v2/preview` | admin |
| POST | `/import/v2/run` | admin |

Тело — `multipart/form-data` с частью `file` (база `.db`/`.sqlite`); у запуска
есть ещё поле `acceptWarnings`. Портал стримит файл во временный каталог с
правами `0600`, проверяет SQLite-магию и удаляет копию после ответа при любом
исходе. Имя файла и `Content-Type` не используются. Лимит —
`PORTAL_IMPORT_V2_MAX_BYTES` (64 МиБ по умолчанию): больше — 413
`import_v2.too_large`, не SQLite — 422 `import_v2.source_invalid`.

Запрос без тела — headless-путь: портал читает файл по
`PORTAL_IMPORT_V2_PATH`. Без тела и без пути — 503
`import_v2.source_unavailable`. Учётные записи не импортируются: интерфейсы и
пиры получают `owner_user_id = NULL` и видны только администраторам.
Предпросмотр ничего не пишет; запуск идёт одной транзакцией и идемпотентен.

## Заголовки ответов

| Заголовок | Где | Смысл |
| --- | --- | --- |
| `X-Request-ID` | все ответы | идентификатор запроса для логов и аудита |
| `X-Portal-Node` | все ответы в HA | id ноды, ответившей на запрос |
| `Idempotency-Replayed` | повтор с `Idempotency-Key` | ответ взят из сохранённого, обработчик не выполнялся |
| `Vary: Accept` | общие пути SPA и API | один URL отдаёт HTML или JSON |
| `Cache-Control: no-store` | `index.html` и API | ответы не кешируются |
| `Cache-Control: public, max-age=31536000, immutable` | `/assets/*` | файл с хешем в имени |
| `Content-Security-Policy` | все ответы | запрет всего, кроме собственных ресурсов; HTML дополнительно разрешает кадры Telegram |
| `X-Frame-Options: DENY` | JSON и ассеты | кроме HTML |
| `Strict-Transport-Security` | все ответы | год, включая поддомены |
