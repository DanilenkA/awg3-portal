# deploy

Файлы запуска портала и бота. Установка описана в
[docs/INSTALL.md](../docs/INSTALL.md).

## Состав

| Файл | Назначение |
| --- | --- |
| `env.example` | переменные окружения с комментариями и значениями по умолчанию |
| `portalawg3.service` | юнит портала: пользователь `portalawg3`, `CAP_NET_ADMIN`, `CAP_NET_RAW`, `StateDirectory`, `RuntimeDirectory` |
| `portalawg3-approver.service` | юнит Telegram-бота |
| `telegram-bot.yaml` | профиль бота: имя, описания, команды ru/en, кнопка меню, права, аватар |
| `bot/avatar.png` | аватар; путь в профиле считается относительно файла профиля |

## Профиль бота

Approver — единственный процесс, который говорит с Bot API. Профиль он
применяет при старте и по `SIGHUP`: читает текущее состояние бота getter-ами и
вызывает setter только при различии.

```bash
sudo systemctl reload-or-restart portalawg3-approver
```

Профиль — источник истины: изменения через BotFather перезаписываются при
следующем применении. Username и токен в профиле не хранятся.

Путь по умолчанию: `telegram-bot.yaml` ищется в `../deploy`, `./deploy`,
`../share/portalawg3/deploy` от бинаря approver и в `./deploy` рабочего
каталога. Раскладка `/usr/local/bin/approver` +
`/usr/local/deploy/telegram-bot.yaml` находится без настройки;
`PORTAL_TELEGRAM_PROFILE` задаёт путь явно.

## Домен и сертификат

1. Публичный HTTPS-адрес портала. `PORTAL_TELEGRAM_WEBAPP_URL` принимает только
   абсолютный `https://`; `http://` и `localhost` отклоняются.
2. Валидный сертификат публичного CA на этот адрес с полной цепочкой: Telegram
   не открывает Mini App с самоподписанным или просроченным сертификатом.
3. Домен Mini App в BotFather: `/mybots` → бот → Bot Settings → Configure Mini
   App → домен, совпадающий с хостом `PORTAL_TELEGRAM_WEBAPP_URL`.

Без третьего шага профиль применяется частично: в логе
`menu_button was not applied by Telegram`, кнопки `web_app` отвергаются, а
сообщения приходят без кнопки кабинета.

## Минимум переменных

`portal.env`:

```text
PORTAL_PUBLIC_URL=https://vpn.example.com
PORTAL_ENDPOINT_HOST=vpn.example.com
PORTAL_DB_DSN_FILE=/etc/portalawg3/db.dsn
PORTAL_SECRET_KEY_FILE=/etc/portalawg3/secret.key
PORTAL_TELEGRAM_BOT_TOKEN_FILE=/etc/portalawg3/telegram.token
PORTAL_APPROVAL_MODE=telegram
PORTAL_SPA_DIR=/opt/portalawg3/frontend
```

`approver.env`:

```text
PORTAL_DB_DSN_FILE=/etc/portalawg3/db.dsn
PORTAL_TELEGRAM_BOT_TOKEN_FILE=/etc/portalawg3/telegram.token
PORTAL_TELEGRAM_WEBAPP_URL=https://vpn.example.com/tma
PORTAL_PUBLIC_URL=https://vpn.example.com
```

Полный разбор переменных — в [docs/INSTALL.md](../docs/INSTALL.md), настройка
бота — в [docs/TELEGRAM.md](../docs/TELEGRAM.md).
