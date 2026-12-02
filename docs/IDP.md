# IdP: LDAP, AD DS и Keycloak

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

В realm создайте клиент `portalawg3`: тип `confidential`, `standardFlowEnabled=true`,
PKCE S256, точный redirect URI выше. Группы `awg3porta_*` создаются в realm.
Чтобы claim `groups` приходил в ID token, добавьте маппер групп с полным путём
или коротким именем — портал сравнивает значения как есть.

Без списка групп все учётки входят как `user`; список администраторов нужен
всегда.

`PORTAL_OIDC_ADMIN_SUBJECTS` и `PORTAL_OIDC_OPERATOR_SUBJECTS` — обход групп для
отдельных учёток по `sub`. Это путь начальной настройки, когда групп ещё нет.

Logout через end-session endpoint провайдера не реализован: выход завершает
сессию портала.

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
набора групп. Учётка, привязанная к обоим, пишется через LDAP.

## Ограничения

- На Windows AD DS проверен только сброс пароля. Создание учётки, смена роли и
  удаление на живом домене не прогонялись.
- Принудительная смена пароля зависит от политики каталога: без `ppolicy` в
  OpenLDAP флаг не выставляется.
- Почта не отправляется: `PORTAL_SMTP_*` разбираются, канал отвечает
  «недоступен».
- Строки `password_reset_tokens` живут до использования, истечения или удаления
  учётки. Отдельной автоматической чистки нет.
