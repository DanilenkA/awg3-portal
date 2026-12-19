# Установка HA-контура из бандла

[English](en/HA-INSTALL.md) · Русский

Руководство для администратора, который ставит две ноды портала за
Angie с общим PostgreSQL. Одиночная установка — [INSTALL.md](INSTALL.md); она
не требует `portal-agent`, keepalived и VIP. Топология и границы —
[HA-TOPOLOGY.md](HA-TOPOLOGY.md), эксплуатация — [HA-RUNBOOK.md](HA-RUNBOOK.md).

Проверенная комбинация: Ubuntu 24.04, systemd, nftables, PostgreSQL 18,
Angie/nginx-совместимый конфиг, keepalived 2.2. Другие версии не проверялись.

## 1. Что лежит в HA-бандле

`portalawg3-<версия>-ha-bundle.tar.gz`, внутри каталог
`portalawg3-<версия>-ha/`:

| Путь | Назначение | Куда ставить |
| --- | --- | --- |
| `bin/portal`, `bin/approver` | те же бинари, что в single-бандле | `/opt/portalawg3/releases/<версия>/bin/` |
| `bin/amneziawg-go` | userspace-демон AmneziaWG | туда же |
| `bin/portal-agent` | привилегированная служба узла | `/opt/portalawg3/releases/<версия>/bin/` |
| `frontend/` | собранный SPA | `/opt/portalawg3/frontend/` |
| `deploy/env.example` | переменные портала | образец для `/etc/portalawg3/portal.env` |
| `deploy/portalawg3.service` | юнит портала | `/etc/systemd/system/` |
| `deploy/portalawg3-approver.service` | юнит бота | `/etc/systemd/system/` |
| `deploy/portalawg3-agent.service` | юнит агента | `/etc/systemd/system/` |
| `deploy/portalawg3-update-check.*` | ежедневная проверка источника релизов | `/etc/systemd/system/` |
| `deploy/ha/` | keepalived, Angie, inventory, host-shim | `/usr/local/share/portalawg3/deploy/ha/` или рядом с распакованным бандлом |
| `deploy/telegram-bot.yaml`, `deploy/bot/avatar.png` | профиль бота | `/usr/local/deploy/` |
| `docs/HA-*.md` | эта документация | `/usr/local/share/portalawg3/docs/` |

Чего в бандле нет: `secret.key`, `db.dsn`, токена бота, приватного ключа
релиза, сертификатов, паролей PostgreSQL и IdP. Всё это администратор кладёт на
ноду сам. `release-key.asc` лежит рядом с архивом в `dist/`, а не внутри него.

## 2. Требования

| Компонент | Требование |
| --- | --- |
| Ноды | две VM/железных узла, Ubuntu 24.04, systemd, nftables, `/dev/net/tun` |
| Портал | одинаковая версия и схема на обеих нодах |
| PostgreSQL | **HA PostgreSQL обязателен для production**: Patroni 3+ с etcd и HAProxy writer `:5432` (или managed HA-кластер). Один PostgreSQL — только тестовый контур: он единая точка отказа. Портал получает только DSN; бэкап, failover, кворум и мониторинг БД — ответственность заказчика |
| PgBouncer | не поддерживается: transaction pooling ломает `LISTEN` и session advisory locks; нужен прямой DSN до PostgreSQL |
| `PORTAL_SECRET_KEY` | один и тот же ключ на обеих нодах; при расхождении нода не стартует |
| Схема | в диапазоне `RELEASE.json`; `PORTAL_SCHEMA_MAX` не выше потолка бинаря. Бандл 1.6.1 требует схему 33: миграция `00033` (`peers.extra_endpoint`, CHECK с approval) вошла в 1.6.0, в 1.6.1 новых миграций нет; `portal migrate` поднимает `cluster_meta.schema.max` |
| NTP | синхронизация обеих нод; дрейф больше TTL/3 — красный статус |
| Control-сеть | VRRP и `ip rule` по отдельному интерфейсу, не по клиентскому |
| Общее хранилище | один путь к артефактам на обеих нодах (позже S3) |
| Power fence | IPMI/Proxmox у заказчика; без него split-brain не закрыт. Softdog — локальный watchdog, не замена fence (см. §7) |
| NLB/DNS | web-вход — Angie/NLB с двумя upstream или Cloudflare Tunnel (`cloudflared`); внешний и внутренний входы могут работать одновременно на одном публичном hostname; UDP-путь до data VIP — port mapping, port forward или nftables заказчика. Портал этот путь не проверяет |

Порты: `8080/tcp` портала — только внутренняя сеть; IP protocol 112 (VRRP) —
control; UDP-порты интерфейсов — наружу только через data VIP; `5432/tcp` —
только к HAProxy, без PgBouncer.

## 3. Подготовка обеих нод

```bash
sudo useradd --system --home /var/lib/portalawg3 \
  --shell /usr/sbin/nologin portalawg3
sudo install -d -m 0750 -o root -g portalawg3 /etc/portalawg3
sudo install -d -m 0755 -o root -g root /opt/portalawg3/releases
sudo install -d -m 0755 -o root -g root /opt/portalawg3/frontend
sudo install -d -m 0755 -o root -g root /usr/local/deploy
sudo install -d -m 0755 -o root -g root /usr/local/lib/portalawg3
sudo install -d -m 0700 -o portalawg3 -g portalawg3 /var/lib/portalawg3
sudo install -d -m 0700 -o root -g root /var/lib/portalawg3-agent
sudo install -d -m 0750 -o root -g portalawg3 /run/portalawg3
```

Секреты кладутся с режимом `0600` и владельцем `portalawg3`:

```bash
sudo install -m 0600 -o portalawg3 -g portalawg3 db.dsn /etc/portalawg3/db.dsn
sudo install -m 0600 -o portalawg3 -g portalawg3 secret.key /etc/portalawg3/secret.key
sudo install -m 0600 -o portalawg3 -g portalawg3 telegram.token /etc/portalawg3/telegram.token
sudo install -m 0644 -o root -g root release-key.asc /etc/portalawg3/release-key.asc
```

`portal.env` и `approver.env` — `0600 root:root`: их читает systemd до сброса
прав. Остальные секреты читает сам портал под `portalawg3`; `ReadSecretFile`
требует режим `0600`, а файл `root:root` процесс открыть не сможет. `agent.env`
— `0640 root:portalawg3`, секретов в нём нет.

`portal-agent` работает от root с ограниченным набором capabilities
(`CAP_NET_ADMIN`, `CAP_NET_RAW`, `CAP_CHOWN`, `CAP_DAC_OVERRIDE`,
`CAP_FOWNER`) и управляет TUN, DNAT/SNAT, nftables-шимом и маршрутизацией.
`portalawg3` имеет `CAP_NET_ADMIN`/`CAP_NET_RAW` для firewall-менеджера
(nftables stage 2), но DNAT/SNAT и маршрутами не управляет.

`secret.key` генерируется один раз и копируется на обе ноды. Без него приватные
ключи пиров в базе не прочитать; бэкап ключа обязателен.

## 4. Установка бинарей и юнитов

```bash
tar -xzf portalawg3-<версия>-ha-bundle.tar.gz
cd portalawg3-<версия>-ha
sha256sum -c SHA256SUMS
bin/portal -version
bin/portal-agent -version
```

Ожидается одна версия в обоих выводах и `protocol 1` у агента. Подпись
проверяется по `SHA256SUMS.sig` и `release-key.asc` из `dist/`:

```bash
gpg --import /path/to/dist/release-key.asc
gpg --verify /path/to/dist/SHA256SUMS.sig /path/to/dist/SHA256SUMS
```

Раскладка:

```bash
VER=<версия>
sudo install -d -m 0755 /opt/portalawg3/releases/$VER/bin
sudo install -m 0755 bin/portal bin/approver bin/amneziawg-go bin/portal-agent \
  /opt/portalawg3/releases/$VER/bin/
sudo rm -rf /opt/portalawg3/frontend/*
sudo cp -a frontend/. /opt/portalawg3/frontend/
sudo find /opt/portalawg3/frontend -type d -exec chmod 0755 {} +
sudo find /opt/portalawg3/frontend -type f -exec chmod 0644 {} +

sudo install -m 0644 deploy/portalawg3.service deploy/portalawg3-approver.service \
  deploy/portalawg3-agent.service deploy/portalawg3-update-check.service \
  deploy/portalawg3-update-check.timer /etc/systemd/system/
sudo install -d -m 0755 /usr/local/share/portalawg3
sudo cp -a deploy /usr/local/share/portalawg3/deploy
sudo cp -a docs /usr/local/share/portalawg3/docs

sudo ln -sfn /opt/portalawg3/releases/$VER/bin/portal /usr/local/bin/portal
sudo ln -sfn /opt/portalawg3/releases/$VER/bin/approver /usr/local/bin/approver
sudo ln -sfn /opt/portalawg3/releases/$VER/bin/amneziawg-go /usr/local/bin/amneziawg-go
sudo ln -sfn /opt/portalawg3/releases/$VER/bin/portal-agent /usr/local/bin/portal-agent
sudo systemctl daemon-reload
```

Симлинк `portal-agent` обязателен: юнит запускает
`/usr/local/bin/portal-agent`, а не файл в каталоге релиза.

## 5. Конфигурация портала

`/etc/portalawg3/portal.env` собирается из `deploy/env.example`. Минимум для
HA-ноды A:

```dotenv
PORTAL_HTTP_ADDR=192.0.2.11:8080
PORTAL_METRICS_ADDR=127.0.0.1:9090
PORTAL_DB_DSN_FILE=/etc/portalawg3/db.dsn
PORTAL_SECRET_KEY_FILE=/etc/portalawg3/secret.key
PORTAL_SPA_DIR=/opt/portalawg3/frontend

PORTAL_HA_ENABLED=true
PORTAL_WEB_INGRESS=vip
PORTAL_NODE_ID=node-a
PORTAL_HA_PEERS=node-b
PORTAL_HA_LEASE_TTL=30s
PORTAL_HA_RENEW_INTERVAL=10s
PORTAL_HA_STATUS_STALE_AFTER=30s
PORTAL_HA_DRAIN_DELAY=15s
PORTAL_HA_AGENT_SOCKET=/run/portalawg3/agent.sock
PORTAL_HA_HEALTH_DIR=/run/portalawg3/health
PORTAL_HA_VIP_WEB=192.0.2.10
PORTAL_HA_VIP_DATA=198.51.100.10
PORTAL_SCHEMA_MAX=32
PORTAL_UPDATE_URL=
```

На ноде B меняются `PORTAL_HTTP_ADDR`, `PORTAL_NODE_ID=node-b` и
`PORTAL_HA_PEERS=node-a`. Остальное совпадает. `PORTAL_HA_VIP_DATA` — внутренний
VIP data plane; путь до него обеспечивает заказчик.
`PORTAL_HA_STATUS_STALE_AFTER` — возраст опубликованного runtime, после
которого другие ноды показывают `stale`; значение должно быть больше
`PORTAL_HA_RENEW_INTERVAL`.

### Режимы web-входа

`PORTAL_WEB_INGRESS` выбирает, как клиенты входят в панель:

| Режим | Требования | Поведение |
| --- | --- | --- |
| `vip` (по умолчанию) | `PORTAL_HA_VIP_WEB` обязателен | VIP двигает keepalived, портал показывает адрес на экране «Кластер» |
| `nlb` | web VIP не нужен; если задан — это адрес NLB | внешний балансировщик ходит на адреса нод, портал показывает режим и адрес входа |
| `cloudflared` | `PORTAL_HTTP_ADDR` только loopback; web VIP пуст | панель слушает loopback, наружу выходит только коннектор туннеля |
| `loopback` | `PORTAL_HTTP_ADDR` только loopback; web VIP пуст | панель слушает loopback, внешнего входа нет |

Без переменной действует `vip`: установка 1.2.0 продолжает работать без
изменений. В `cloudflared` и `loopback` портал не стартует с `0.0.0.0` или
адресом ноды в `PORTAL_HTTP_ADDR` — это validation error, а не предупреждение.
Для `cloudflared` добавьте loopback коннектора в `PORTAL_TRUSTED_PROXIES`
(например `127.0.0.1/32`), иначе в аудите останется адрес коннектора, а не
клиента. `PORTAL_PUBLIC_URL` задаёт адрес, который открывают пользователи, и
работает во всех режимах.

**Cloudflare Tunnel.** В режиме `cloudflared` портал слушает только loopback;
на каждой ноде `cloudflared` публикует один внешний hostname и проксирует в
`http://127.0.0.1:8080`. TLS завершается на стороне Cloudflare. В
`PORTAL_TRUSTED_PROXIES` добавьте `127.0.0.1/32` и `::1/128` для локального
коннектора; для коннектора в контейнере — его адрес или узкую подсеть. Туннель
не должен проксировать `/metrics`.

**Cloudflare Tunnel + Angie/NLB одновременно.** Внутренний контур может
одновременно работать через Angie/NLB на том же публичном hostname: внешний
DNS ведёт на Cloudflare и `cloudflared`, внутренний split-horizon DNS — на
Angie/NLB. Angie ставится на каждой ноде, слушает внутренний адрес и проксирует
в тот же `127.0.0.1:8080`, а NLB балансирует между Angie обеих нод. В
`PORTAL_WEB_INGRESS=cloudflared` портал остаётся на loopback;
`PORTAL_TRUSTED_PROXIES` перечисляет loopback-адреса Angie и `cloudflared`. Если
NLB ходит напрямую в портал, используйте режим `nlb` с адресом ноды в
`PORTAL_HTTP_ADDR`, а `cloudflared` направьте на тот же адрес и добавьте
источник коннектора в доверенные proxy.

`approver.env` получает те же `PORTAL_DB_DSN_FILE`, токен бота, публичный URL,
`PORTAL_HA_ENABLED=true`, `PORTAL_NODE_ID` (свой на каждой ноде),
`PORTAL_HA_PEERS` и `PORTAL_APPROVER_METRICS_ADDR=127.0.0.1:9101`. Без
`PORTAL_HA_ENABLED` approver не берёт роль лидера и второй экземпляр снова
начнёт polling. Approver — singleton: лидерство определяется строкой
`role_leases` с TTL, а не session advisory lock. Второй экземпляр ждёт истечения
lease и забирает роль с `epoch+1`; advisory lock ускоряет только штатную
передачу.

`PORTAL_UPDATE_URL` указывает на каталог с `SHA256SUMS`, подписью и архивами.
Пусто выключает проверку и update-эндпоинты. Автоустановка выключена: установку
запускает администратор.

## 6. Конфигурация portal-agent

`/etc/portalawg3/agent.env` (режим `0640 root:portalawg3`):

```dotenv
PORTAL_HA_NETWORK_CONFIG=/etc/portalawg3/ha-network.yml
PORTAL_NODE_ID=node-a
PORTAL_AGENT_CLIENT_UID=1001
PORTAL_AGENT_LOG_LEVEL=info
```

`PORTAL_AGENT_CLIENT_UID` — uid пользователя `portalawg3` (`id -u portalawg3`).
Агент создаёт сокет для этого uid и отказывает всем остальным. Остальные пути
имеют значения по умолчанию из `deploy/ha/agent.env.example`.

Inventory `/etc/portalawg3/ha-network.yml` собирается из
`deploy/ha/network.example.yml`:

```bash
sudo install -m 0640 -o root -g portalawg3 ha-network.yml \
  /etc/portalawg3/ha-network.yml
```

Один блок — один демон и один UDP-порт. На ноде B меняются `primary_ip` и
адреса VIP, если они привязаны к узлу; набор интерфейсов и портов совпадает.

```bash
sudo -u portalawg3 test -r /etc/portalawg3/ha-network.yml
sudo systemctl enable --now portalawg3-agent
systemctl status portalawg3-agent --no-pager
sudo ss -xl | grep agent.sock
```

Агент должен запуститься до портала: юнит содержит
`Before=portalawg3.service`, а `ExecStartPost` ждёт появления сокета до 10 с.
Если агент не стартует, портал в HA-режиме не поднимется.

## 7. keepalived

```bash
sudo install -m 0755 deploy/ha/keepalived/notify-state.sh.example \
  /etc/keepalived/notify-state.sh
sudo install -m 0755 deploy/ha/agent-health/portal-health-check.sh.example \
  /usr/local/lib/portalawg3/portal-health-check.sh
sudo install -m 0644 deploy/ha/keepalived/keepalived.conf.example \
  /etc/keepalived/keepalived.conf
sudo install -d -m 0755 /run/portalawg3/keepalived
sudo keepalived -t -f /etc/keepalived/keepalived.conf
```

Перед запуском замените `192.0.2.x`, `198.51.100.x`, `203.0.113.x`, имена
интерфейсов (`eth0`, `eth1`, `eth2`) и `router_id` на реальные. На ноде B
`router_id` другой, `unicast_src_ip` — адрес ноды B, `unicast_peer` — адрес
ноды A; VIP-адреса те же.

Правило 1.4.0: один `vrrp_instance` на адрес, `virtual_router_id` уникален в
L2-сегменте, `virtual_ipaddress` — на uplink группы. Если один адрес обслуживают
несколько интерфейсов, у них всё равно один инстанс и один lease-маркер. Держите
таблицу `VIP → VRID → instance`; `make test-ha-templates` проверяет, что в
примере нет двух инстансов с одним VRID или одним адресом.

```bash
sudo systemctl enable --now keepalived
ip -brief address show
```

На MASTER видны VIP; на BACKUP их нет. `notify_fifo` создаёт keepalived;
каталог `/run/portalawg3/keepalived` должен существовать до старта (егосоздаёт юнит агента, но при ручном запуске проверьте).

Шаблон содержит один `vrrp_instance` на интерфейс/data-VIP. Lease-скрипт не
имеет `weight`: с нулевым весом keepalived уходит в FAULT после `fall` отказов,
а `init_fail` держит его в FAULT до первого свежего `lease-<vip>.ok`. Поэтому
адрес не появляется на ноде без подтверждённого lease. `dataplane-<vip>.ok` —
только подсказка приоритета (`weight 10`); он не заменяет lease.

**Web-вход и data-VIP — разные пути.** Режим выбирает `PORTAL_WEB_INGRESS`.
Production web обычно `nlb`: один URL/vhost, TLS на NLB, два upstream на ноды
`:8080`, параллельные HTTP-запросы. Web VIP для этой схемы не нужен; если
`PORTAL_HA_VIP_WEB` задан, это ожидаемый адрес входа (например, внутренний
адрес NLB), и экран «Кластер» подписывает его как адрес NLB, а не как VIP.
Если установка использует keepalived-адрес для web, это режим `vip` с
отдельным `vrrp_instance` вне lease-правила. UDP пиров идёт только на data
VIP: NLB port mapping, router port forward или Proxmox nftables — это
транспорт/NAT, не web-LB.

Для второго интерфейса добавьте второй `vrrp_instance` с его собственным
`vrrp_script` и одним `virtual_ipaddress`. Тот же VIP пропишите в интерфейсе
через панель (`Data VIP`) и в `vips` его записи в `/etc/portalawg3/ha-network.yml`
на обеих нодах. Один интерфейс несёт один data VIP. VIP может быть в другой
подсети, чем upstream; внешнее устройство мапит порт на VIP, а не на адрес
ноды. VIP — собственность portalawg3: двигает его только portalawg3
(автоматически в disaster или через Web UI: update/reboot/drain/failover);
внешнего control-плана для VIP нет.

Группа размещения (1.4.0) держит набор интерфейсов на одной ноде, не создавая
общего адреса. Если интерфейс входит одновременно в группу data VIP и в группу
размещения, пересечение разрешено: ноды объединяют обе группы в один lease-unit,
и всех их членов обслуживает одна нода, включая интерфейсы, которых нет в
текущем диалоге. Панель предупреждает об этом в обоих диалогах до preflight и
submit; запрета на пересечение нет, но состав стоит выбирать с учётом
объединения.

### Fence и softdog

`softdog` — локальный watchdog: перезагружает зависшую ноду, если ядро перестало
отвечать. Он не заменяет power fence и не закрывает network partition: при
разрыве сети обе ноды живы, и softdog не срабатывает.

Рекомендация (решение о включении ещё не принято): softdog + lease/FAULT как
дополнительный слой, power fence (IPMI/Proxmox) — для строгого split-brain.
Пока power fence нет, на время partition возможны два data plane; lease снижает
риск, но не устраняет.

## 8. Angie

```bash
sudo install -d -m 0755 /etc/angie
sudo install -m 0644 deploy/ha/angie/portal-upstream.conf.example \
  /etc/angie/angie.conf
sudo angie -t -c /etc/angie/angie.conf
sudo systemctl enable --now angie
```

Пример — полный конфиг с `listen 8080` и двумя upstream. TLS терминирует NLB
заказчика; чтобы терминировать его на Angie, раскомментируйте `listen 443 ssl`
и пути к сертификатам. `max_fails=1 fail_timeout=10s` — пассивная проверка,
`proxy_buffering off` и `proxy_read_timeout 1h` — для SSE. В схеме с
одновременным Cloudflare Tunnel Angie на каждой ноде слушает внутренний адрес
(не loopback-порт портала) и проксирует в `127.0.0.1:8080`; заголовки клиента
Angie перезаписывает значением `$remote_addr`, а не `$proxy_add_x_forwarded_for`.

Если Angie не установлена, тот же файл проверяется `nginx -t` (Angie —
форк nginx с общим языком конфигурации). Для production используйте Angie.

## 9. PostgreSQL, Patroni и HAProxy

HA PostgreSQL обязателен для production. Один PostgreSQL — только тестовый
контур: он единая точка отказа; доступность 99,9% на таком контуре не
гарантируется (99,9% — прогнозируемая оценка при нормальной эксплуатации с HA
PostgreSQL, power fence, проверенным путём до data VIP и исправным web-входом).
Портал получает только DSN; бэкап, failover, кворум и мониторинг БД —
ответственность заказчика или инфраструктурной команды.

Требования к контуру:

1. Patroni 3+ с etcd, `synchronous_mode` и watchdog `required`. Без sync
   standby RPO больше нуля; без watchdog возможны два primary.
2. HAProxy writer `:5432` с health по Patroni `/primary` (не `/master`:
   `/master` — фактический alias, а не документированный контракт).
3. `timeout client/server` ≥ 60 с; для lock/listen backend — 1 ч; TCP keepalive
   включён; `on-marked-down shutdown-sessions`.
4. Прямое подключение для `LISTEN` и lease. PgBouncer не поддерживается:
   transaction pooling ломает `LISTEN` и session advisory locks, session
   pooling продуктом не проверялся.
5. Health HAProxy на VIP: VIP не должен оставаться на ноде с мёртвым HAProxy.

DSN портала:

```text
postgres://portalawg3@192.0.2.20:5432/portalawg3?sslmode=verify-full&target_session_attrs=read-write
```

Пароль — в `db.dsn` (режим `0600`) или в `PORTAL_DB_DSN_FILE`; в `portal.env`
пароль не пишется. DSN должен идти прямо в PostgreSQL или HAProxy, без
PgBouncer.

## 10. Порядок запуска

1. PostgreSQL, Patroni, HAProxy — writer отвечает.
2. `portalawg3-agent` — сокет доступен.
3. `portalawg3` — `/readyz` 200.
4. `portalawg3-approver` — лидер выбрался.
5. keepalived — VIP появился на одной из нод.
6. Angie — upstream видит обе ноды.

```bash
for unit in portalawg3-agent portalawg3 portalawg3-approver keepalived angie; do
  systemctl is-active "$unit"
done
curl -fsS http://192.0.2.11:8080/healthz
curl -fsS http://192.0.2.11:8080/readyz
```

Проверка кластера (нужна сессия администратора):

```bash
curl -fsS -H "Cookie: portalawg3_session=..." http://192.0.2.11:8080/cluster
```

Ожидается `mode: ha`, обе ноды `online`, одна владеет интерфейсами, вторая —
standby. `GET /cluster` показывает VIP, роли и операции.

## 11. Проверка двух нод

| Проверка | Ожидание |
| --- | --- |
| `GET /cluster` на обеих нодах | одинаковый список узлов, `mode: ha` |
| `/readyz` на обеих | 200 до drain |
| data VIP на MASTER | `ip -brief address` показывает VIP каждого интерфейса |
| data VIP на BACKUP | VIP отсутствует |
| web-вход | NLB отдаёт один URL; оба upstream отвечают на `:8080` |
| lease | у интерфейса один владелец, `epoch` растёт при переезде |
| реальный статус | обе ноды и VIP показывают одинаковые `running/pid/port/peers`, `stale=false` |
| остановка агента на владельце | через `PORTAL_HA_STATUS_STALE_AFTER` статус `stale`, `running=false`, причина с возрастом; после старта агента stale снят |
| схема | после `portal migrate` `cluster_meta.schema.max` равен применённой схеме |
| handshake | клиент подключается через data VIP, трафик идёт |
| SSE | `/events` на обеих нодах, события между нодами ходят |
| drain | `POST /cluster/nodes/{id}/drain` → 503, затем закрытие SSE; undrain возвращает |
| failover | остановка владельца → VIP и lease переезжают, handshake восстанавливается |

Полный чек-лист, статус и измерения — [HA-ACCEPTANCE.md](HA-ACCEPTANCE.md).

### Обновление через Web UI

Агент 1.5.4 ставит релиз в `/opt/portalawg3/releases/<версия>/bin/...` с
явными правами `0755`/`0644` и при ошибке старта или `/readyz` возвращает
предыдущий релиз. Первый переход на 1.5.4 со старого агента 1.5.2/1.5.3
выполняется установкой `portal-agent` и unit из HA-бандла 1.5.4 по разделу
«Обновление portal-agent» в [HA-UPGRADE.md](HA-UPGRADE.md). Ручной Web UI-откат
поддерживает плоскую раскладку `releases/<версия>/bin/...`; вложенный релиз
старой установки доступен только для автоматического отката при неудачном
обновлении.

## 12. Переход с single на HA

1. Снять дамп базы и `secret.key`; остановить одиночный портал.
2. Установить HA-бандл на первую ноду по этому руководству, но
   `PORTAL_HA_ENABLED=true` и `PORTAL_NODE_ID=node-a`.
3. Убедиться, что интерфейсы поднялись как standby; lease ещё не взят.
4. Установить вторую ноду, проверить `GET /cluster`.
5. Перевести интерфейсы на HA-владельца через `POST /interfaces/{id}/failover`
   или дать lease истечь; проверить handshake.
6. Включить keepalived и Angie, только когда обе ноды отвечают.

Портал не переносит данные и не меняет схему при переходе: используется та же
база. Одиночный профиль остаётся рабочим, пока `PORTAL_HA_ENABLED=false`.

## 13. Отказы

| Симптом | Причина | Действие |
| --- | --- | --- |
| Портал не стартует: `PORTAL_NODE_ID` | HA включён без id или id `local` | задать стабильный id, не `local` |
| Портал не стартует: agent socket | агент не запущен или uid не совпал | `systemctl status portalawg3-agent`, `PORTAL_AGENT_CLIENT_UID` |
| Портал не стартует: canary | `secret.key` другой | вернуть общий ключ на обе ноды |
| Портал не стартует: `schema.max` | миграция применена, потолок не поднят | `portal migrate` поднимает `cluster_meta.schema.max`; старый бинарь на новой схеме не стартует |
| VIP не переезжает | маркеры stale, keepalived не видит FIFO | `keepalived -t`, `ls -l /run/portalawg3/health`, журнал keepalived |
| Два MASTER | разрыв L2/control-сети | внешний power fence; softdog partition не закрывает; проверить unicast и firewall для IP protocol 112 |
| Нет SSE между нодами | PgBouncer или оборванный `LISTEN` | прямой DSN, журнал `change listener` |
| `readyz` 503 после drain | нода в `draining` | `POST .../undrain` |
| `undrain` завершился `failed 5 % node_offline` | гонка undrain с heartbeat: sweep увидел ноду не в `online` | повторить undrain через 20–60 с. Перезапуск `portalawg3` не помогает: процесс сохраняет операторский `draining` при старте. SQL — не штатный путь |
| Статус `stale`, `running=false` | владелец не публикует runtime: агент остановлен, строки нет или чужой epoch | проверить агент и lease владельца, `PORTAL_HA_STATUS_STALE_AFTER`; см. [HA-RUNBOOK.md](HA-RUNBOOK.md) |
| `sendmmsg: operation not permitted` на владельце | гонка активации: reservation-маркер поднимает VIP раньше DNAT-шима и демона, пакет клиента создаёт conntrack без DNAT, ответ после SNAT падает на `__nf_conntrack_confirm` clash. Закрыто в 1.2.0 и подтверждено живым клиентом во время failover: агент ставит шим до старта демонов и снимает conntrack-записи окна активации | проверить `nft list table inet awgportal_shim`, `conntrack -L` и строку агента `conntrack entries of the activation window were removed` |
| Обновление не идёт | нода владелец, лидер approver или единственная онлайн | выбрать standby, см. [HA-UPGRADE.md](HA-UPGRADE.md) |

## 14. Безопасность

- В бандле нет секретов: только `*.example`-шаблоны. При установке пароли,
  токены и ключи кладутся отдельно с режимом `0600` и владельцем `portalawg3`;
  `portal.env`/`approver.env` — `0600 root:root`, `agent.env` —
  `0640 root:portalawg3`.
- `secret.key` один на обе ноды и не попадает в бандл, артефакты и логи.
- `portal-agent` работает от root с ограниченным набором capabilities и
  управляет TUN, DNAT/SNAT, nftables-шимом и маршрутами; `portalawg3` имеет
  `CAP_NET_ADMIN`/`CAP_NET_RAW` только для firewall-менеджера и DNAT/SNAT не
  управляет. Юнит агента включает `NoNewPrivileges`, `ProtectSystem=strict`,
  `ReadWritePaths` для releases/SPA/симлинков, `ProtectHome=read-only`,
  `RestrictNamespaces`, `RestrictAddressFamilies` и `UMask=0077`.
- Сокет агента — `0600`, uid портала проверяется через `SO_PEERCRED`.
- Публичный ключ релиза (`release-key.asc`) лежит на ноде, приватный ключ
  подписи — только у владельца релиза.
- Документация и шаблоны используют documentation-диапазоны адресов; реальные
  адреса и пароли в репозиторий не попадают.
