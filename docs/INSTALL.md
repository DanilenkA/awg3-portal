# Установка portalAWG3 из бандла

[English](en/INSTALL.md) · Русский

Руководство для администратора, у которого есть сервер, PostgreSQL, IdP и
TLS-терминатор. Портал ставится в этот контур. Прокси, IdP, PostgreSQL и
Docker-образ портал не поставляет: это зона администратора.

Проверенная комбинация: Ubuntu 24.04, ядро 6.x, nftables, PostgreSQL 18,
systemd. Другие версии не проверялись.

Это руководство описывает single-бандл: одна нода, без `portal-agent`,
keepalived, VIP и HA-inventory. Две ноды ставятся из отдельного
`portalawg3-<версия>-ha-bundle.tar.gz` по [HA-INSTALL.md](HA-INSTALL.md); оба
бандла собираются из одного коммита и содержат одинаковые `portal`,
`approver` и `amneziawg-go`.

## Что лежит в бандле

Бандл собирается `make release` и лежит в `dist/portalawg3-<версия>-bundle.tar.gz`.
Внутри каталог `portalawg3-<версия>/`:

| Путь | Назначение | Куда ставить |
| --- | --- | --- |
| `bin/portal` | HTTP API и панель | `/usr/local/bin/portal` |
| `bin/approver` | Telegram-бот: профиль, подтверждения, коды | `/usr/local/bin/approver` |
| `bin/amneziawg-go` | userspace-демон AmneziaWG 3.1 | рядом с порталом |
| `frontend/` | собранный SPA | `/opt/portalawg3/frontend/` |
| `deploy/env.example` | переменные с комментариями | образец для `/etc/portalawg3/` |
| `deploy/portalawg3.service` | юнит портала | `/etc/systemd/system/` |
| `deploy/portalawg3-approver.service` | юнит бота | `/etc/systemd/system/` |
| `deploy/telegram-bot.yaml` | профиль бота | `/usr/local/deploy/telegram-bot.yaml` |
| `deploy/bot/avatar.png` | аватар бота | `/usr/local/deploy/bot/avatar.png` |
| `docs/` | эта документация | `/usr/local/share/portalawg3/docs/` или рядом с бандлом |
| `VERSION`, `LICENSE`, `README.md`, `CHANGELOG.md` | версия, лицензия, изменения | справочно |
| `BUNDLE.md`, `MANIFEST.json`, `SHA256SUMS` | описание, размеры, контрольные суммы | справочно |

Чего в бандле нет:

| Чего | Где взять |
| --- | --- |
| SQL-миграции | внутри бинаря портала, применяются через `PORTAL_DB_MIGRATE_ON_START` |
| `portal-agent`, keepalived, Angie-шаблоны, HA-inventory | HA-бандл `portalawg3-<версия>-ha-bundle.tar.gz` и [HA-INSTALL.md](HA-INSTALL.md) |
| Прокси, сертификат, IdP, PostgreSQL | инфраструктура администратора |
| Docker-образ | не входит в поставку: используется бандл и systemd |

## Требования

| Компонент | Требование |
| --- | --- |
| ОС | Linux x86_64, systemd; проверено на Ubuntu 24.04 |
| Ядро и файервол | 6.x, nftables; режима `iptables` нет |
| TUN | `/dev/net/tun` доступен процессу портала |
| PostgreSQL | 18; базу, роль и права создаёт администратор |
| Пользователь | `portalawg3` без login-shell |
| Сеть | портал слушает локальный адрес; снаружи только через TLS-терминатор |
| Внешний адрес | публичный HTTPS с валидным сертификатом: без него не работает Mini App |
| Диск | база, каталог артефактов (файл до 256 MiB по умолчанию) и дампы |

Юнит портала даёт `CAP_NET_ADMIN` и `CAP_NET_RAW`: этого хватает для nftables и
UAPI. Если с этим юнитом интерфейс не поднимается, портал запускают от root:
это обходной путь, а не рекомендуемая настройка. Причины ищите в
`journalctl -u portalawg3`; как временная мера помогает drop-in:

```bash
sudo systemctl edit portalawg3
```

```text
[Service]
User=root
Group=root
AmbientCapabilities=
CapabilityBoundingSet=
```

```bash
sudo systemctl restart portalawg3
```

## Каталоги (FHS)

| Путь | Владелец | Режим | Что |
| --- | --- | --- | --- |
| `/usr/local/bin/` | root | 0755 | симлинки `portal`, `approver`, `amneziawg-go` |
| `/opt/portalawg3/releases/<версия>/bin/` | root | 0755 | бинари по версиям |
| `/usr/local/deploy/` | root | 0755 | `telegram-bot.yaml`, `bot/avatar.png` |
| `/etc/portalawg3/` | root:portalawg3 | 0750 | `portal.env`, `approver.env`, `secret.key`, `db.dsn`, `telegram.token` |
| `/var/lib/portalawg3/` | portalawg3 | 0700 | состояние юнита, каталог артефактов |
| `/var/lib/portalawg3/artifacts/` | portalawg3 | 0700 | установщики из каталога файлов |
| `/run/portalawg3/wg/` | portalawg3 | 0750 | UAPI-сокеты демонов, создаёт портал |
| `/opt/portalawg3/frontend/` | root | 0755 | собранный SPA |

`RuntimeDirectory=portalawg3` в юните создаёт `/run/portalawg3` при старте.
`RuntimeDirectoryPreserve=yes` оставляет каталог при остановке портала: в нём
живёт сокет `portal-agent` и маркеры keepalived. Каталог исчезает только при
перезагрузке. `StateDirectory=portalawg3` создаёт `/var/lib/portalawg3`.

## Шаг 1. Проверить бандл

```bash
tar -xzf portalawg3-v1.6.1-bundle.tar.gz
cd portalawg3-v1.6.1
sha256sum -c SHA256SUMS
bin/portal -version
```

`bin/portal -version` печатает версию, коммит и дату сборки; они должны
совпадать с `BUNDLE.md`. Если рядом с архивом лежат `SHA256SUMS.sig` и
`release-key.asc`, проверьте подпись:

```bash
gpg --import release-key.asc
gpg --verify SHA256SUMS.sig SHA256SUMS
sha256sum -c SHA256SUMS
```

## Шаг 2. Пользователь и каталоги

```bash
sudo useradd --system --home /var/lib/portalawg3 --shell /usr/sbin/nologin portalawg3
sudo install -d -m 0750 -o root -g portalawg3 /etc/portalawg3
sudo install -d -m 0755 -o root -g root /usr/local/deploy
sudo install -d -m 0755 -o root -g root /opt/portalawg3/releases /opt/portalawg3/frontend
sudo install -d -m 0700 -o portalawg3 -g portalawg3 /var/lib/portalawg3
```

Группа `portalawg3` на `/etc/portalawg3` нужна не для чтения секретов (они
`0600` у сервисного пользователя), а для прохода по каталогу: без бита группы
сервис не может даже `stat` файл и падает на старте с `permission denied`.

## Шаг 3. PostgreSQL

```bash
sudo -u postgres psql <<'SQL'
CREATE ROLE portalawg3 LOGIN PASSWORD 'CHANGE_ME';
CREATE DATABASE portalawg3 OWNER portalawg3;
SQL
```

Пароль тот же, что в DSN на шаге 4. Портал создаёт таблицы миграциями;
отдельная схема и права на другие базы не нужны.

## Шаг 4. Секреты

```bash
sudo sh -c 'openssl rand -base64 32 > /etc/portalawg3/secret.key'
sudo sh -c 'printf "%s\n" "postgres://portalawg3:CHANGE_ME@127.0.0.1:5432/portalawg3?sslmode=disable" > /etc/portalawg3/db.dsn'
sudo sh -c 'printf "%s\n" "123456789:CHANGE_ME" > /etc/portalawg3/telegram.token'
sudo chown portalawg3:portalawg3 /etc/portalawg3/secret.key /etc/portalawg3/db.dsn /etc/portalawg3/telegram.token
sudo chmod 0600 /etc/portalawg3/secret.key /etc/portalawg3/db.dsn /etc/portalawg3/telegram.token
```

Портал и approver читают эти файлы сами и падают при старте, если режим
отличается от `0600` (биты группы и остальных должны быть нулевыми). Владелец
файлов — пользователь сервиса.

`secret.key` шифрует приватные ключи пиров в базе: потеря ключа делает
сохранённые ключи нечитаемыми. Копию храните рядом с дампом базы.

Токен бота нужен только при включённом Telegram: проверка `initData` Mini App,
подтверждения и доставка кодов. Без токена строку можно не создавать.

## Шаг 5. Переменные окружения

Файл `/etc/portalawg3/portal.env` (владелец root, `0600`). Минимум:

| Переменная | Пример | Смысл |
| --- | --- | --- |
| `PORTAL_HTTP_ADDR` | `127.0.0.1:8080` | адрес API |
| `PORTAL_METRICS_ADDR` | `127.0.0.1:9090` | loopback-адрес скрейпа `/metrics`; пусто — listener выключен |
| `PORTAL_DB_DSN_FILE` | `/etc/portalawg3/db.dsn` | DSN из файла |
| `PORTAL_SECRET_KEY_FILE` | `/etc/portalawg3/secret.key` | мастер-ключ |
| `PORTAL_PUBLIC_URL` | `https://vpn.example.com` | внешний адрес: ссылки на конфиги и страницу сброса |
| `PORTAL_ENDPOINT_HOST` | `vpn.example.com` | хост по умолчанию в конфигах пиров; поле «Сервер» интерфейса его переопределяет |
| `PORTAL_AUTH_MODE` | `ldap` | `ldap`, `oidc`, `mixed`, `dev`, `disabled` |
| `PORTAL_AUTH_MFA_MODE` | `on` | `auto` доверяет второму фактору OIDC, `off` только как break-glass |
| `PORTAL_SPA_DIR` | `/opt/portalawg3/frontend` | каталог SPA; пусто — только API |

```bash
sudo cp deploy/env.example /etc/portalawg3/portal.env
sudoedit /etc/portalawg3/portal.env
sudo chown root:root /etc/portalawg3/portal.env
sudo chmod 0600 /etc/portalawg3/portal.env
```

Файл `/etc/portalawg3/approver.env` (тоже `0600`) содержит только то, что нужно
боту:

```text
PORTAL_DB_DSN_FILE=/etc/portalawg3/db.dsn
PORTAL_TELEGRAM_BOT_TOKEN_FILE=/etc/portalawg3/telegram.token
PORTAL_TELEGRAM_WEBAPP_URL=https://vpn.example.com/tma
PORTAL_PUBLIC_URL=https://vpn.example.com
PORTAL_APPROVAL_GRANT_TTL=30m
PORTAL_TELEGRAM_PROFILE=/usr/local/deploy/telegram-bot.yaml
PORTAL_TELEGRAM_LINK_SOURCE=manual
```

`PORTAL_TELEGRAM_PROFILE` можно не задавать: approver ищет
`telegram-bot.yaml` в `../deploy`, `./deploy` и `../share/portalawg3/deploy`
относительно своего бинаря, поэтому раскладка `/usr/local/bin/approver` +
`/usr/local/deploy/telegram-bot.yaml` находится сама.

`PORTAL_TELEGRAM_WEBAPP_URL` и `PORTAL_PUBLIC_URL` должны совпадать в обоих
файлах. Из первого бот берёт кнопку кабинета, из второго — ссылки на панель в
сообщениях. `PORTAL_TELEGRAM_LINK_SOURCE` в `approver.env` должен совпадать с
`portal.env`: в режиме `idp` бот не привязывает чаты и отвечает на `/start <код>`,
что Telegram ID назначает администратор AD DS.

### Полный справочник переменных

Значения по умолчанию — те, что применяются при пустом значении. Группы те же,
что в `deploy/env.example`; секреты в примере показаны в форме `_FILE`.

Общие:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_HTTP_ADDR` | `127.0.0.1:8080` | адрес HTTP-сервера, формат `host:port` |
| `PORTAL_METRICS_ADDR` | `127.0.0.1:9090` | отдельный listener `/metrics`; только loopback, пусто — выключен |
| `PORTAL_TRUSTED_PROXIES` | пусто | CIDR-адреса обратного прокси (cloudflared, Angie, NLB) через запятую или пробел; только от них портал читает `CF-Connecting-IP`, `X-Real-IP` и `X-Forwarded-For`; пусто — адрес соединения |
| `PORTAL_LOG_LEVEL` | `info` | `debug`, `info`, `warn`, `error` |
| `PORTAL_SHUTDOWN_TIMEOUT` | `15s` | ожидание graceful shutdown |
| `PORTAL_TIMEZONE` | системный пояс | IANA-пояс для расписаний пиров и пожеланий бота; пусто — пояс хоста |
| `PORTAL_SPA_DIR` | пусто | каталог собранного SPA с `index.html` в корне; пусто — только API |

PostgreSQL:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_DB_DSN` | нет | строка подключения; взаимоисключима с `PORTAL_DB_DSN_FILE` |
| `PORTAL_DB_DSN_FILE` | нет | файл `0600` с DSN |
| `PORTAL_DB_MAX_OPEN_CONNS` | `10` | пул: открытые соединения |
| `PORTAL_DB_MAX_IDLE_CONNS` | `5` | пул: простаивающие соединения, не больше открытых |
| `PORTAL_DB_CONN_MAX_LIFETIME` | `30m` | время жизни соединения |
| `PORTAL_DB_MIGRATE_ON_START` | `false` | применять миграции при старте |

Секреты:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_SECRET_KEY` | нет | мастер-ключ, base64 из 32 байт; взаимоисключим с `_FILE` |
| `PORTAL_SECRET_KEY_FILE` | нет | файл `0600` с мастер-ключом |

HA (значения нужны только при `PORTAL_HA_ENABLED=true`; в одиночном режиме
ни одно из них не обязательно):

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_HA_ENABLED` | `false` | включает HA-профиль и проверки старта |
| `PORTAL_NODE_ID` | нет | стабильный идентификатор узла, не `local` |
| `PORTAL_HA_PEERS` | нет | другие узлы через запятую; себя включать нельзя |
| `PORTAL_HA_LEASE_TTL` | `30s` | срок аренды без продления |
| `PORTAL_HA_RENEW_INTERVAL` | `10s` | период продления, короче TTL |
| `PORTAL_HA_STATUS_STALE_AFTER` | `30s` | возраст опубликованного runtime, после которого статус становится `stale`; больше `PORTAL_HA_RENEW_INTERVAL` |
| `PORTAL_HA_DRAIN_DELAY` | `15s` | задержка draining |
| `PORTAL_SCHEMA_MAX` | максимум бинаря (`32`) | потолок схемы, не выше встроенного в бинарь |
| `PORTAL_HA_AGENT_SOCKET` | `/run/portalawg3/agent.sock` | сокет `portal-agent`; проверяется на старте |
| `PORTAL_WEB_INGRESS` | `vip` | как клиенты входят в панель: `vip`, `nlb`, `cloudflared` или `loopback` |
| `PORTAL_HA_VIP_WEB` | нет | адрес web-входа: обязателен в `vip`, необязательная подсказка (адрес NLB) в `nlb`, должен быть пуст в `cloudflared`/`loopback`; портал его не программирует |
| `PORTAL_HA_VIP_DATA` | нет | внутренний VIP data plane |

Для production HA PostgreSQL обязателен: Patroni + etcd + HAProxy writer (или
managed HA-кластер). Один PostgreSQL — только тестовый контур. PgBouncer не
поддерживается: transaction pooling ломает `LISTEN` и session advisory locks.

AmneziaWG:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_AWG_BINARY` | файл рядом с порталом | путь к `amneziawg-go` |
| `PORTAL_AWG_SOCKET_DIR` | `/run/portalawg3/wg` | каталог UAPI-сокетов, абсолютный путь |
| `PORTAL_AWG_START_TIMEOUT` | `10s` | ожидание запуска демона |
| `PORTAL_AWG_STOP_TIMEOUT` | `5s` | ожидание остановки демона |
| `PORTAL_ENDPOINT_HOST` | пусто | хост по умолчанию в конфигах пиров; интерфейс может переопределить. Только домен, IPv4 или IPv6 без схемы, пути и порта: порт берётся из порта интерфейса |

Файервол:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_FIREWALL_MODE` | `ui` | `ui`, `config`, `hybrid` |
| `PORTAL_FIREWALL_CONFIG` | пусто | YAML-файл правил для режимов `config` и `hybrid` |
| `PORTAL_FIREWALL_ZONE` | `clients` | зона по умолчанию для правил из файла |
| `PORTAL_FIREWALL_ALLOW` | пусто | список CIDR через запятую вместо файла; взаимоисключим с `PORTAL_FIREWALL_CONFIG` |

Статистика:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_STATS_INTERVAL` | `30s` | период съёма счётчиков; `0` выключает сэмплер |
| `PORTAL_STATS_SESSION_TIMEOUT` | `3m` | простой handshake, после которого сессия закрывается |
| `PORTAL_STATS_RETENTION_DAYS` | `30` | сколько суток агрегатов хранить, 1–3650 |

История и аудит:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_AUDIT_RETENTION` | `365` | сколько суток хранить журнал аудита, 1–3650 |
| `PORTAL_APPROVAL_RETENTION` | `180` | сколько суток хранить решённые, истёкшие и отменённые заявки подтверждений, 1–3650; ожидающие заявки не удаляются |

Обе очистки выполняет тот же ежечасный проход, что и статистику: он запускается
при старте и повторяется каждый час, числа удалённых строк попадают в строку
`maintenance finished`.

Каталог файлов и импорт:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_ARTIFACTS_DIR` | `data/artifacts` | каталог установщиков; для службы задайте абсолютный путь |
| `PORTAL_ARTIFACTS_MAX_BYTES` | `268435456` | лимит одной загрузки, 1–2147483648 |
| `PORTAL_IMPORT_V2_PATH` | пусто | абсолютный путь к копии sqlite-базы awg-portal 2.x для headless-импорта; пусто — импорт доступен только загрузкой файла из панели |
| `PORTAL_IMPORT_V2_MAX_BYTES` | `67108864` | лимит загружаемой базы импорта, байт; больше — 413 `import_v2.too_large` |

Вход и подтверждения:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_AUTH_MODE` | `disabled` | `disabled`, `dev`, `oidc`, `ldap`, `mixed` |
| `PORTAL_AUTH_DEV_USER` | пусто | логин для режима `dev`, обязателен в нём |
| `PORTAL_AUTH_SESSION_TTL` | `12h` | время жизни сессии |
| `PORTAL_AUTH_SECURE_COOKIES` | `true` | флаг `Secure` на cookie |
| `PORTAL_AUTH_REDIRECT_URL` | `/` | куда вернуть браузер после OIDC |
| `PORTAL_AUTH_COOKIE_NAME` | `portalawg3_session` | имя cookie сессии |
| `PORTAL_AUTH_MFA_MODE` | `on` | `on`, `auto` или `off`; `auto` доверяет второму фактору OIDC по claim, `off` снимает второй фактор со всех |
| `PORTAL_PUBLIC_URL` | пусто | внешний HTTPS-адрес: подписанные ссылки и страница сброса |
| `PORTAL_APPROVAL_MODE` | `off` | `off`, `telegram` или `web`; `web` подтверждает в панели без бота и без привязки Telegram |
| `PORTAL_APPROVAL_REQUEST_TTL` | `5m` | время жизни запроса подтверждения |
| `PORTAL_APPROVAL_GRANT_TTL` | `30m` | скользящее окно аренды после последнего handshake пира |
| `PORTAL_APPROVAL_POLL_INTERVAL` | `10s` | период прохода подтверждений: аренда, закрытие запросов, новые запросы по handshake |
| `PORTAL_ROTATION_REQUEST_TTL` | `5m` | время жизни запроса ротации ключей |
| `PORTAL_ROTATION_RATE_PER_HOUR` | `5` | предел ротаций на пир в час |
| `PORTAL_IDP_ACCOUNT_URL` | пусто | страница смены пароля у OIDC-провайдера |
| `PORTAL_OIDC_TRUSTED_ACR` | пусто | значения `acr`, доказывающие второй фактор; только для `PORTAL_AUTH_MFA_MODE=auto` |
| `PORTAL_OIDC_TRUSTED_AMR` | пусто | значения `amr` через запятую; только для `PORTAL_AUTH_MFA_MODE=auto` |

`auto` требует OIDC-провайдера и хотя бы один непустой список доверия, иначе
портал не стартует. Подробности сравнения claim и fail-closed — в
[IDP.md](IDP.md), раздел «Второй фактор у провайдера».

Запись в IdP:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_IDP_WRITE` | `false` | мастер-флаг записи в каталог |
| `PORTAL_IDP_CAN_CREATE` | `false` | создание учёток из панели |
| `PORTAL_IDP_CAN_RESET_PASSWORD` | `false` | сброс пароля |
| `PORTAL_IDP_CAN_MANAGE_GROUPS` | `false` | перевод между ролевыми группами |
| `PORTAL_IDP_CAN_DELETE` | `false` | удаление учёток |

LDAP:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_LDAP_URL` | пусто | `ldaps://`, `ldap://`; пусто отключает провайдер |
| `PORTAL_LDAP_BIND_DN` | пусто | сервисная учётка для bind и поиска |
| `PORTAL_LDAP_BIND_PASSWORD` | пусто | пароль сервисной учётки; есть вариант `PORTAL_LDAP_BIND_PASSWORD_FILE` |
| `PORTAL_LDAP_BASE_DN` | пусто | база поиска |
| `PORTAL_LDAP_USER_BASE_DN` | равно `BASE_DN` | родитель учётки, которую создаёт портал |
| `PORTAL_LDAP_USER_FILTER` | нет | фильтр поиска с одним `%s`, обязателен |
| `PORTAL_LDAP_LOGIN_ATTRIBUTE` | `uid` | атрибут логина |
| `PORTAL_LDAP_NAME_ATTRIBUTE` | `cn` | атрибут имени |
| `PORTAL_LDAP_EMAIL_ATTRIBUTE` | `mail` | атрибут почты |
| `PORTAL_LDAP_GROUP_ATTRIBUTE` | `memberOf` | атрибут групп для чтения роли |
| `PORTAL_LDAP_GROUP_MODE` | `attribute` | `attribute` или `memberOf` для записи роли |
| `PORTAL_LDAP_GROUP_BASE_DN` | равно `BASE_DN` | где лежат группы в режиме `memberOf` |
| `PORTAL_LDAP_ADMIN_GROUPS` | `awg3porta_admin` | группа роли `admin` |
| `PORTAL_LDAP_OPERATOR_GROUPS` | `awg3porta_operators` | группа роли `operator` |
| `PORTAL_LDAP_USER_GROUPS` | `awg3porta_users` | группа роли `user` |
| `PORTAL_LDAP_ADMIN_SUBJECTS` | пусто | DN-исключения для `admin`; для LDAP непригодно, см. `IDP.md` |
| `PORTAL_LDAP_OPERATOR_SUBJECTS` | пусто | то же для `operator` |
| `PORTAL_LDAP_START_TLS` | `false` | StartTLS на `ldap://` |
| `PORTAL_LDAP_ALLOW_PLAINTEXT` | `false` | разрешить открытый LDAP |
| `PORTAL_LDAP_TELEGRAM_ATTRIBUTE` | пусто | атрибут chat ID для режима `PORTAL_TELEGRAM_LINK_SOURCE=idp`; для AD DS — `kc2tTelegramId` |

OIDC:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_OIDC_ISSUER` | пусто | issuer URL; пусто отключает провайдер |
| `PORTAL_OIDC_CLIENT_ID` | пусто | клиент панели |
| `PORTAL_OIDC_CLIENT_SECRET` | пусто | секрет клиента; есть вариант `PORTAL_OIDC_CLIENT_SECRET_FILE` |
| `PORTAL_OIDC_REDIRECT_URL` | пусто | точный redirect URI, зарегистрированный в IdP |
| `PORTAL_OIDC_GROUPS_CLAIM` | `groups` | claim с группами |
| `PORTAL_OIDC_SCOPES` | `openid`, `profile`, `email` | список scope через запятую |
| `PORTAL_OIDC_ADMIN_GROUPS` | пусто | группы роли `admin` |
| `PORTAL_OIDC_OPERATOR_GROUPS` | пусто | группы роли `operator` |
| `PORTAL_OIDC_ADMIN_SUBJECTS` | пусто | `sub`-исключения для `admin` |
| `PORTAL_OIDC_OPERATOR_SUBJECTS` | пусто | `sub`-исключения для `operator` |
| `PORTAL_OIDC_INSECURE_HTTP` | `false` | разрешить issuer по `http` |
| `PORTAL_OIDC_TELEGRAM_CLAIM` | `kc2tTelegramId` | claim с chat ID для режима `PORTAL_TELEGRAM_LINK_SOURCE=idp` |

Keycloak Admin API:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_KEYCLOAK_ADMIN_URL` | пусто | базовый URL Keycloak; пусто отключает writer |
| `PORTAL_KEYCLOAK_REALM` | нет | realm записываемых учёток, обязателен с URL |
| `PORTAL_IDP_ADMIN_CLIENT_ID` | нет | сервисный клиент с ролями `realm-management` |
| `PORTAL_IDP_ADMIN_CLIENT_SECRET` | нет | секрет клиента; есть вариант `PORTAL_IDP_ADMIN_CLIENT_SECRET_FILE` |
| `PORTAL_KEYCLOAK_INSECURE_HTTP` | `false` | разрешить `http` (приватный тестовый realm) |

Telegram:

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_TELEGRAM_BOT_TOKEN` | пусто | токен бота; есть вариант `PORTAL_TELEGRAM_BOT_TOKEN_FILE` |
| `PORTAL_TELEGRAM_WEBAPP_URL` | пусто | адрес Mini App, только абсолютный `https://`; читает approver |
| `PORTAL_TELEGRAM_API_URL` | `https://api.telegram.org` | адрес Bot API; читают portal и approver |
| `PORTAL_TELEGRAM_PROFILE` | поиск рядом с бинарём | путь к `telegram-bot.yaml` |
| `PORTAL_TELEGRAM_LINK_SOURCE` | `manual` | кто владеет привязкой чата: `manual` (панель и бот) или `idp` (каталог, только чтение; ручные пути отвечают 409 `telegram.managed_by_idp`) |

Почта (зарезервировано, доставки нет):

| Переменная | По умолчанию | Смысл |
| --- | --- | --- |
| `PORTAL_SMTP_HOST` | пусто | без него остальные значения должны быть пустыми |
| `PORTAL_SMTP_PORT` | пусто | порт SMTP |
| `PORTAL_SMTP_USER` | пусто | пользователь SMTP |
| `PORTAL_SMTP_PASSWORD` | пусто | пароль; есть вариант `PORTAL_SMTP_PASSWORD_FILE` |
| `PORTAL_SMTP_FROM` | пусто | адрес отправителя |

`PORTAL_TELEGRAM_WEBAPP_URL` читает approver: из него бот берёт кнопку кабинета.
Портал этот адрес не читает.

## Шаг 6. Миграции

Схема поднимается до версии 32. Бандл не содержит SQL-файлов: их применяет
сам портал.

```bash
sudo sed -i 's/^PORTAL_DB_MIGRATE_ON_START=.*/PORTAL_DB_MIGRATE_ON_START=true/' \
  /etc/portalawg3/portal.env
DSN="$(sudo cat /etc/portalawg3/db.dsn)"
```

Переменная `DSN` живёт в оболочке администратора до выхода из сессии.

После первого успешного старта верните `false`: обновления применяют миграции
отдельным шагом ([UPGRADE.md](UPGRADE.md)). Если нужен ручной контроль,
миграции применяет `goose` из репозитория:

```bash
goose -dir migrations postgres "$DSN" status
goose -dir migrations postgres "$DSN" up
```

Проверка версии:

```bash
psql "$DSN" -Atc "select max(version_id) from goose_db_version"
```

Ожидается `32`.

Группы Data VIP и группы размещения (1.4.0) создаются в панели, без переменных
окружения. Пересечение этих групп разрешено: обе группы объединяются в один
lease-unit, и все их интерфейсы обслуживает одна нода. Диалоги показывают
предупреждение об объединении до preflight и submit; запрета нет, но состав
выбирается с учётом объединения.

## Шаг 7. Бинари и юниты

```bash
cd /tmp/portalawg3-v1.6.1
sudo install -d -m 0755 /opt/portalawg3/releases/v1.6.1/bin
sudo install -m 0755 bin/portal bin/approver bin/amneziawg-go /opt/portalawg3/releases/v1.6.1/bin/
sudo ln -sfn /opt/portalawg3/releases/v1.6.1/bin/portal /usr/local/bin/portal
sudo ln -sfn /opt/portalawg3/releases/v1.6.1/bin/approver /usr/local/bin/approver
sudo ln -sfn /opt/portalawg3/releases/v1.6.1/bin/amneziawg-go /usr/local/bin/amneziawg-go
sudo install -m 0644 deploy/telegram-bot.yaml /usr/local/deploy/telegram-bot.yaml
sudo install -D -m 0644 deploy/bot/avatar.png /usr/local/deploy/bot/avatar.png
```

Профиль и аватар должны лежать вместе: путь `bot/avatar.png` в профиле считается
относительно самого профиля.

Юниты:

```bash
sudo install -m 0644 deploy/portalawg3.service /etc/systemd/system/portalawg3.service
sudo install -m 0644 deploy/portalawg3-approver.service /etc/systemd/system/portalawg3-approver.service
sudo systemctl daemon-reload
sudo systemctl enable portalawg3 portalawg3-approver
```

`bin/amneziawg-go` ищется рядом с порталом; симлинк в `/usr/local/bin` нужен для
ручного запуска. Демон собран с каталогом сокетов `/run/portalawg3/wg`; если
меняете `PORTAL_AWG_SOCKET_DIR`, пересоберите демон с тем же значением.

## Шаг 8. SPA

Собранный SPA лежит в бандле, Node на целевой машине не нужен:

```bash
cd /tmp/portalawg3-v1.6.1
sudo install -d -m 0755 /opt/portalawg3/frontend
sudo rm -rf /opt/portalawg3/frontend/*
sudo cp -a frontend/. /opt/portalawg3/frontend/
sudo find /opt/portalawg3/frontend -type d -exec chmod 0755 {} +
sudo find /opt/portalawg3/frontend -type f -exec chmod 0644 {} +
```

Раздачу выполняет портал при непустом `PORTAL_SPA_DIR`. Порядок разбора путей:

- всегда API: `/auth`, `/telegram`, `/admin`, `/system`, `/setup`, `/stats`,
  `/healthz`, `/readyz`, `/metrics`, `/events`, подписанная ссылка
  `/peers/{id}/config`, импорт `/interfaces/import` и `/peers/import`;
- по заголовку `Accept`: `/interfaces`, `/peers`, `/firewall`, `/users`,
  `/audit` — HTML при `Accept: text/html`, иначе JSON; ответ несёт
  `Vary: Accept`;
- остальное: `index.html`. Отсутствующий файл в `/assets/` отвечает 404 без
  подстановки HTML, иначе модуль закешировался бы на год как страница.

HTML-ответ получает `Content-Security-Policy` панели: `script-src 'self'`,
`connect-src 'self'`, `frame-ancestors 'none'`. Исключение — `/tma`: этому экрану
разрешено `frame-ancestors` для `web.telegram.org` и `*.telegram.org`, и только с
него снимается `X-Frame-Options`, иначе Mini App не открывается в iframe.
Тема оформления подключается файлом `/theme-init.js`: встроенный `<script>` не
прошёл бы через `script-src 'self'`.

Пустой `PORTAL_SPA_DIR` оставляет портал в режиме только-API: статику тогда
раздаёт прокси администратора по конфигурации из шага 10.

Сборка из исходников нужна только при работе с веткой:

```bash
cd frontend
npm ci
npm run build
```

Сборке нужен Node.js 24 или новее (`frontend/package.json`, поле `node`).
Сборка по умолчанию ходит в API на том же origin. `VITE_API_BASE_URL` нужен
только для раздельного размещения UI и API, а с ним ломается same-origin
политика cookie.

## Шаг 9. Первый запуск

```bash
sudo systemctl start portalawg3
sudo systemctl status portalawg3
curl -sS http://127.0.0.1:8080/healthz
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/readyz
```

`/healthz` отвечает 200, пока жив процесс. `/readyz` отвечает 200, когда
PostgreSQL доступен и схема не ниже 32; иначе 503 с кодом
`service.unavailable`. Причина отказа пишется в журнал строкой
`readiness check failed` с префиксом `database:` или `schema:`.

## Шаг 10. TLS-терминатор и single-origin

Портал отдаёт HTTP на локальном адресе. Снаружи его закрывает прокси или NLB
администратора: TLS, сертификат, ограничения и один origin для панели и API.

Требования к контуру:

1. Публичный DNS-адрес и валидный сертификат публичного CA на это имя. Telegram
   не открывает Mini App с самоподписанным или просроченным сертификатом, а
   клиенты не строят цепочку без промежуточного сертификата.
2. Один origin для SPA и API: фронтенд ходит с `credentials: same-origin`, cookie
   сессии и CSRF привязаны к этому origin.
3. `Host` передаётся вместе с портом (`$http_host`). Портал сравнивает `Origin`
   с `Host` при проверке CSRF; с `$host` порт теряется, и любая мутация получает
   403 `auth.csrf_failed`.
4. `X-Forwarded-Proto: https`. Портал ставит `Secure` на cookie по умолчанию.
5. `/metrics` не публикуется: портал отдаёт его отдельным listener на
   `PORTAL_METRICS_ADDR` (по умолчанию `127.0.0.1:9090`), а публичный порт
   отвечает 401 или 404. Правило прокси ниже оставлено как второй барьер.
6. Лимит тела запроса на прокси выше лимита загрузки: установщик до 256 MiB
   плюс multipart-обвязка.

Пример для Angie или nginx:

### Cloudflare Tunnel (`cloudflared`)

Вместо Angie или перед ним можно опубликовать панель через Cloudflare Tunnel:
`cloudflared` на ноде проксирует публичный `https://<hostname>` на
`http://127.0.0.1:8080`. TLS завершается на стороне Cloudflare; портал слушает
loopback и не публикует HTTP-порт наружу. В `portal.env` задайте
`PORTAL_PUBLIC_URL=https://<hostname>` и добавьте источник коннектора в
`PORTAL_TRUSTED_PROXIES` (`127.0.0.1/32` и `::1/128` для локального коннектора,
адрес или узкую подсеть для контейнера). Не проксируйте через туннель `/metrics`
и не открывайте `PORTAL_HTTP_ADDR` в LAN или Интернет.

### Cloudflare Tunnel и Angie/NLB одновременно

Внешний Cloudflare Tunnel и внутренний Angie/NLB могут работать одновременно на
одном публичном hostname:

- внешние пользователи приходят через Cloudflare в `cloudflared` на каждой ноде,
  коннектор проксирует в локальный `127.0.0.1:8080`;
- внутренние пользователи по split-horizon DNS идут на Angie/NLB; Angie на
  каждой ноде слушает внутренний адрес и проксирует в тот же
  `127.0.0.1:8080`, а NLB балансирует между Angie обеих нод.

Оба пути попадают в один HTTP-listener портала и одну PostgreSQL, поэтому
web/API остаётся active/active. В `PORTAL_TRUSTED_PROXIES` перечислите
loopback-адреса локальных Angie и `cloudflared` (`127.0.0.1/32`, `::1/128`).
Если NLB ходит напрямую в портал без локального Angie, используйте
`PORTAL_WEB_INGRESS=nlb` с адресом ноды в `PORTAL_HTTP_ADDR`, а `cloudflared`
направьте на тот же адрес и добавьте источник коннектора в доверенные proxy.
TLS-терминатор и DNS — зона администратора.

```nginx
server {
    listen 80;
    server_name vpn.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/html;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name vpn.example.com;

    ssl_certificate     /etc/letsencrypt/live/vpn.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/vpn.example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    client_max_body_size 300m;

    location = /metrics {
        return 404;
    }

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

`X-Frame-Options` прокси не ставит: Telegram открывает Mini App в iframe, а
разрешение на кадры выдаёт CSP портала.

Прокси передаёт адрес клиента заголовком, но портал верит заголовку только от
доверенного peer'а. Задайте `PORTAL_TRUSTED_PROXIES` с адресом прокси:
`127.0.0.1/32` для Angie на том же хосте и локального `cloudflared`, `::1/128`
для IPv6-loopback, адрес или узкую подсеть коннектора в другом контейнере.
Портал берёт `CF-Connecting-IP` (Cloudflare Tunnel), иначе `X-Real-IP`, иначе
первый валидный адрес `X-Forwarded-For`. Без переменной или с чужим адресом
источником остаётся адрес соединения: audit, лимиты входа и Mini App, IP сессии
и access-лог получают peer, поэтому прямой доступ к порталу нельзя выдать за
другой адрес заголовком. В Angie перезаписывайте клиентские заголовки значением
`$remote_addr`, а не `$proxy_add_x_forwarded_for`.

Проверка и включение:

```bash
sudo angie -t && sudo systemctl reload angie
sudo nginx -t && sudo systemctl reload nginx
```

Если прокси стоит на другой ноде (например, на общем NLB), портал слушает адрес,
доступный этой ноде, а файервол пропускает порт только с её адреса. Пример
контура: `PORTAL_HTTP_ADDR=0.0.0.0:8080` плюс правило nftables, которое
принимает 8080 только с адреса NLB и из loopback.

Если прокси раздаёт статику сам (`PORTAL_SPA_DIR` пуст), ему нужны `root` на
каталог сборки, `try_files` для навигации, отдельное правило для `/assets/` с
`try_files $uri =404` и разбор `Accept` для общих путей — та же логика, которую
портал уже умеет. Проще задать `PORTAL_SPA_DIR`.

Сертификат: продление не перезагружает прокси само, добавьте deploy-hook:

```bash
sudo certbot certonly --webroot -w /var/www/html -d vpn.example.com
sudo sh -c 'printf "%s\n" "deploy-hook = systemctl reload angie" >> /etc/letsencrypt/cli.ini'
sudo certbot renew --dry-run
```

## Шаг 11. Бот и первый вход

```bash
sudo systemctl start portalawg3-approver
sudo journalctl -u portalawg3-approver -n 50 --no-pager
```

В логе должно быть `bot profile updated` или
`bot profile already up to date`. Полная настройка бота, домена Mini App и
режима подтверждений — в [TELEGRAM.md](TELEGRAM.md).

Первый вход: открыть `/`, пройти IdP, зарегистрировать TOTP. Если у аккаунта уже
привязан чат Telegram, коды восстановления приходят в чат; иначе показываются
один раз в панели.

С `PORTAL_TELEGRAM_LINK_SOURCE=idp` чат назначает каталог: привязка появляется
при первом входе через IdP из атрибута `kc2tTelegramId`, кнопки привязки и
отвязки в панели скрыты, админские кнопки отвечают 409 `telegram.managed_by_idp`.
Старт с этим режимом один раз удаляет ручные привязки (аудит
`telegram.link_cleared`, причина `idp_mode_enabled`). Подробности, включая
конфликт chat между учётками, — в [IDP.md](IDP.md).

Первый администратор появляется при первом входе: аккаунт, чья группа указана в
`PORTAL_LDAP_ADMIN_GROUPS` (или в OIDC-группах администратора), получает роль
`admin`. Без такой группы администратора не будет, и раздавать роли станет
некому.

Break-glass администратора:

```bash
sudo sh -c 'set -a; . /etc/portalawg3/portal.env; set +a; /usr/local/bin/portal mfa disable <login>'
sudo sh -c 'set -a; . /etc/portalawg3/portal.env; set +a; /usr/local/bin/portal mfa unlock <login>'
```

`mfa disable` снимает второй фактор с аккаунта, `mfa unlock` снимает блокировку
после четырёх неверных кодов. Второй способ входа при потере всех факторов —
`PORTAL_AUTH_MFA_MODE=off` и рестарт портала. `auto` для этого не подходит: он
снимает локальный фактор только у OIDC-входов с доверенным claim.

## Проверка после установки

| Что | Как | Ожидание |
| --- | --- | --- |
| Версия | `curl -sS http://127.0.0.1:8080/healthz` | 200, версия и коммит в теле |
| Готовность | `curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/readyz` | 200 |
| Схема | `psql "$DSN" -Atc "select max(version_id) from goose_db_version"` | 32 |
| Внешний вход | `curl -sS -o /dev/null -w '%{http_code}\n' https://vpn.example.com/healthz` | 200 |
| Mini App | `curl -sS -o /dev/null -w '%{http_code} %{content_type}\n' https://vpn.example.com/tma` | 200 `text/html` |
| Экран по прямому адресу | `curl -sS -o /dev/null -w '%{http_code} %{content_type}\n' -H 'Accept: text/html' https://vpn.example.com/login` | 200 `text/html` |
| Общий путь | `/peers` с `Accept: text/html` и с `Accept: application/json` | 200 `text/html` и 401 `application/json` |
| Ассеты | `curl -sSI https://vpn.example.com/assets/<хеш>.js` | 200, `Cache-Control: public, max-age=31536000, immutable` |
| API без сессии | `curl -sS -o /dev/null -w '%{http_code} %{content_type}\n' https://vpn.example.com/peers` | 401 `application/json` |
| Метрики снаружи | `curl -sS -o /dev/null -w '%{http_code}\n' https://vpn.example.com/metrics` | 401 или 404 |
| Метрики изнутри | `curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:9090/metrics` | 200, если listener включён |
| Вход в панель | браузер, `/login`, учётка IdP | 202 для LDAP-входа, затем TOTP, затем панель |
| CSRF | мутация в панели | 204, без 403 |
| Интерфейс | создать интерфейс, `ip link show <kernel_name>` | link поднят, handshake идёт |
| Файервол | `sudo nft list table inet awgportal` | таблица и цепочки на месте |
| `.conf` | скачивание у пира | файл `text/plain`, `wg show` клиента видит handshake |
| QR и Amnezia JSON | кнопки у пира | код читается клиентом, файл импортируется в Amnezia 5.x |
| Каталог файлов | загрузка файла больше 1 MiB, скачивание своей ролью | sha256 совпадает |
| Бот | `/start`, кнопка «Кабинет» | приветствие, Mini App открывается |
| Подтверждение | подключение pending-пира | запрос в чате, «Да» разблокирует, handshake проходит |
| Аудит | экран `audit` | вход, создание, изменение, удаление, решения бота |

Проверка `.conf` без браузера: подписанная ссылка живёт 5 минут.

```bash
curl -sS "https://vpn.example.com/peers/<id>/config?link=<токен>" | head -5
```

Для проверки CSRF полезна негативная проба: запрос с чужим `Origin` должен
получить 403, а не 204.

## Что дальше

| Задача | Документ |
| --- | --- |
| Настроить IdP и роли | [IDP.md](IDP.md) |
| Развернуть связку AD DS + Keycloak + kc2t | [KC2T-INTEGRATION.md](KC2T-INTEGRATION.md) |
| Настроить бота и Mini App | [TELEGRAM.md](TELEGRAM.md) |
| Понять экраны и ежедневные операции | [ADMIN.md](ADMIN.md) |
| Обновление и откат | [UPGRADE.md](UPGRADE.md) |
| Симптом, причина, действие | [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
