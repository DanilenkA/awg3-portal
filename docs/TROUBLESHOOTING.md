# Что делать, если

[English](en/TROUBLESHOOTING.md) · Русский

Симптом → причина → действие. Для каждого случая сначала смотрите журнал:
`journalctl -u portalawg3 -n 100 --no-pager` и
`journalctl -u portalawg3-approver -n 100 --no-pager`.

Симптомы связки AD DS + Keycloak + kc2t (`acr`, привязка Telegram, proxy, тема
входа) — в [KC2T-INTEGRATION.md](KC2T-INTEGRATION.md).

## `/readyz` отвечает 503

Тело ответа — `service.unavailable`, причина в логе:

```bash
journalctl -u portalawg3 -n 50 --no-pager | grep "readiness check failed"
```

Строка несёт `error` с префиксом:

| Префикс | Причина | Действие |
| --- | --- | --- |
| `database:` | PostgreSQL недоступен или неверный DSN | проверить `psql` с тем же DSN, службу PostgreSQL, права роли |
| `schema:` | версия схемы ниже 32 | применить миграции: [UPGRADE.md](UPGRADE.md) |

`/healthz` при этом отвечает 200: он проверяет только процесс.

## Портал не стартует и печатает список ошибок

Проверка конфигурации собирает все проблемы сразу. Типовые строки:

| Сообщение | Что поправить |
| --- | --- |
| `either PORTAL_DB_DSN or PORTAL_DB_DSN_FILE is required` | задать один источник DSN |
| `PORTAL_DB_DSN and PORTAL_DB_DSN_FILE are set at the same time` | оставить один |
| `... must be mode 0600` | `chmod 0600` на файл секрета |
| `PORTAL_SECRET_KEY: must decode to 32 bytes` | ключ должен быть base64 из 32 байт |
| `PORTAL_AUTH_MODE=dev is allowed only on a loopback address` | слушать `127.0.0.1` или включить IdP |
| `PORTAL_APPROVAL_MODE=telegram requires ... TOKEN` | создать файл токена; в режиме `web` токен не нужен |
| `PORTAL_APPROVAL_MODE: unknown mode` | допустимы `off`, `telegram`, `web` |
| `PORTAL_AUTH_MFA_MODE=auto requires the OIDC settings` | `auto` работает только с OIDC-провайдером |
| `PORTAL_AUTH_MFA_MODE=auto requires ... TRUSTED_ACR or ... TRUSTED_AMR` | задать хотя бы один непустой список доверия |
| `PORTAL_TELEGRAM_LINK_SOURCE=idp requires an enabled OIDC or LDAP provider` | включить провайдера, который отдаёт chat ID |
| `PORTAL_TELEGRAM_LINK_SOURCE=idp requires ... OIDC_TELEGRAM_CLAIM with ... OIDC_ISSUER` | задать claim у каждого включённого OIDC-провайдера |
| `PORTAL_TELEGRAM_LINK_SOURCE=idp requires ... LDAP_TELEGRAM_ATTRIBUTE with ... LDAP_URL` | задать атрибут при включённом LDAP |
| `PORTAL_IDP_CAN_* require PORTAL_IDP_WRITE=true` | включить мастер-флаг или убрать флаги |
| `PORTAL_AUTH_MODE=oidc with PORTAL_IDP_WRITE=true requires the Keycloak Admin API settings` | задать `PORTAL_KEYCLOAK_*` |
| `PORTAL_SPA_DIR: ... no such file or directory` | указать каталог с `index.html` |

Пустой `PORTAL_SPA_DIR` — не ошибка: портал работает только как API.

## LDAP: вход не проходит

**`auth.invalid_credentials` на верных данных.** Порядок проверки:

1. Сервисная учётка биндится? Проверьте `ldapsearch` с её DN и паролем из
   файла.
2. Пользователь находится по фильтру? `PORTAL_LDAP_USER_FILTER` должен
   содержать ровно один `%s`.
3. Повторный bind паролем пользователя проходит? Ограничения каталога на
   количество bind и `ppolicy` могут блокировать учётку.
4. В `PORTAL_LDAP_*_GROUPS` короткие CN, а не DN.

**`auth.provider_unavailable`.** Каталог недоступен, сертификат не проверяется,
или `ldaps://` не поднимается. Для отдельного CA системное хранилище доверия
нужно обновить: портал не читает свой CA-файл.

**Пользователь входит, но роль `user`.** Группа не совпала. Сравнение точное,
регистр важен. `memberOf` возвращает DN — значение в списке групп должно быть
коротким CN. Проверьте:

```bash
ldapsearch -x -H ldaps://dc1.example.com -D "cn=svc-portal,ou=services,dc=example,dc=com" -W \
  -b "ou=people,dc=example,dc=com" "(uid=user.one)" memberOf
```

Если запись не состоит в группах, добавьте её:

```bash
ldapmodify -x -H ldaps://dc1.example.com -D cn=admin,dc=example,dc=com -W -f add-member.ldif
```

```ldif
dn: cn=awg3porta_users,ou=groups,dc=example,dc=com
changetype: modify
add: member
member: cn=user.one,ou=people,dc=example,dc=com
```

**`the identity belongs to several role groups`.** У учётки больше одной ролевой
группы. Портал взял старшую. Уберите лишние или включите
`PORTAL_IDP_CAN_MANAGE_GROUPS`: тогда портал снимет их сам и запишет
`user.role_normalized`.

**AD DS: запись падает на `Add`, `modify` или `member`.** Сервисной учётке не
хватает делегирования. Нужны `Create User objects`, `Write userPassword`,
`Write pwdLastSet`, `Write member` на OU людей и на ролевые группы. Пароль
пишется только по LDAPS.

**AD DS: смена пароля не требует смены при входе.** `pwdLastSet=0` ставится
только по LDAPS и только при праве на запись. Проверьте `PORTAL_LDAP_URL`.

**OpenLDAP: `mustChangePassword: false`.** Нет overlay `ppolicy` или схемы
парольной политики. Без них `pwdReset` не выставляется: пароль работает, но
принудительной смены не будет.

## Keycloak

**Портал не стартует: `keycloak base URL points at a loopback address`.** Адрес
`127.0.0.1`, `localhost` или `0.0.0.0`. Укажите адрес, по которому realm доступен
из сети портала.

**`http` отклоняется.** Для приватного тестового realm включите
`PORTAL_KEYCLOAK_INSECURE_HTTP=true`; для рабочего используйте TLS.

**503 `auth.provider_unavailable` на входе OIDC.** Проверьте issuer,
доступность discovery-документа, точный redirect URI в клиенте и системные
часы.

**502 `idp.write_failed` при создании учётки.** Сервисный клиент не имеет ролей
`manage-users`, `view-users`, `query-users`, `manage-realm`. Проверьте роли
service account клиента `portalawg3-admin`.

**409 `idp.group_not_configured`.** В realm нет ролевой группы `awg3porta_*`.
Создайте её или выдайте клиенту `manage-realm`, чтобы портал создал сам.

**Все входят как `user`.** Не приходит claim `groups` или не заданы
`PORTAL_OIDC_ADMIN_GROUPS` и `PORTAL_OIDC_OPERATOR_GROUPS`.

**404 `auth.provider_disabled` на `/auth/ldap/login`.** Включён
`PORTAL_AUTH_MODE=oidc`: парольный вход LDAP закрыт, `/auth/providers` показывает
только OIDC. Блок `PORTAL_LDAP_*` можно оставить для групп, профиля и атрибута
Telegram. Для парольного входа переключите режим на `mixed` или `ldap`; в `ldap`
точно так же закрыт OIDC-вход. Проверьте выбранный режим в [IDP.md](IDP.md).

## Telegram

**`menu_button was not applied by Telegram`.** Домен Mini App не задан в
BotFather. `/mybots` → бот → Bot Settings → Configure Mini App → домен, равный
хосту `PORTAL_TELEGRAM_WEBAPP_URL`. Перезапустите approver.

**`bot profile not loaded`.** Approver не нашёл профиль. В логе рядом путь.
Проверьте `/usr/local/deploy/telegram-bot.yaml`, режим файла и
`PORTAL_TELEGRAM_PROFILE`. Без профиля бот работает с настройками BotFather.

**`bot profile applied partially`.** Часть сеттеров не выполнилась: токен без
прав администратора бота, недоступный `PORTAL_TELEGRAM_API_URL`, отказ аватара.
Исправьте причину и перезапустите approver: применение идемпотентно.

**401 `auth.webapp_invalid`.** Подпись `initData` не сошлась. Проверьте по
порядку: домен в BotFather совпадает с `PORTAL_TELEGRAM_WEBAPP_URL`; токен в
`portal.env` и `approver.env` один; часы на сервере синхронизированы. Клиент
отказывает данным старше 4 минут: закройте кабинет и откройте заново из бота.

**403 `auth.telegram_not_linked`.** `initData` верна, но чат не привязан к
учётке. Привяжите: код из панели и `/start <код>` в чате, вход в Mini App или
chat ID вручную в экране «Пользователи».

**409 `telegram.managed_by_idp`.** Привязкой владеет каталог
(`PORTAL_TELEGRAM_LINK_SOURCE=idp`). Панель, бот и админский эндпоинт chat не
меняют: правьте `kc2tTelegramId` в AD DS. Доступ закрывается отключением
учётки в панели.

**Telegram пропал у человека в режиме `idp`.** Проверьте по порядку: атрибут
`kc2tTelegramId` заполнен и положителен; claim приходит в ID token (маппер клиента
и федерация LDAP); в аудите есть `telegram.link_conflict` — значит chat занят
другой учёткой, и разбирать это нужно в AD DS. Событие `telegram.link_invalid`
означает, что значение не разобралось как число.

**409 `password_reset.telegram_required`.** У учётки нет привязанного чата.
Используйте `mode=temporary` или сначала привяжите чат.

**409 `password_reset.channel_unavailable`.** Нет токена бота: канал доставки
недоступен. `GET /admin/idp/capabilities` вернёт `resetLink: false`.

**409 `password_reset.link_unavailable`.** Не задан `PORTAL_PUBLIC_URL`: ссылку
не из чего собрать.

**503 `mfa.recovery_delivery_failed`.** Сообщение не ушло. Состояние не
изменилось: фактор и старые коды остались как были. Проверьте approver, чат и
токен.

**Команды бота не меняются.** Профиль применяется при старте и по `SIGHUP`;
перезапустите approver. Изменения, сделанные через BotFather, перезаписываются.

## Интерфейс не поднимается

Смотрите `journalctl -u portalawg3 -n 100`. Типовые причины:

| Причина | Проверка | Действие |
| --- | --- | --- |
| нет `/dev/net/tun` | `ls -l /dev/net/tun` | включить TUN на хосте или в контейнере |
| не хватает прав | в логе отказ создать link или сокет | drop-in с `User=root` из [INSTALL.md](INSTALL.md) |
| каталог сокетов недоступен | `ls -ld /run/portalawg3/wg` | проверить `RuntimeDirectory` и владельца |
| имя в Linux занято | `ip link show <kernel_name>` | задать другое `kernel_name` |
| порт занят | `ss -lunp \| grep <port>` | сменить порт интерфейса |

`409 interface.kernel_name_conflict` и `interface.listen_port_conflict` приходят
и из API; текст ошибки называет конфликтующее значение.

## Файервол

**Трафик не проходит после изменения правил.** Порта работает fail closed: если
политики нет или она `degraded`, трафик не пропускается. Смотрите вкладку
«Файервол» на экране «Состояние» и `nft list table inet awgportal`.

**`firewall.config_invalid`.** YAML-файл не разобран; прежний набор остался
активным. В логе указана строка файла.

**`firewall.apply_failed`.** Ядро отказало в наборе. Прежний набор остался
активным. Частая причина — ссылка на несуществующий интерфейс.

**409 `firewall.interface_in_use`.** Интерфейс привязан к зоне. Сообщение несёт
`details.zone`: отвяжите зону и повторите удаление.

**409 `firewall.rule_read_only` в режиме `config` или `hybrid`.** Объект создан
из файла; правьте файл и нажмите переприменение.

**409 `firewall.mode_read_only` в режиме `config`.** Запись из панели запрещена
самим режимом.

**LAN за `wg-routers` не видит площадки.** У WAN-зоны `wg-routers` нет
allow-правила без выходной зоны. Правило с `via` для WAN-зоны не компилируется;
нужно правило вида «зона `wg-routers`, назначение `192.0.2.0/24`» и пустая
выходная зона. Проверьте `nft list table inet awgportal`: в `forward` должна
быть строка `iifname "wg-routers" ip daddr 192.0.2.0/24 … accept`.

**DNS `192.0.2.10`/`.200` отвечают, но клиент их не принимает.** Ответы
уходят с source адресом туннеля вместо LAN: у NAT-правила нет `except`. Добавьте
адреса в «Исключения»; компилятор выпустит `ip daddr != { … } masquerade`.
Пустой список исключений оставляет прежнее поведение.

**NAT между туннелями отклоняется.** Выходная зона должна отличаться от зоны
источника и быть WAN, mesh или клиентской. Ошибка `firewall.nat_invalid` в
панели или `firewall.config_invalid` в файле называет зону.

## Кластер и группы

**Портал не стартует: `PORTAL_HA_VIP_WEB`.** Режим `PORTAL_WEB_INGRESS=vip`
требует web VIP. Задайте адрес или выберите другой режим: `nlb`, `cloudflared`
или `loopback`.

**Портал не стартует: `PORTAL_HTTP_ADDR must be a loopback address`.** В режимах
`cloudflared` и `loopback` панель слушает только loopback: коннектор туннеля или
локальный прокси ходит на `127.0.0.1`. Для одновременного внутреннего входа
через Angie/NLB держите Angie на той же ноде и проксируйте в `127.0.0.1:8080`,
либо переключитесь на `PORTAL_WEB_INGRESS=nlb` с адресом ноды и направьте
`cloudflared` на этот адрес.

**Cloudflare Tunnel даёт неверный client IP или 403.** Проверьте, что
`PORTAL_TRUSTED_PROXIES` содержит адрес источника коннектора (`127.0.0.1/32` и
`::1/128` для локального `cloudflared`), а внешний hostname и `Origin`
совпадают. Не проксируйте `/metrics` через туннель.

**`/cluster` показывает `topologyMismatch`.** `ha-network.yml` на ноде
расходится с базой: адрес, uplink или состав `data_vips`. `activate` отвечает
`validation_failed` с полем `data_vips[i]`. Приведите файл к состоянию БД или
измените группу через API.

**`state=degraded` у группы data VIP.** Член не активировался, адрес снят.
После пяти неудач автопопытки прекращаются: `POST /data-vips/{id}/retry`
разрешает новую попытку без рестарта портала.

**`state=incomplete` у группы размещения.** Член выключен, desired down или без
lease: адреса всех членов на узле сняты. Включите члена и дождитесь `healthy`.
`split` означает, что члены оказались у разных нод; набор вернётся к одной ноде
после grace 2× `PORTAL_HA_RENEW_INTERVAL` или ручного failover группы.

**409 `data_vip.members_split_owner` при создании группы.** Члены сейчас у
разных узлов, а группа требует одного владельца. Резервный порядок — выключить
интерфейсы (`enabled=false`), создать группу, включить обратно: это окно с
простоем.

**`/placement-groups` отдаёт HTML вместо JSON.** Путь не попал в
`apiOnlyPrefixes`; так было до 1.4.0. Проверьте версию бандла: в 1.4.0 путь
отвечает JSON всегда.

## 403 `auth.csrf_failed` на каждой мутации

Причины по частоте:

1. Прокси теряет порт в `Host`: нужен `$http_host`, а не `$host`.
2. `Origin` не совпадает с внешним адресом: панель открыта по другому имени.
3. Cookie `Secure` отправляется по http: обращение к порталу идёт не по HTTPS.
4. Запрос собран вручную без `X-CSRF-Token`.

Отдельно: вход или публичный метод отвечал 403 из-за cookie, которой нет в базе
(восстановили дамп, отозвали сессии). Начиная с v1.1.0 такая cookie считается
отсутствующей, и вход проходит; 403 остаётся только для живой сессии без
верного токена. Если 403 на входе остался, очистите cookie портала в браузере и
повторите.

## Метрики не отвечают

`/metrics` живёт на отдельном listener `PORTAL_METRICS_ADDR` (по умолчанию
`127.0.0.1:9090`), а не на публичном порту. Проверяйте скрейп изнутри хоста:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:9090/metrics
```

- 200 — listener работает.
- Connection refused — `PORTAL_METRICS_ADDR` пуст или порт занят: смотрите
  `journalctl -u portalawg3 | grep -i metrics`.
- Порта не стартует с `PORTAL_METRICS_ADDR must be a loopback address`:
  слушайте только `127.0.0.1` или `::1`, снаружи скрейпьте через прокси или
  SSH-туннель.
- Публичный порт на `/metrics` отвечает 401 или 404 — так и должно быть.

## Пиры и конфигурации

**409 `peer.config_unavailable`.** У пира нет сохранённого приватного ключа: так
бывает после импорта серверного конфига, где есть только публичные ключи.
Импортируйте клиентский `.conf` для этого пира или выпустите ключи ротацией.

**409 `peer.endpoint_unavailable`.** Не задан `PORTAL_PUBLIC_URL`, поэтому
подписанные ссылки не создаются.

**409 `peer.address_conflict`.** Адрес занят другим пиром того же интерфейса.

**409 `peer.rotation_already_pending`.** Ротация уже идёт: дождитесь решения или
истечения запроса (5 минут).

**429 `peer.rotation_rate_limited`.** Больше 5 ротаций на пир в час.

**Подписанная ссылка не открывается.** Она живёт 5 минут и привязана к пиру и
создавшей её учётке. Выпустите новую.

## Mini App

**Открывается пустым.** Проверьте: в `frontend/` есть `telegram-web-app.js`; SPA
отдаётся по https; домен задан в BotFather; `PORTAL_SPA_DIR` указывает на
каталог с `index.html`.

**404 на `/tma`.** `PORTAL_SPA_DIR` пуст: портал работает как API, и статику
должен отдавать прокси. Либо задайте каталог.

**`/stats` открывается как JSON.** Это API-путь, не экран. Экран статистики —
`/statistics`.

**Страницы обновляются, но данные старые.** Ответы `index.html` и API идут с
`no-store`; проверьте, не кеширует ли прокси.

## Статистика

**Счётчики нулевые.** Причины по порядку:

1. `PORTAL_STATS_INTERVAL=0`: сэмплер выключен, читаются только старые строки.
2. Пир не передавал трафик за период.
3. Период короче, чем нужно: `24h` показывает только текущий и предыдущие
   23 часа по UTC.
4. Агрегаты старше `PORTAL_STATS_RETENTION_DAYS` удалены; сумма за всё время
   на экране «Состояние» остаётся, потому что читает `traffic_lifetime`.

**Счётчики за всё время не растут.** `traffic_lifetime` наполняется тем же
сэмплером. Проверьте интервал и логи `stats`.

**Сессии не появляются.** Сессия строится из handshake: без handshake сессии
нет. Проверьте `PORTAL_STATS_SESSION_TIMEOUT`.

**После удаления пира трафик исчез из таблицы периодов.** Так и должно быть:
агрегаты привязаны к пиру. Сумма узла за всё время сохраняется в
`traffic_lifetime`.

## Аудит и состояние

**Аудит пуст.** События пишутся на изменения, а не на чтение. Вход, создание и
удаление интерфейсов, изменения пиров, файервола и учёток должны быть видны.
Если пусто, проверьте фильтры периода: `from` включительно, `to`
исключительно.

**Событие не связано с логом.** `request_id` в аудите равен `X-Request-ID`
ответа и полю `request_id` строки `http request` в журнале.

**Изменение не применилось, в ответе ошибка записи аудита.** Портал пишет
событие в той же транзакции, что и изменение, и откатывает изменение, если
запись не удалась: лучше отказать, чем оставить мутацию без следа. Проверьте
права `portalawg3` на таблицу `audit_events`, свободное место и
`journalctl -u portalawg3` — там будет причина от базы. После устранения
повторите действие.

**Журнал аудита стал короче.** Сработал `PORTAL_AUDIT_RETENTION` (365 дней по
умолчанию) или `PORTAL_APPROVAL_RETENTION` для терминальных заявок. Числа
удалённых строк есть в строке `maintenance finished` журнала портала. Заявки,
ожидающие решения, очистка не трогает при любом сроке.

**Вкладка «Подтверждения» показывает предупреждение.** Approver не на связи:
heartbeat старше 30 секунд. Проверьте `systemctl status portalawg3-approver` и
токен.

## Обновление и откат

**`database schema is behind the binary`.** Портал запущен с
`PORTAL_DB_MIGRATE_ON_START=false` на новой базе, миграции не применены.
Смотрите [UPGRADE.md](UPGRADE.md).

**После отката бинаря панель пустая или с ошибками.** Версия SPA не совпадает с
версией API. Верните и каталог `frontend/` той же версии.

**Откат схемы.** `goose down` удаляет таблицы вместе с данными. Штатный путь —
восстановление дампа.

## Сборка и бандл

**`bundle: the bundle has no docs/...`.** Бандл собран без `docs/`. Соберите
`make release` или `make dist` из актуальной ветки.

**`EXPECT_SPA=1, but the bundle has no frontend/index.html`.** Бандл собран
через `make dist` (без SPA). Для релиза нужен `make release`; `verify-release`
не пересобирает `dist` и ожидает SPA.

**`signature check skipped`.** Бандл не подписан. Для релиза нужен `make sign`
с отпечатком ключа и `make verify-release`.

**`VERSION must look like vX.Y.Z`.** В файле `VERSION` лишние символы или
перевод строки в другом формате.

**Две сборки одного коммита дают разные `MANIFEST.json` или архив.** Проверьте
`SOURCE_DATE_EPOCH`: он должен быть одинаковым, а `built_at` в манифесте равен
`date -u -d @<epoch>`. Повторите `make bundle-determinism`: цель собирает релиз
дважды и сравнивает каждый файл, `SHA256SUMS` и архив.

**`bundle-verify` собрал бандл заново.** Так бывает только когда в `dist` нет
архива: проверка собирает недостающий бандл путём CI. Существующий
`dist/portalawg3-<версия>-bundle.tar.gz` она не трогает, SPA и подпись остаются.
Если после старой версии скрипта `dist` уже потерял `frontend/`, пересоберите
релиз: `make release && make sign RELEASE_GPG_KEY=<отпечаток>`.

**`release-check: bundle-verify changed dist`.** Проверка изменила файл в `dist`.
Причина — пересборка поверх готового релиза. Запустите `make release` заново и
разберитесь, какая цель вызвала `dist`: `make bundle-verify` не должна этого
делать при существующем архиве.

**Полный e2e падает после правки бэкенда, а затронутые спеки зелёные.**
Прогоните `make test-e2e`: форма ответа API могла измениться, и фикстура
перестала совпадать с реальностью. Сверьте фикстуру с ответом контроллера, не
ослабляя серверную проверку.
