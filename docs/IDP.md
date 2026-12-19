# IdP: LDAP, AD DS и Keycloak

[English](en/IDP.md) · Русский

Портал не хранит паролей. Вход идёт через провайдера, роль берётся из его групп.

## Модель ролей

| Роль | Группа |
| --- | --- |
| `admin` | `awg3porta_admin` |
| `operator` | `awg3porta_operators` |
| `user` | `awg3porta_users` |

Имена фиксированы и настраиваются в `PORTAL_LDAP_ADMIN_GROUPS`,
`PORTAL_LDAP_OPERATOR_GROUPS`, `PORTAL_LDAP_USER_GROUPS` (для Keycloak —
`PORTAL_OIDC_ADMIN_GROUPS`, `PORTAL_OIDC_OPERATOR_GROUPS`). Совпадение точное,
регистр важен.

Правила:

- На учётке ровно одна ролевая группа. Права берутся только из неё.
- Если групп несколько, портал берёт старшую (`admin` > `operator` > `user`) и
  пишет предупреждение `the identity belongs to several role groups`. При
  `PORTAL_IDP_CAN_MANAGE_GROUPS=true` лишние группы снимаются, в аудит идёт
  `user.role_normalized`.
- Если ролевой группы нет, действует роль `user`.
- В `PORTAL_LDAP_*_GROUPS` указывают короткие имена CN из `memberOf`, не полные
  DN.
- Прочие группы учётки не трогаются.

Первый администратор появляется при первом входе: человек, чья группа указана в
списке администраторов, получает роль `admin`. Без такой группы администратора
не будет, и раздавать роли станет некому.

`PORTAL_LDAP_ADMIN_SUBJECTS` и `PORTAL_LDAP_OPERATOR_SUBJECTS` для LDAP
непригодны: список режется по запятым, а DN из них состоит. Роль в LDAP
выдаётся только группами.

## Рекомендуемая связка AD DS + Keycloak + kc2t

Рекомендуемая связка — AD DS + Keycloak + [kc2t](https://github.com/DanilenkA/kc2t).
kc2t — самостоятельный продукт: Telegram-второй фактор, сброс пароля, коды
восстановления и собственный кабинет. portalAWG3 — отдельный продукт: панель
WireGuard/AmneziaWG с собственным Telegram-ботом, подтверждениями подключений
и собственным кабинетом Mini App. У каждого продукта свой бот и свой кабинет;
смешивать kc2t и portalAWG3 в одном боте или одном кабинете нельзя.

| Компонент | За что отвечает | Что отдаёт порталу |
| --- | --- | --- |
| AD DS | учётки, пароли, ролевые группы, атрибут `kc2tTelegramId` | группы `awg3porta_*` и `kc2tTelegramId` через LDAP |
| Keycloak | OIDC-провайдер: федерация LDAP, browser flow с kc2t, claim'ы | `preferred_username`, `groups`, `kc2tTelegramId`, `acr`, `amr` |
| kc2t | второй фактор в Telegram, коды восстановления, forgot/reset, кабинет | `acr=kc2t` в ID token (вычисляет Keycloak по `acr.loa.map`) |
| portalAWG3 | OIDC-клиент, интерфейсы и пиры, approvals, бот, Mini App, кабинет | — |

Роли внутри связки:

- AD DS — единственный владелец учёток: человека заводят и отключают только
  там. Keycloak паролей не хранит, группы приходят федерацией.
- Keycloak — единственный OIDC-провайдер для портала. Его native reset отключён
  или ведёт на kc2t: письма в этой связке не отправляются, SMTP не нужен.
- kc2t подтверждает второй фактор в Telegram; `acr=kc2t` в ID token
  вычисляет Keycloak из LoA сессии и `acr.loa.map` клиента. Портал с
  `PORTAL_AUTH_MFA_MODE=auto` доверяет этому значению и не спрашивает свой
  TOTP; остальные входы получают локальный фактор.
- Telegram chat ID живёт в AD DS. В `PORTAL_TELEGRAM_LINK_SOURCE=idp` портал
  только читает claim `kc2tTelegramId` и пишет `telegram_links` при каждом
  входе, а панель и бот привязку не меняют.

Бот, approvals, Mini App и кабинет остаются в portalAWG3 и не зависят от того,
кто подтвердил вход. Нужен ли бот, решает `PORTAL_APPROVAL_MODE`, а не способ
входа. У kc2t собственный Telegram-бот и собственный кабинет для второго
фактора, reset и recovery: это отдельные бот и кабинет, их нельзя объединять с
ботами и кабинетом portalAWG3.

`kc2tTelegramId` — значение по умолчанию для `PORTAL_OIDC_TELEGRAM_CLAIM` и
`PORTAL_LDAP_TELEGRAM_ATTRIBUTE`. Атрибут с другим именем работает, если его
одинаково назвать в обоих параметрах.

Пошаговое внедрение связки, proxy/HA и приёмка — в
[KC2T-INTEGRATION.md](KC2T-INTEGRATION.md).

## Режим и провайдеры

`PORTAL_AUTH_MODE` решает, кто может войти. Настройки провайдера только
описывают, что портал умеет читать, поэтому оба клиента могут быть заполнены
одновременно.

| `PORTAL_AUTH_MODE` | Вход по OIDC | Вход по LDAP |
| --- | --- | --- |
| `oidc` | да | нет |
| `ldap` | нет | да |
| `mixed` | да | да |
| `dev` | нет | нет |
| `disabled` | нет | нет; сервис аутентификации не создаётся |

`GET /auth/providers` отдаёт ровно то, что разрешено режимом. Выключенный вход
отвечает 404 `auth.provider_disabled` и не создаёт сессию: скрыть провайдера в
интерфейсе недостаточно, endpoint публичный.

LDAP в режиме `oidc` не удаляется и не отключается как клиент. Из каталога
по-прежнему читаются группы, профили и атрибут Telegram, а запись групп идёт
через LDAP, когда это разрешено `PORTAL_IDP_WRITE`. Выключен только вход по
паролю: иначе форма обходила бы провайдера и его второй фактор.

## LDAP

```ini
PORTAL_AUTH_MODE=ldap
PORTAL_LDAP_URL=ldaps://dc1.example.com:636
PORTAL_LDAP_BIND_DN=cn=svc-portal,ou=services,dc=example,dc=com
PORTAL_LDAP_BIND_PASSWORD_FILE=/etc/portalawg3/ldap-pass
PORTAL_LDAP_BASE_DN=ou=people,dc=example,dc=com
PORTAL_LDAP_USER_FILTER=(uid=%s)
PORTAL_LDAP_GROUP_ATTRIBUTE=memberOf
PORTAL_LDAP_ADMIN_GROUPS=awg3porta_admin
PORTAL_LDAP_OPERATOR_GROUPS=awg3porta_operators
PORTAL_LDAP_USER_GROUPS=awg3porta_users
```

Как проходит вход: сервисная учётка делает bind и поиск по фильтру, затем портал
повторно биндится паролем пользователя. Пароль сервисной учётки читается из
файла `0600`.

`PORTAL_LDAP_USER_FILTER` содержит ровно один `%s`. Для Active Directory типовой
фильтр — `(sAMAccountName=%s)`, логин — `sAMAccountName`, имя — `cn`, почта —
`mail`.

`ldaps://` или `PORTAL_LDAP_START_TLS=true`. Открытый LDAP допускается только с
`PORTAL_LDAP_ALLOW_PLAINTEXT=true`; в этом режиме пароль пользователя и
сгенерированный временный пароль идут по сети открытым текстом.

### Группы в каталоге

Создайте три группы. Пример для OpenLDAP:

```ldif
dn: cn=awg3porta_admin,ou=groups,dc=example,dc=com
objectClass: groupOfNames
cn: awg3porta_admin
member: cn=admin.user,ou=people,dc=example,dc=com

dn: cn=awg3porta_operators,ou=groups,dc=example,dc=com
objectClass: groupOfNames
cn: awg3porta_operators
member: cn=ops.user,ou=people,dc=example,dc=com

dn: cn=awg3porta_users,ou=groups,dc=example,dc=com
objectClass: groupOfNames
cn: awg3porta_users
member: cn=user.one,ou=people,dc=example,dc=com
```

```bash
ldapadd -x -H ldaps://dc1.example.com -D cn=admin,dc=example,dc=com -W -f groups.ldif
```

### Роль значением атрибута

В режиме `attribute` портал заменяет ролевые значения атрибута
`PORTAL_LDAP_GROUP_ATTRIBUTE` на записи пользователя. В примере ниже
используется `businessCategory`:

```ldif
dn: cn=user.one,ou=people,dc=example,dc=com
changetype: modify
replace: businessCategory
businessCategory: awg3porta_users
```

```bash
ldapmodify -x -H ldaps://dc1.example.com -D cn=admin,dc=example,dc=com -W -f role.ldif
```

Этот режим работает с OpenLDAP. Значение `memberOf` в качестве атрибута записи
только для чтения: для записи роли в AD DS нужен другой режим.

### Роль членством в группе

В режиме `memberOf` портал добавляет и удаляет `member` у объекта группы:

```ini
PORTAL_LDAP_GROUP_MODE=memberOf
PORTAL_LDAP_GROUP_BASE_DN=ou=groups,dc=example,dc=com
```

Требования: URL `ldaps://`, сервисная учётка с правом писать `member` у ролевых
групп. Этот режим — единственный, который принимает AD DS.

## AD DS

Сброс пароля проверен на Windows Server AD DS (2026-12-02): замена
`unicodePwd` по LDAPS проходит без `Constraint Violation`, `pwdLastSet=0`
записывается, `temporary=false` даёт обычный вход. Создание учётки и запись
роли на живом домене не прогонялись; их покрывает тест на AD-совместимом
сервере. Ниже — схема настройки и известные ограничения.

```ini
PORTAL_AUTH_MODE=ldap
PORTAL_LDAP_URL=ldaps://dc1.corp.example.com:636
PORTAL_LDAP_BIND_DN=cn=svc-portal,ou=services,dc=corp,dc=example,dc=com
PORTAL_LDAP_BIND_PASSWORD_FILE=/etc/portalawg3/ldap-pass
PORTAL_LDAP_BASE_DN=ou=people,dc=corp,dc=example,dc=com
PORTAL_LDAP_USER_BASE_DN=ou=people,dc=corp,dc=example,dc=com
PORTAL_LDAP_USER_FILTER=(sAMAccountName=%s)
PORTAL_LDAP_LOGIN_ATTRIBUTE=sAMAccountName
PORTAL_LDAP_NAME_ATTRIBUTE=cn
PORTAL_LDAP_EMAIL_ATTRIBUTE=mail
PORTAL_LDAP_GROUP_ATTRIBUTE=memberOf
PORTAL_LDAP_GROUP_MODE=memberOf
PORTAL_LDAP_GROUP_BASE_DN=ou=groups,dc=corp,dc=example,dc=com
PORTAL_LDAP_ADMIN_GROUPS=awg3porta_admin
PORTAL_LDAP_OPERATOR_GROUPS=awg3porta_operators
PORTAL_LDAP_USER_GROUPS=awg3porta_users
```

Права сервисной учётки: создавать и менять объекты `user` в OU людей, писать
`unicodePwd` и `pwdLastSet`, писать `member` у ролевых групп. Делегирование:
`Create User objects`, `Write userPassword`, `Write pwdLastSet`, `Write member`.
Для режима `PORTAL_TELEGRAM_LINK_SOURCE=idp` учётка `svc-portalawg3` должна ещё
читать атрибут `kc2tTelegramId` на объектах пользователей: портал запрашивает
его в том же поиске, что `sAMAccountName`, `cn`, `mail` и `memberOf`.

Грабли AD DS:

- `memberOf` у пользователя не пишется: запись роли идёт только режимом
  `memberOf` через объект группы.
- `memberOf` возвращает DN группы, а портал сравнивает короткие CN. Список групп
  задавайте именами CN.
- Имена групп в AD регистрозависимы: `awg3porta_admin` и `AWG3PORTA_ADMIN` —
  разные имена.
- Отдельный CA-файл не подключается: сертификат контроллера должен быть в
  системном хранилище доверия.
- Пароль пишется только по LDAPS. По `ldap://` `unicodePwd` отклоняется.
- Сброс пароля идёт операцией `replace unicodePwd`: новое значение в кавычках,
  UTF-16 little endian. `delete unicodePwd` AD DS отклоняет с кодом 19
  `Constraint Violation`, поэтому пара «delete + add» не используется.
  Сброс чужого пароля — отдельное право «Reset user passwords and force
  password change at next logon», одного `Write userPassword` для него мало.
- Принудительная смена при первом входе — `pwdLastSet=0`, тоже только по LDAPS.
  Это отдельный modify, он идёт после успешной записи пароля.
- `pwdLastSet=0` действует только на учётках, у которых пароль может истечь.
  Флаг `DONT_EXPIRE_PASSWORD` (0x10000 в `userAccountControl`, «Срок действия
  пароля не ограничен») AD сохраняет, но на входе не требует смены. Портал
  читает флаг и в этом случае отвечает `mustChangePassword: false`, чтобы не
  обещать то, чего домен не сделает.
- Ошибка записи приходит как 502 `idp.write_failed`; локальное состояние
  остаётся прежним.

## Keycloak

Две независимые конфигурации: клиент панели для OIDC-входа и сервисный клиент
Admin API для записи. Клиент панели не переиспользуется.

### OIDC-вход

```ini
PORTAL_AUTH_MODE=oidc
PORTAL_OIDC_ISSUER=https://auth.example.com/realms/portalawg3
PORTAL_OIDC_CLIENT_ID=portalawg3
PORTAL_OIDC_CLIENT_SECRET_FILE=/etc/portalawg3/oidc-secret
PORTAL_OIDC_REDIRECT_URL=https://vpn.example.com/auth/oidc/callback
PORTAL_OIDC_GROUPS_CLAIM=groups
PORTAL_OIDC_ADMIN_GROUPS=awg3porta_admin
PORTAL_OIDC_OPERATOR_GROUPS=awg3porta_operators
```

В realm создайте клиент `portalawg3`:

| Параметр | Значение |
| --- | --- |
| тип | `confidential` |
| `standardFlowEnabled` | `true` |
| PKCE | `S256`, обязателен |
| Valid redirect URI | `https://<портал>/auth/oidc/callback`, точное совпадение |
| `acr.loa.map` | см. ниже |

Мапперы клиента:

| Маппер | Тип | Настройка |
| --- | --- | --- |
| `groups` | `oidc-group-membership-mapper` | `full.path=false`: портал сравнивает короткие CN |
| `kc2tTelegramId` | `oidc-usermodel-attribute-mapper` | атрибут пользователя `kc2tTelegramId`, в ID token |

Группы `awg3porta_*` приходят из AD DS маппером федерации (LDAP group mapper)
только на чтение: при `PORTAL_IDP_WRITE=false` портал в каталог не пишет. Группа
администраторов каталога (в примере `infra_admin`) ролей в портале не даёт и
порталом не читается.

`acr.loa.map` — атрибут клиента, который превращает уровень аутентификации в
значение `acr`:

| `acr.loa.map` | Что видит портал |
| --- | --- |
| `{"kc2t":1}` | свежий вход через kc2t даёт `acr=kc2t`; SSO по cookie Keycloak даёт `acr=0`, и локальный фактор обязателен |
| `{"kc2t":0}` | `acr=0` совпадает с kc2t, поэтому SSO тоже считается подтверждённым входом |

Первый вариант строже: второй фактор спрашивают при каждом новом входе. Второй
удобнее для повторных заходов в течение сессии Keycloak, но `acr=0` перестаёт
отличать свежее подтверждение от SSO. Выбор фиксируется в
`PORTAL_OIDC_TRUSTED_ACR`.

Если `kc2tTelegramId` не попадает в профиль пользователя Keycloak, claim будет
пустым: включите атрибут в LDAP-маппер федерации или разрешите unmanaged
attributes в профиле realm. Пустой claim при `PORTAL_TELEGRAM_LINK_SOURCE=idp`
удаляет привязку на этом входе.

Без списка групп все учётки входят как `user`; список администраторов нужен
всегда.

`PORTAL_OIDC_ADMIN_SUBJECTS` и `PORTAL_OIDC_OPERATOR_SUBJECTS` — обход групп для
отдельных учёток по `sub`. Это путь начальной настройки, когда групп ещё нет.

Logout через end-session endpoint провайдера не реализован: выход завершает
сессию портала.

### Второй фактор у провайдера

`PORTAL_AUTH_MFA_MODE=auto` пропускает локальный TOTP/Telegram только для
OIDC-входа, в проверенном ID token которого есть доверенный claim:

```ini
PORTAL_AUTH_MFA_MODE=auto
PORTAL_OIDC_TRUSTED_ACR=kc2t
PORTAL_OIDC_TRUSTED_AMR=mfa,otp
```

- `PORTAL_OIDC_TRUSTED_ACR` — значения `acr` через запятую.
- `PORTAL_OIDC_TRUSTED_AMR` — значения `amr` через запятую; достаточно одного
  совпавшего элемента массива.
- Пустой список означает «этому виду claim не доверять».
- `auto` без OIDC-провайдера или с двумя пустыми списками — ошибка старта.

Сравнение без учёта регистра, окружающие пробелы отбрасываются. `acr` читается
строкой, `amr` — массивом или строкой: Keycloak отдаёт `amr` массивом, а
одиночный метод может прийти строкой.

Отказ fail-closed: нет claim, пустое значение, ошибка разбора или несовпадение —
локальный фактор обязателен. `on` и `off` работают как раньше: `on` требует
локальный фактор даже при доверенном claim, `off` остаётся break-glass и снимает
фактор со всех входов.

Провайдер kc2t завершает подтверждённый вход; Keycloak вычисляет `acr` маппером
`AcrProtocolMapper` из уровня аутентификации сессии и `acr.loa.map` клиента.
Keycloak после OTP добавляет в `amr` значение `otp` или `mfa`. Сверьте
фактические значения в ID token своего realm и впишите их в списки. Если ID
token не несёт нужного значения, вход продолжается с локальным фактором, а не
падает.

### Telegram ID из провайдера

Владелец привязки Telegram — настройка развёртывания. По умолчанию привязку
пишут панель и бот; в режиме `idp` единственный источник — каталог, и ручные
изменения запрещены всем, включая администратора портала.

```ini
PORTAL_TELEGRAM_LINK_SOURCE=idp
PORTAL_OIDC_TELEGRAM_CLAIM=kc2tTelegramId
PORTAL_LDAP_TELEGRAM_ATTRIBUTE=kc2tTelegramId
```

- `PORTAL_TELEGRAM_LINK_SOURCE` — `manual` (по умолчанию) или `idp`.
- `PORTAL_OIDC_TELEGRAM_CLAIM` — claim ID token, по умолчанию `kc2tTelegramId`;
  Keycloak отдаёт его LDAP-маппером realm из атрибута AD DS.
- `PORTAL_LDAP_TELEGRAM_ATTRIBUTE` — атрибут LDAP-поиска, по умолчанию пусто:
  LDAP не управляет привязкой.

В `idp` каждый включённый провайдер обязан уметь восстановить привязку: OIDC —
непустой claim, LDAP — непустой атрибут. Провайдеров нет или атрибут не задан —
портал не стартует. Иначе стартовая очистка (ниже) оставила бы учётки без
Telegram без пути восстановления.

Разбор значения общий: пробелы отбрасываются, `strconv.ParseInt`, только
положительное число. Строка или JSON-число в claim читаются одинаково.
Невалидное значение не роняет вход: привязка не создаётся, событие
`telegram.link_invalid` попадает в аудит.

Синхронизация идёт при каждом входе через провайдера, в одной транзакции с
записью аккаунта: аккаунт без привязки или привязка без аккаунта невозможны.

| Значение у провайдера | Что происходит | Аудит |
| --- | --- | --- |
| валидный chat, свободен | строка создаётся или обновляется, `source=idp`, `synced_at=now` | `telegram.link_synced` |
| другой chat вместо прежнего | chat заменяется, старый недействителен | `telegram.link_rebound` |
| chat принадлежит другому | чужая строка не меняется, своя удаляется, вход продолжается без Telegram | `telegram.link_conflict` |
| пусто или нет атрибута | строка пользователя удаляется, вход продолжается без Telegram | `telegram.link_cleared`, `reason=missing` |
| значение невалидно | строка удаляется, вход продолжается без Telegram | `telegram.link_invalid`, затем `telegram.link_cleared`, `reason=invalid` |
| ошибка БД | вход отклоняется, частичной привязки не остаётся | — |

`PORTAL_TELEGRAM_LINK_SOURCE=idp` при старте удаляет все строки, которые не
подтверждены провайдером (`source<>'idp'` или `synced_at IS NULL`), с событием
`telegram.link_cleared` и `reason=idp_mode_enabled`. Это одноразовая очистка:
ручные привязки после включения режима недействительны, а строка вернётся при
ближайшем входе через IdP.

В `idp` ручные пути отвечают 409 `telegram.managed_by_idp`:

- `POST /auth/telegram/link` — и форма с `chatId`, и выдача кода;
- `DELETE /auth/telegram/link`;
- `POST` и `DELETE /admin/users/{id}/telegram` — администратор тоже не может
  заменить или исправить chat;
- бот на `/start <код>` отвечает, что Telegram ID назначает администратор AD DS,
  и код не расходуется.

Чтение не меняется: `GET /auth/me` отдаёт `telegram.managedBy`, admin-список —
`telegramLinkSource` (`none`/`manual`/`idp`), Mini App ищет аккаунт по `chat_id`
независимо от `source`. Бот отправляет сообщения только тем, кто нажал `/start`;
неудачная попытка входа в Mini App привязку не создаёт (403
`auth.telegram_not_linked`).

В смешанном режиме OIDC и LDAP пишут одну и ту же строку: последний вход
провайдера задаёт chat. Если у одного провайдера атрибут не задан, вход через
него строку не трогает — но конфигурация `idp` такого режима не допускает:
каждый включённый провайдер обязан быть настроен.

### Keycloak Admin API

```ini
PORTAL_KEYCLOAK_ADMIN_URL=https://auth.example.com
PORTAL_KEYCLOAK_REALM=portalawg3
PORTAL_IDP_ADMIN_CLIENT_ID=portalawg3-admin
PORTAL_IDP_ADMIN_CLIENT_SECRET_FILE=/etc/portalawg3/kc-admin-secret
PORTAL_KEYCLOAK_INSECURE_HTTP=false
```

Клиент `portalawg3-admin`: `publicClient=false`, `clientAuthenticatorType=client-secret`,
`serviceAccountsEnabled=true`, `standardFlowEnabled=false`,
`directAccessGrantsEnabled=false`. Его service account получает роли клиента
`realm-management`: `manage-users`, `view-users`, `query-users`,
`manage-realm` (последняя нужна, чтобы создать ролевые группы).

Что делает адаптер:

- создаёт пользователя (`username`, `firstName`, `lastName`, `email`) и ставит
  временный пароль через `PUT /users/{id}/reset-password` с `temporary=true` —
  Keycloak сам добавляет `UPDATE_PASSWORD` в `requiredActions`;
- держит ровно одну ролевую группу: вступает в целевую, затем выходит из
  остальных известных; отсутствующие группы создаёт в realm;
- сбрасывает пароль, удаляет учётку, читает состояние для панели.

URL проверяется на старте: только `http` или `https`, без userinfo, query и
fragment. Loopback и `0.0.0.0` отклоняются; `http` требует
`PORTAL_KEYCLOAK_INSECURE_HTTP=true`. Для Keycloak в контейнере укажите адрес,
по которому realm доступен другим клиентам, а не `127.0.0.1`.

## Запись в каталог

По умолчанию портал только читает. Запись включается мастер-флагом и
возможностями:

```ini
PORTAL_IDP_WRITE=true
PORTAL_IDP_CAN_CREATE=true
PORTAL_IDP_CAN_RESET_PASSWORD=true
PORTAL_IDP_CAN_MANAGE_GROUPS=true
PORTAL_IDP_CAN_DELETE=true
```

Проверки на старте:

- возможность без мастер-флага останавливает старт;
- запись без провайдера, который её принимает, останавливает старт;
- `PORTAL_AUTH_MODE=oidc` с записью требует Keycloak Admin API;
- при `PORTAL_IDP_WRITE=true` каждая ролевая группа должна быть ровно одна, и
  имена не должны совпадать.

Куда идёт запись: учётка с привязкой `ldap` пишется в каталог, с привязкой
`oidc` — через Keycloak Admin API. Учётка с двумя привязками пишется в LDAP: там
лежит её пароль. Новые учётки в режиме `ldap` создаются в каталоге, в режимах
`oidc` и `mixed` — в Keycloak, если настроен writer.

### Создание учётки

`POST /admin/users` или кнопка «Создать пользователя». Портал пишет запись
(`uid`, `cn`, `sn`, `mail`, `userPassword`), кладёт её в одну ролевую группу и
заводит локальный профиль с привязкой к записи. Пароль генерирует портал и
показывает один раз в ответе; в базе, логе и аудите его нет.

Родитель новой записи — `PORTAL_LDAP_USER_BASE_DN`; пустое значение означает
`PORTAL_LDAP_BASE_DN`. Если поиск идёт от корня каталога, укажите контейнер людей
явно, иначе учётки лягут в корень.

### Смена роли

`PUT /admin/users/{id}/role`. Портал снимает старую ролевую группу и добавляет
новую, затем обновляет локальный снимок роли. Прочие группы учётки остаются.
Себя и последнего активного администратора понизить нельзя. Группа, которой нет
в каталоге, отвечает 409 `idp.group_not_configured`.

### Сброс пароля

`POST /admin/users/{id}/password/reset`, поле `mode` обязательно.

| `mode` | Что происходит |
| --- | --- |
| `temporary` | портал генерирует пароль, пишет в провайдер и возвращает один раз в ответе |
| `link` | портал выпускает одноразовую подписанную ссылку на 15 минут и отправляет в привязанный чат |

Флаг «сменить при входе» ставится, когда провайдер его поддерживает: AD DS
`pwdLastSet=0`, OpenLDAP с `pwdReset=TRUE` (нужна схема и overlay `ppolicy`),
Keycloak `temporary=true`. Если провайдер флаг не принял, ответ несёт
`mustChangePassword: false`, и панель объясняет это администратору. Для osixia
`pwdReset` без `ppolicy` не выставляется. В AD DS флаг не действует на учётках
с `DONT_EXPIRE_PASSWORD`: портал это видит и тоже отвечает
`mustChangePassword: false`.

В AD DS пароль меняется операцией `replace unicodePwd` по LDAPS, отдельным
`modify` от `pwdLastSet=0`. Остальные режимы не менялись: OpenLDAP пишет
`replace userPassword`.

`mode=link` требует привязанного чата (409 `password_reset.telegram_required`),
настроенного канала (409 `password_reset.channel_unavailable`) и
`PORTAL_PUBLIC_URL` (409 `password_reset.link_unavailable`). Ссылка одноразовая:
повторная отправка отвечает 410, повторный выпуск гасит предыдущую.

`GET /admin/idp/capabilities` сообщает панели, что разрешено в этой установке, и
повторяет `PORTAL_IDP_ACCOUNT_URL` — страницу смены пароля у OIDC-провайдера.

### Удаление

`DELETE /admin/users/{id}` требует `PORTAL_IDP_CAN_DELETE`. Портал удаляет
учётку в провайдере и только после успеха — локальную строку, её привязки,
сессии, чат, коды ссылок и коды восстановления. Аудит сохраняется.

Без права ответ 409 `idp.write_disabled`: удалить только локальную строку
нельзя, иначе человек вернётся при следующем входе. Учётка с пирами требует
`force=true`. Себя и последнего активного администратора удалить нельзя.

### Отключение

`PATCH /admin/users/{id}` с `disabled` — локальное действие портала, работает и
без записи в IdP: завершает сессии, выключает пиры и запрещает вход. Включение
возвращает вход; пиры остаются выключенными до ручного включения.

## Смешанный режим

`PORTAL_AUTH_MODE=mixed` включает и LDAP, и OIDC. Настройте оба провайдера и оба
набора групп. Учётка, привязанная к обоим, пишется через LDAP. `/auth/providers`
показывает оба входа; в режимах `oidc` и `ldap` второй вход закрыт, даже если
его настройки заполнены (см. «Режим и провайдеры»).

## Переход с LDAP на Keycloak

Вход через Keycloak создаёт привязку `provider=oidc` с `subject` из ID token.
Профиль портала при этом ищется по логину.

### Как сопоставляется аккаунт

`UpsertIdentity` (`internal/store/users.go`) ищет по `provider` + `subject`, а
при первом входе через нового провайдера — по `lower(login)`:

- логин берётся из claim `preferred_username`;
- совпадение с `lower(login)` существующей учётки — единственный автоматический
  механизм связывания;
- совпадения по email нет, слияния идентичностей администратором нет.

Отсюда правило: маппер `preferred_username` в Keycloak должен отдавать
`sAMAccountName` или UPN — тот формат, который был логином в портале. Выберите
формат заранее: смена формата после включения OIDC создаёт новые профили.

Если `preferred_username` не совпал ни с одной учёткой, создаётся новый профиль:
свои сессии, свои гранты и свои пиры. Старый профиль остаётся со своими пирами и
привязкой чата, и человек видит два кабинета. Это ограничение, а не обещание
«свяжем по email».

### Порядок перехода

1. Снять дамп базы и `secret.key` по [UPGRADE.md](UPGRADE.md).
2. Создать клиент `portalawg3` и мапперы; проверить, что в ID token приходят
   `preferred_username`, `groups` и `kc2tTelegramId`.
3. Проверить вход тестовой учёткой в режиме `PORTAL_AUTH_MODE=mixed`: LDAP
   продолжает работать, OIDC добавляется рядом.
4. Сверить логины: у каждой учётки `preferred_username` должен совпадать с
   логином в портале. Расхождения исправить в AD DS или в маппере до включения
   `auto`.
5. Включить `PORTAL_AUTH_MFA_MODE=auto` и `PORTAL_OIDC_TRUSTED_ACR` (или `_AMR`)
   после того, как провайдер действительно ставит это значение.
6. Перевести привязку чата: `PORTAL_TELEGRAM_LINK_SOURCE=idp`, непустой
   `kc2tTelegramId` у всех, кому нужен Telegram. Первый старт удалит ручные
   привязки (`telegram.link_cleared`, `reason=idp_mode_enabled`).
7. Проверить approvals: в `web` бот не нужен, в `telegram` нужен живой approver и
   привязанный чат владельца.
8. Убрать LDAP из входа, когда OIDC стабилен: `PORTAL_AUTH_MODE=oidc`. В этом
   режиме `/auth/ldap/login` отвечает 404 `auth.provider_disabled`; блок
   `PORTAL_LDAP_*` можно оставить для групп, профилей и атрибута Telegram.

### Откат

- Вернуть `PORTAL_TELEGRAM_LINK_SOURCE=manual`: привязки снова пишут панель и
  бот. Строки, созданные каталогом, остаются и продолжают работать.
- Вернуть `PORTAL_AUTH_MFA_MODE=on`: локальный TOTP/Telegram спрашивается на всех
  входах. Локальные факторы не удалялись, поэтому вход не блокируется.
- Вернуть `PORTAL_AUTH_MODE=ldap` или `mixed`. Привязки `provider=oidc` можно
  оставить, они не мешают входу через LDAP. Если профили разъехались и нужно
  вернуть людей в исходные учётки, удалите строки `user_identities` с
  `provider='oidc'`: следующий вход создаст привязку заново по совпадению логина.
- Approvals и пиры от смены IdP не зависят: они привязаны к профилю портала, а не
  к провайдеру.

## Ограничения

- На Windows AD DS проверен только сброс пароля. Создание учётки, смена роли и
  удаление на живом домене не прогонялись.
- Принудительная смена пароля зависит от политики каталога: без `ppolicy` в
  OpenLDAP флаг не выставляется.
- Почта не отправляется: `PORTAL_SMTP_*` разбираются, канал отвечает
  «недоступен».
- Строки `password_reset_tokens` живут до использования, истечения или удаления
  учётки. Отдельной автоматической чистки нет.
