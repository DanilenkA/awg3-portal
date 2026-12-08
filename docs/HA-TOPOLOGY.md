# HA-топология portalAWG3

Документ описывает контур, который собирается из
`portalawg3-<версия>-ha-bundle.tar.gz`. Установка — [HA-INSTALL.md](HA-INSTALL.md),
обновление — [HA-UPGRADE.md](HA-UPGRADE.md), агент — [HA-AGENT.md](HA-AGENT.md),
эксплуатация — [HA-RUNBOOK.md](HA-RUNBOOK.md), приёмка —
[HA-ACCEPTANCE.md](HA-ACCEPTANCE.md). Одиночная установка описана в
[INSTALL.md](INSTALL.md) и HA-компонентов не требует.

## 1. Что входит в продукт

| Слой | Кто даёт | Что делает портал |
| --- | --- | --- |
| Две ноды портала, web/API active/active | продукт | сессии, лимиты, идемпотентность и SSE в PostgreSQL |
| Data plane active/backup, lease и `epoch` | продукт | один владелец интерфейса, второй узел ждёт |
| `portal-agent`: демоны, nftables, host NAT shim, policy routing | продукт | фиксированные операции по Unix-сокету |
| Data VIP, keepalived | продукт: portalawg3 владеет VIP и двигает его; keepalived исполняет | health/lease-маркеры, один VIP на интерфейс |
| Angie с двумя upstream | заказчик | пример конфигурации; портал её не генерирует |
| NLB web, публичный IP, BGP, DNS, путь до VIP | заказчик | ничего; путь до VIP не проверяет |
| HA PostgreSQL: Patroni + etcd + HAProxy + VIP | заказчик | writer-endpoint, переподключение, locks, `LISTEN` |
| Power fence, IPMI, Proxmox | заказчик | вызывает hook, показывает результат; сам не выключает узел |

Портал не управляет публичным IP, NLB, DNS и маршрутизаторами. Data VIP и data
plane — его зона; внешний путь до этого VIP — зона заказчика.

## 2. Схема

```text
        клиенты VPN                       браузер/API
             |                                 |
  port mapping заказчика:             NLB: TLS, один vhost
  NLB port mapping, router            два upstream, HTTP
  forward или Proxmox nftables                |
             |                        +-------+-------+
     data VIP (keepalived)            |               |
             |                   node-a:8080     node-b:8080
   +---------+---------+
 N1: agent, awg0..N  N2: agent
   +---- data plane ----+
   active/backup
   +---- PostgreSQL (Patroni/HAProxy/VIP) ----+
             approver leader (N1 или N2)
```

Обе ноды работают с одной базой. Web-слой active/active: запрос может прийти
на любую ноду. Data plane active/backup: интерфейс поднимает только владелец.
Web-путь и data-путь не пересекаются: NLB не видит UDP пиров, а data VIP не
участвует в web-балансировке.

## 3. Компоненты и порты

| Компонент | Где | Порт/сокет | Привилегии |
| --- | --- | --- | --- |
| `portal` | обе ноды | `8080/tcp` (loopback или внутренняя сеть) | БД; `CAP_NET_ADMIN`/`CAP_NET_RAW` для nftables firewall, без DNAT/маршрутов |
| `approver` | обе ноды, лидер один | исходящий HTTPS к Telegram | БД, токен бота |
| `portal-agent` | обе ноды | `/run/portalawg3/agent.sock` (0600) | root: `CAP_NET_ADMIN`, `CAP_NET_RAW`, `CAP_CHOWN`, `CAP_DAC_OVERRIDE`, `CAP_FOWNER`; TUN, DNAT/SNAT, nftables-шим, маршруты |
| Angie | обе ноды или отдельный узел | `8080/tcp` к порталу, `443/tcp` наружу | сеть, TLS |
| NLB web | контур заказчика | `443/tcp` наружу, два upstream `:8080` | заказчик |
| keepalived | обе ноды | VRRP (IP protocol 112), unicast по control-сети | сеть, VRRP |
| `amneziawg-go` | только владелец | UDP-порт интерфейса, например `63330` | через агент |
| PostgreSQL | контур заказчика | `5432/tcp` через HAProxy writer, без PgBouncer | — |
| Patroni REST | контур заказчика | `8008/tcp` | — |

Порты `8080` и `5432` не публикуются наружу. Наружу смотрит только NLB/Angie
заказчика. UDP-порты интерфейсов доступны только через data VIP. VRRP идёт по
отдельной control-сети, не по клиентской.

Роли `approver` и `background` — singleton'ы через строку `role_leases` с TTL:
она источник истины. Лидер на каждом тике проверяет владение (`Verify` по
`role + node_id + epoch`), продлевает lease (`Heartbeat`) и отпускает её
(`Release`) только со своим epoch; потеря строки или epoch даёт немедленный шаг
вниз и аудит `cluster.role.lost`. Session advisory lock остаётся только
ускорением штатной передачи: мёртвый backend может держать его часами, и
переезд это не блокирует.

## 4. Web/API active/active

- Production web-вход — NLB: один URL/vhost, TLS на NLB, два upstream на ноды
  `:8080`, параллельные HTTP-запросы. Отдельный VIP-web не нужен;
  `PORTAL_HA_VIP_WEB` — ожидаемый адрес web-входа для экрана «Кластер», портал
  его не программирует и не двигает. Если установка использует keepalived-адрес
  для web, это отдельный инстанс вне lease-правила.
- Обе ноды держат сессии, CSRF-ключ, лимиты входа и ключи идемпотентности в
  PostgreSQL; отдельная репликация между нодами не нужна.
- `pg_notify('portal_changes', ...)` и `LISTEN portal_changes` передают
  события SSE между нодами. Каждой ноде нужно прямое подключение к PostgreSQL.
- Angie использует два upstream и пассивные проверки. В community-версии нет
  активных проверок: `upstream_probe` — возможность PRO. Мёртвая нода
  замечается первым неудачным запросом, `max_fails=1 fail_timeout=10s`
  выводит её из ротации.
- Drain: нода отвечает `/readyz` 503, ждёт `PORTAL_HA_DRAIN_DELAY`, закрывает
  SSE и только затем HTTP-сервер. Это даёт Angie время убрать ноду.
- `proxy_next_upstream` не повторяет POST/PATCH (`non_idempotent` выключен):
  безопасный повтор делает клиент через `Idempotency-Key`.

## 5. Data plane active/backup

- Один интерфейс — один владелец. Владелец запускает `amneziawg-go`, применяет
  firewall, держит lease с `epoch` и VIP. Второй узел — standby без демонов.
- Захват lease идёт транзакцией с `pg_advisory_xact_lock` и `FOR UPDATE`;
  `epoch` увеличивается при каждой смене владельца.
- Перед `AddPeer`, `RemovePeer`, `Apply`, `Restart` и `Stop` владелец сверяет
  `epoch` с базой. Вырос — `fencing`, демоны останавливаются.
- Продление lease: раз в 10 с, TTL 30 с (safe). Один пропуск не страшен,
  два подряд позволяют второму узлу взять интерфейс.
- При недоступной базе владелец переходит в `unsafe`: демоны продолжают
  работать, изменения не применяются, новый владелец не появляется. Lease-маркер
  больше не обновляется, поэтому через окно свежести keepalived уходит в FAULT и
  снимает VIP. Адрес без подтверждённого lease не держится.
- У каждого интерфейса свой data VIP (`Interface.vipAddress`), один адрес на
  интерфейс; интерфейсы без личного адреса делят общий `PORTAL_HA_VIP_DATA`.
  Явный адрес не может совпасть с effective-адресом другого интерфейса
  (личным или общим default), пересечения с tunnel-подсетями отклоняются API.

### Статус и наблюдаемость

- Владелец лизы публикует реальный runtime интерфейса в
  `interface_node_state`: `running`, `pid`, `listen_port`, `peer_count`,
  `vip`, `lease_epoch`. Время наблюдения `runtime_observed_at` ставит
  PostgreSQL, а не часы ноды.
- Любая нода, включая standby, читает строку владельца лизы. Свой сохранённый
  `interfaces.status` больше не подменяет состояние в HA.
- `stale` ставится, когда строки нет, `lease_epoch` строки не совпадает с
  epoch лизы или наблюдение старше `PORTAL_HA_STATUS_STALE_AFTER` (по
  умолчанию 30 с). При stale runtime нулевой, `running=false`, в
  `staleReason` — причина.
- SSE публикует `cluster`, `interfaces` и `nodes` при изменении runtime.
  Переход в `stale` отдельного события не имеет: писать в этот момент некому,
  поэтому панель показывает его 15-секундным fallback-опросом.

## 6. VIP и keepalived

| Путь | Назначение | Кто двигает |
| --- | --- | --- |
| NLB web | терминация WebUI: один URL/vhost, TLS, два upstream `node:8080` | заказчик (NLB); VIP на нодах не нужен |
| data VIP | UDP-порты интерфейсов | portalawg3 через keepalived, по lease и dataplane-маркерам, по одному VIP на интерфейс |
| внешний port mapping | доставка UDP до data VIP: NLB port mapping, router port forward, Proxmox nftables | заказчик; owner не выбирает |

- VIP — собственность portalawg3: двигает его только portalawg3,
  автоматически в disaster-сценариях или через Web UI (update/reboot/drain/
  failover). Внешнего control-плана для VIP нет. NLB, роутер и Proxmox только
  мапят порт на VIP.
- VIP может быть в другой подсети, чем upstream; upstream может быть без VIP.
  Внешнее устройство мапит порт на VIP, а не на адрес ноды.
- Портал пишет `lease-<vip>.ok` после продления lease и снимает маркер при
  потере lease, fencing, drain или остановке.
- `portal-agent` пишет `dataplane-<vip>.ok`, пока живы демоны, link UP, UDP-порт
  слушает и VIP присутствует на узле.
- `vrrp_script` проверяет свежесть маркеров. `--lease` берёт окно из
  `PORTAL_HA_RENEW_INTERVAL` (два интервала, по умолчанию 20 с), `dataplane` —
  15 с.
- Lease-скрипт идёт без `weight`: нулевой вес означает FAULT после `fall`
  отказов, а не понижение приоритета. `init_fail` держит инстанс в FAULT до
  первого свежего маркера, поэтому VIP не поднимается на старте. `dataplane`
  остаётся подсказкой приоритета (`weight 10`, база 90).
- `notify_fifo` читает `portal-agent`; переходы MASTER/BACKUP/FAULT видны на
  экране «Кластер». `notify-state.sh` только пишет в лог и не трогает сервисы.
- VRRP идёт unicast по control-сети (`unicast_src_ip`/`unicast_peer`), не по
  клиентской. Один `vrrp_instance` — один интерфейс и один data VIP; несколько
  интерфейсов дают несколько инстансов.
- VIP не должен оставаться на ноде с мёртвым HAProxy: health HAProxy — внешняя
  роль. Без неё портал теряет БД, хотя Patroni жив.

### Fence: softdog и power fence

`softdog` — локальный watchdog: перезагружает зависшую ноду, если ядро перестало
отвечать. Он не заменяет power fence и не закрывает network partition: при
разрыве сети обе ноды живы, и softdog не срабатывает.

Рекомендация: softdog + lease/FAULT как дополнительный слой, power fence
(IPMI/Proxmox) — для строгого split-brain. Решение о включении принимает
администратор. Split-brain VRRP при разрыве L2 не исключён: кворума на двух
нодах нет. Lease снижает риск двух data plane, но без power fence риск
остаётся.

## 7. Policy routing и NAT shim

Для каждого интерфейса агент задаёт `fwmark`, номер таблицы и маршруты
peer-сетей. Правило `ip rule` по метке отправляет трафик клиента в нужный TUN,
а не в default маршрут узла.

```text
ip rule add fwmark 20011 lookup 20011 priority 20011
ip route add 10.88.0.0/24 dev awg-a table 20011
```

NAT shim живёт в таблице `nftables` `awgportal_shim` только на владельце:
DNAT `VIP:port` на `primary_ip:port`, SNAT обратного потока. Клиент видит VIP,
а не адрес узла. Счётчики правил агент отдаёт порталу; экран «Кластер»
показывает их как наблюдение, а не как управление.

Политика портала (зоны и правила) — отдельная таблица `inet awgportal`. Она
тоже принадлежит только владельцу: при потере lease и fence после drain, при
stop/retire интерфейса портал снимает таблицу, если на узле не осталось ни
одного активного интерфейса. Пока хотя бы один интерфейс жив, таблица
остаётся, чтобы не потерять его правила; чужие и shared-таблицы cleanup не
трогает. После reboot таблица не восстанавливается: её ставит только owner.

Примеры: `deploy/ha/host-shim/README.md` и
`deploy/ha/host-shim/nftables.example`. Руками правила не настраивают: агент
пересобирает их при `activate` и снимает при `deactivate`.

## 8. PostgreSQL: Patroni, HAProxy и VIP

HA PostgreSQL обязателен для production. Один PostgreSQL — только тестовый
контур: он единая точка отказа. Портал получает только DSN; бэкап, failover,
кворум и мониторинг БД — ответственность заказчика.

Портал подключается к writer-endpoint HAProxy `:5432` с
`target_session_attrs=read-write`; записи принимает только primary.

| Требование | Почему |
| --- | --- |
| Patroni 3+ с etcd, `synchronous_mode` и watchdog `required` | RPO 0 и защита от двух primary; без этого возможны разошедшиеся данные |
| HAProxy health по Patroni `/primary` | `/master` — фактический alias, а не документированный контракт |
| `timeout client/server` ≥ 60 с, для lock/listen backend — 1 ч | HAProxy не должен рвать idle lock и `LISTEN` |
| TCP keepalive и прямое подключение для `LISTEN`/lease | PgBouncer ломает `LISTEN` и session advisory locks |
| `on-marked-down shutdown-sessions` | при смене primary лидер теряет lock, standby его забирает |
| health HAProxy на VIP | VIP не остаётся на ноде с мёртвым HAProxy |

PgBouncer не поддерживается: transaction pooling несовместим с `LISTEN` и
session advisory locks, session pooling продуктом не проверялся. Нужен прямой
DSN до PostgreSQL или HAProxy.

## 9. Доступность и RTO

99% — это 3,65 дня простоя в год. Это цель, а не заявление: две ноды, сессии в
БД, drain, VIP и lease TTL 30 с укладываются в бюджет только при HA PostgreSQL,
внешнем fence и проверенном пути до VIP. Живая приёмка на двух нодах дала
29 pass, 0 fail и 18 skip; пройдены web-путь, UDP через data VIP с живым
клиентом во время ручного failover, per-interface VIP, реальный runtime на
standby, per-peer записи и DB outage. Skip — внешний контур (Patroni, HAProxy,
PgBouncer, NLB/port mapping), подписанный update и rollback без релизного
ключа, offline-сценарии lifecycle. Поэтому 99% не гарантируется: внешняя БД
без Patroni остаётся единой точкой отказа, power fence в поставку не входит,
split-brain дублирует web VIP. 99,9% (8,76 ч/год) требует power fence,
активных проверок и, вероятно, третьего узла; продукт его не обещает.

Таблица ниже — расчётные RTO по дизайну, а не измеренные обещания.

| Событие | Web RTO | Data plane RTO | RPO |
| --- | --- | --- | --- |
| процесс портала упал | 1–10 с | 0 | 0 |
| нода web потеряна | 3–10 с | 0 | 0 |
| нода-владелец data plane потеряна | 3–10 с | 30–60 с safe, 15–35 с fast | 0 (БД), статистика ≤ 30 с |
| демон упал, портал жив | 3–10 с | 15–40 с | 0 |
| Patroni failover | 10–30 с | 0 (lease `unsafe`) | 0 sync / >0 async |
| обновление failed | 0 (другая нода) | 0 при standby-first | 0 |

15–30 с — время переподключения пира после возврата пути:
`PersistentKeepalive` 16–30 с плюс handshake. Полный failover data plane
включает обнаружение (TTL), переезд VIP и старт демонов, поэтому 30–60 с safe
и 15–35 с fast. Время до первого handshake — метрика приёмки, не обещание.

### Состояния lifecycle-операции

`pending → draining → installing → verifying → completed` для обновления;
`rolling-back` вместо `installing` для отката, `rebooting` вместо установки
для перезагрузки. `failed` — ошибка, `cancelled` — отдельное терминальное
состояние решения оператора. Пока нода выполняет операцию, строка
`cluster_operations` хранит `executorId`, `executorEpoch` и
`leaseExpiresAt` (TTL 30 с, heartbeat 10 с); каждая запись состояния условна
по этой паре, поэтому процесс, потерявший lease, ничего не меняет. Stale
sweep на фоновом лидере закрывает операцию пропавшей ноды
`failed`/`cancelled` и повышает epoch; `rebooting` закрывается только после
`started_at + RebootTimeout + 2 минуты`, чтобы нормальная перезагрузка не
считалась отказом. Подробности — в HA-UPGRADE.md, раздел «Отмена операции и
fail-stale».

## 10. Матрица отказов

| # | Отказ | Обнаружение | Автоматика |
| --- | --- | --- | --- |
| 1 | Процесс портала упал | Angie `max_fails` | да |
| 2 | Нода web потеряна | VRRP + Angie | да |
| 3 | Нода-владелец data plane потеряна | VRRP + lease TTL | да: lease истекает и standby захватывает его; незавершённая failover-операция не держит резервацию за offline-целью; ручной failover — через API |
| 4 | Демон упал, портал жив | health-файл | да, владелец освобождает lease |
| 5 | Agent упал | health стареет 15 с; runtime stale через `PORTAL_HA_STATUS_STALE_AFTER` | частично: демоны живут, VIP уходит, статус честно `stale` |
| 6 | Patroni failover | ошибки pgx, 503 | Patroni |
| 7 | БД недоступна полностью | 503 | нет; data plane живёт |
| 8 | Асимметричный partition к БД | lease не продлевается | оператор |
| 9 | VRRP split-brain | два MASTER | нет; power fence. Softdog partition не закрывает |
| 10 | Split-brain PostgreSQL (async) | два writers | Patroni sync + watchdog |
| 11 | HAProxy на VIP умер | health HAProxy | да, при `chk_haproxy` |
| 12 | Angie на web-входе умер | `chk_angie` | да |
| 13 | Лидер approver умер | lease не продлевается и истекает через TTL 15 с | да: standby забирает роль по `epoch+1`; advisory lock мёртвого backend переезд не блокирует |
| 14 | Обновление failed | health/version | rollback |
| 15 | Дрейф часов > TTL/3 | lease deadline | NTP; deadline считается по `now()` БД, дрейф даёт ложный fence |
| 16 | Несовпадение `secret.key` | canary | нода не стартует |
| 17 | Нода-исполнитель операции пропала | lease истёк + offline grace | да: stale sweep закрывает `failed`/`cancelled`, epoch отозван |
| 18 | Оператор отменил обновление | `cancelRequestedAt` | да, до вызова агента; в `installing` — best-effort и ручной rollback |

## 11. Границы

1. Портал не управляет NLB, публичным IP, BGP, DNS и путём до data VIP.
2. Портал не настраивает Angie, Patroni, HAProxy и VIP PostgreSQL. keepalived
   ставится из примера, но решение о владении data VIP принимает portalawg3:
   внешние устройства только мапят порт на VIP.
3. Портал не делает power-off и не заменяет внешний fence. Softdog — локальный
   watchdog, не power fence. Включать его или нет, решает администратор.
4. Angie community — только пассивные проверки; активные требуют PRO.
5. PgBouncer не поддерживается: transaction pooling ломает `LISTEN` и session
   locks, session pooling не проверялся.
6. VIP может остаться на ноде с мёртвым HAProxy, если внешняя health-проверка
   не настроена; 99% web в этом случае не гарантируется.
7. Автоматический захват lease после TTL работает без отдельного флага, поэтому
   без power fence остаётся риск split-brain; power fence рекомендован, но не
   входит в поставку.
8. 99% не заявляется: приёмка закрыла 29 пунктов из 47, остальные 18 — внешний
   контур и сценарии без релизного ключа; power fence в поставку не входит.

## 12. Что читать дальше

- [HA-INSTALL.md](HA-INSTALL.md) — пошаговая установка двух нод.
- [HA-UPGRADE.md](HA-UPGRADE.md) — обновление через standby, откат.
- [HA-AGENT.md](HA-AGENT.md) — `portal-agent`, сокет, права, команды.
- [HA-RUNBOOK.md](HA-RUNBOOK.md) — эксплуатация: статус, drain, failover, БД, fence.
- [HA-ACCEPTANCE.md](HA-ACCEPTANCE.md) — проверки перед вводом в эксплуатацию.
