# deploy

Файлы, которые входят в бандл и описывают запуск портала и бота. Установка
описана в [docs/INSTALL.md](../docs/INSTALL.md); этот файл объясняет, что лежит
в каталоге и какие требования предъявляет Telegram.

## Состав

| Файл | Назначение |
| --- | --- |
| `env.example` | все переменные окружения с комментариями и значениями по умолчанию |
| `systemd/portalawg3.service` | юнит портала: пользователь `portalawg3`, `CAP_NET_ADMIN`, `CAP_NET_RAW`, `StateDirectory`, `RuntimeDirectory` |
| `systemd/portalawg3-approver.service` | юнит Telegram-бота |
| `telegram-bot.yaml` | профиль бота: имя, описания, команды ru/en, кнопка меню, права, аватар |
| `bot/avatar.png` | аватар; путь в профиле считается относительно файла профиля |
| `systemd/portalawg3-agent.service` | юнит `portal-agent`; только в HA-бандле |
| `angie/` | пример конфигурации прокси; в бандл не входит и для установки не нужен |
| `ha/` | примеры HA-контура; только в HA-бандле |

`deploy/angie/` описывает пример контура с отдельным TLS-терминатором: NLB
терминирует TLS и проксирует на портал. К поставке это отношения не имеет:
портал раздаёт SPA сам при заданном `PORTAL_SPA_DIR`, и прокси нужен только для
TLS. `deploy/ha/` — тот же уровень: образцы для администратора, а не файлы
установки. В single-бандле нет ни `ha/`, ни юнита агента; они входят только в
HA-бандл `portalawg3-<версия>-ha-bundle.tar.gz`, установка — в
[docs/HA-INSTALL.md](../docs/HA-INSTALL.md).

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

Повторный старт идемпотентен: если ничего не изменилось, в логе
`bot profile already up to date`.

## HA-контур

`deploy/ha/` — образцы для двух нод: `network.example.yml` (inventory агента),
`agent.env.example`, keepalived-конфиг и lease-тест, Angie-upstream, health-check
и host-shim с примером nftables. Установка — [docs/HA-INSTALL.md](../docs/HA-INSTALL.md),
эксплуатация — [docs/HA-RUNBOOK.md](../docs/HA-RUNBOOK.md).

- `network.example.yml` — `version: 3` с блоком `data_vips`: адрес принадлежит
  группе интерфейсов, а не одному интерфейсу. Top-level `routes` (`to`/`via`)
  ставят маршрут в main-таблицу через другой туннель. Версии 1 и 2 читаются как
  прежде; повтор адреса между блоками — ошибка.
- `portal.env` — `PORTAL_WEB_INGRESS` выбирает вход: `vip`, `nlb`,
  `cloudflared` или `loopback`. Web VIP обязателен только в `vip`; в
  `cloudflared` и `loopback` `PORTAL_HTTP_ADDR` должен быть loopback-адресом.
  `cloudflared` публикует панель через Cloudflare Tunnel на каждой ноде; при
  этом внутренний Angie/NLB может работать одновременно, проксируя в тот же
  loopback-порт портала (или использовать режим `nlb` с адресом ноды, если NLB
  ходит в портал напрямую). Подробности — в [docs/HA-INSTALL.md](../docs/HA-INSTALL.md).
- Keepalived двигает только data VIP. Web-адрес портал не программирует ни в
  одном режиме.
- NAT-исключения (`except`) и выход в client/mesh-зону настраиваются в панели,
  а не в этих файлах.
- `/placement-groups` — путь API. Отдельной SPA-страницы нет: группы размещения
  живут на экране «Кластер» и на странице интерфейсов.

## Домен и сертификат

1. Публичный HTTPS-адрес портала. `PORTAL_TELEGRAM_WEBAPP_URL` принимает только
   абсолютный `https://`; `http://` и `localhost` отклоняются.
2. Валидный сертификат публичного CA на этот адрес с полной цепочкой: Telegram
   не открывает Mini App с самоподписанным или просроченным сертификатом.
3. Домен Mini App в BotFather: `/mybots` → бот → Bot Settings → Configure Mini
   App → домен, совпадающий с хостом `PORTAL_TELEGRAM_WEBAPP_URL`. Через API
   этот шаг не выполняется.

Без третьего шага профиль применяется частично: в логе
`menu_button was not applied by Telegram`, кнопки `web_app` отвергаются, а
сообщения приходят без кнопки кабинета. Решения по подтверждениям при этом
доставляются.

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

`PORTAL_ENDPOINT_HOST` нужен, пока ни у одного интерфейса не задано поле
«Сервер»: без обоих значений портал не может собрать клиентский `.conf`.

`approver.env`:

```text
PORTAL_DB_DSN_FILE=/etc/portalawg3/db.dsn
PORTAL_TELEGRAM_BOT_TOKEN_FILE=/etc/portalawg3/telegram.token
PORTAL_TELEGRAM_WEBAPP_URL=https://vpn.example.com/tma
PORTAL_PUBLIC_URL=https://vpn.example.com
```

`PORTAL_PUBLIC_URL` нужен не только ссылкам в сообщениях: без него
`POST /peers/{id}/config-links` и сброс пароля ссылкой отвечают 409. Токен
читают оба процесса: портал проверяет `initData`, approver отправляет
сообщения.

Полный разбор переменных — в [docs/INSTALL.md](../docs/INSTALL.md). Настройка
бота, режимов подтверждения и Mini App — в
[docs/TELEGRAM.md](../docs/TELEGRAM.md).
