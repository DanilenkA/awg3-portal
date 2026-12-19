# HA-RUNBOOK: эксплуатация двухнодового контура

[English](en/HA-RUNBOOK.md) · Русский

Ежедневные проверки и действия при отказах. Установка —
[HA-INSTALL.md](HA-INSTALL.md), топология — [HA-TOPOLOGY.md](HA-TOPOLOGY.md),
обновление — [HA-UPGRADE.md](HA-UPGRADE.md), приёмка —
[HA-ACCEPTANCE.md](HA-ACCEPTANCE.md).

Команды выполняются с рабочей станции администратора. `NODE_A` и `NODE_B` —
адреса нод, `BASE` — web-вход (NLB, Angie, Cloudflare Tunnel или VIP), `IFACE` —
kernel name интерфейса.
Пароли и токены в команды не подставляйте: DSN читается из `db.dsn`, сессия — из
cookie.

## 1. Быстрая проверка

```bash
for h in "$NODE_A" "$NODE_B"; do
  ssh "$h" 'for u in portalawg3-agent portalawg3 keepalived angie; do
    printf "%s=%s " "$u" "$(systemctl is-active $u)"; done; echo;
    curl -sS -o /dev/null -w "readyz=%{http_code}\n" http://127.0.0.1:8080/readyz'
done
curl -sS -o /dev/null -w 'web=%{http_code}\n' "$BASE/healthz"
```

Кластер (нужна сессия admin):

```bash
curl -fsS -b cookies "$BASE/cluster" | jq '{mode, nodes: [.nodes[] | {id, status, stale}],
  leases: [.ownership.leases[] | {interfaceId, ownerNodeId, state, epoch}]}'
```

Состояние лиз и узлов в базе:

```sql
select id, status, last_seen_at from nodes order by id;
select i.kernel_name, l.owner_node_id, l.state, l.epoch, l.vip_address
  from interface_leases l join interfaces i on i.id = l.interface_id;
```

Маркеры и VIP на ноде:

```bash
ssh "$NODE_A" 'ls -l /run/portalawg3/health; ip -brief address; sudo ss -lunp | grep <udp-port>'
```

На владельце лежат свежие `lease-<vip>.ok` и `dataplane-<vip>.ok`; на standby
их нет. Data VIP есть только на владельце.

## 2. Реальный статус и stale

`GET /interfaces`, `/interfaces/{id}/status`, `/cluster` и
`/interfaces/{id}/ownership` отдают runtime, который опубликовал владелец лизы:
`running`, `pid`, `listenPort`, `peerCount`, `vipAddress`, `observedAt`,
`stale`, `staleReason`. Значения одинаковы на обеих нодах и через VIP.

`stale=true` означает одно из трёх:

1. владелец ещё не опубликовал строку;
2. `lease_epoch` строки не совпадает с epoch лизы;
3. наблюдение старше `PORTAL_HA_STATUS_STALE_AFTER` (по умолчанию 30 с).

При stale runtime нулевой, `running=false`, `state` — последнее известное.
Причина с возрастом и epoch написана в `staleReason`.

Действия:

1. Проверить `systemctl status portalawg3-agent` на владельце.
2. Проверить lease: `state=active`, `epoch` совпадает с `lease_epoch`.
3. Проверить `PORTAL_HA_STATUS_STALE_AFTER` и `PORTAL_HA_RENEW_INTERVAL`:
   порог должен быть больше интервала продления.
4. Если stale видит только одна нода, она, вероятно, на старой сборке и не
   читает observation. Сверить `portal -version` на обеих.

Переход в stale не порождает SSE-событие: писать в этот момент некому. Панель
показывает его через 15-секундный fallback-опрос, отдельного события нет.

## 3. Drain и undrain

```bash
# вывести ноду из ротации
curl -fsS -b cookies -H 'Content-Type: application/json' -H "X-CSRF-Token: $CSRF" \
  -d '{"confirm":"node-b"}' "$BASE/cluster/nodes/node-b/drain"

# вернуть в ротацию
curl -fsS -b cookies -H 'Content-Type: application/json' -H "X-CSRF-Token: $CSRF" \
  -d '{"confirm":"node-b"}' "$BASE/cluster/nodes/node-b/undrain"
```

Drain отвечает 202, `/readyz` становится 503, SSE закрывается через
`PORTAL_HA_DRAIN_DELAY`, data plane и VIP не двигаются. Undrain снимает
deadline, поток переподключается сам.

Край: undrain, отправленный сразу после завершения drain, может закрыться
`failed 5 % node_offline` — sweep успевает увидеть ноду не в `online` до
следующего heartbeat. Это гонка, а не сломанное состояние: повторить undrain
через 20–60 с, операция проходит `completed`, нода остаётся `online`.
Перезапуск `portalawg3` этот случай **не лечит**: процесс при старте сохраняет
существующий `draining` (это операторское состояние) и сам его не снимает.
SQL — не штатный путь.

Отмена операции: `POST /cluster/operations/{id}/cancel` с `confirm`, равным id
операции. Drain и undrain отменяются противоположной операцией, а не cancel.

## 4. Failover data plane

Ручной переезд:

```bash
curl -fsS -b cookies -H 'Content-Type: application/json' -H "X-CSRF-Token: $CSRF" \
  -d '{"toNodeId":"node-b","confirm":"<interface-id>"}' \
  "$BASE/interfaces/<interface-id>/failover"
```

Операция проходит `draining → released → waiting-vip → waiting-handshake →
completed`. VIP и демон переезжают вместе; второй интерфейс не двигается.
Клиенты переподключаются после handshake, обычно 15–30 с.

Автоматический переезд запускается потерей владельца: lease истекает через TTL,
другая нода делает claim, VIP появляется только после свежего lease-маркера.
Резервация активной операции не держит интерфейс за offline-целью: другая нода
забирает lease, а операция закрывается `failed` с причиной
`the target node went offline`.

Если операция зависла:

1. `GET /cluster/operations/{id}`: `state`, `progress`, `message`.
2. `waiting-handshake` ждёт первый handshake любого включённого пира; для data
   VIP и группы размещения достаточно одного handshake на любом члене, остальные
   клиенты подключаются фоном. `PeersReconnected=1/N` в отчёте — норма, а не
   дефект: операция закрывается по первому свежему handshake, а не по всем
   пирам. Таймера для живой цели нет — это известное ограничение. Проверить
   клиента и `peer-status`; при потере цели резервация снимается автоматически.
3. Проверить агент: `journalctl -u portalawg3-agent -n 100`.
4. SQL для переезда не использовать.

## 5. Недоступна база

Портал отвечает 503, владелец переходит в `unsafe`: демоны продолжают работать,
изменения не применяются. Lease-маркер стареет, keepalived уводит VIP в FAULT,
трафик новых клиентов не принимается. После возврата БД владелец продолжает с
тем же epoch; VIP возвращается по свежему маркеру.

Проверки:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' "$BASE/readyz"
ssh "$NODE_A" 'journalctl -u portalawg3 -n 50 | grep -i "ownership database"'
```

HA PostgreSQL, Patroni, HAProxy и кворум — зона заказчика. Портал получает
только DSN и не восстанавливает базу сам. PgBouncer не поддерживается.

## 6. Split-brain и fence

При разрыве control-сети обе ноды могут стать MASTER и поднять data VIP. Lease
оставляет один data plane, но VIP на время разрыва дублируется. Проверка
разрыва (отдельная таблица, `inet filter` не трогается):

```bash
sudo nft add table inet ha_split
sudo nft add chain inet ha_split input '{ type filter hook input priority -10 ; policy accept ; }'
sudo nft add rule inet ha_split input ip protocol 112 drop
# снять: sudo nft delete table inet ha_split
```

VRRP — IP protocol 112, не UDP. Правило `udp dport 112` разрыв не создаёт.

Действия при двух MASTER в production:

1. Изолировать одну ноду: остановить `keepalived` и `portalawg3`, не удаляя
   данные.
2. Проверить lease и маркеры, оставить владельцем одну ноду.
3. Вернуть вторую ноду standby и убедиться, что VIP не двоится.

`softdog` — локальный watchdog, перезагружает зависшую ноду, но network
partition не закрывает. Рекомендация (решение о включении ещё не принято): softdog +
lease/FAULT как дополнительный слой, power fence (IPMI/Proxmox) — для строгого
split-brain. Пока power fence нет, риск двух data plane на время partition
остаётся.

## 7. Секреты

| Файл | Владелец | Режим | Кто читает |
| --- | --- | --- | --- |
| `db.dsn`, `secret.key`, `telegram.token` | `portalawg3:portalawg3` | `0600` | портал |
| `portal.env`, `approver.env` | `root:root` | `0600` | systemd |
| `agent.env` | `root:portalawg3` | `0640` | агент |
| `release-key.asc` | `root:root` | `0644` | агент |

`secret.key` один на обе ноды; при расхождении нода не стартует (canary).
Замена ключа — на обеих нодах с рестартом портала; без ключа приватные ключи
пиров в базе не прочитать. Бэкап ключа хранится вместе с дампом базы.

`portal-agent` работает от root с ограниченным набором capabilities и управляет
TUN, DNAT/SNAT, nftables-шимом и маршрутами; `portalawg3` имеет
`CAP_NET_ADMIN`/`CAP_NET_RAW` только для firewall-менеджера, а DNAT/SNAT и
маршрутами не управляет. Секреты не печатать в тикеты, логи и переписку.

## 8. Схема и версии

```bash
portal -version                 # версия, коммит, контракт, диапазон схемы
portal migrate                  # миграции + подъём cluster_meta.schema.max
```

`portal migrate` применяет миграции и в том же advisory-lock поднимает
`cluster_meta.schema.max` до применённой версии. Вниз потолок не двигается,
ручной SQL не нужен. Старый бинарь на новой схеме не стартует: его
`PORTAL_SCHEMA_MAX` ниже сохранённого потолка.

Обновление — только через standby по [HA-UPGRADE.md](HA-UPGRADE.md). Откат
переключает симлинки и не откатывает схему; релиз, не поддерживающий текущую
схему, отклоняется.

## 9. Диагностика

| Симптом | Где смотреть |
| --- | --- |
| портал не стартует: `PORTAL_HA_AGENT_SOCKET` | сокет агента: `systemctl status portalawg3-agent`, `/run/portalawg3` |
| портал не стартует: canary | `secret.key` отличается от кластера |
| портал не стартует: `schema.max` | `portal migrate`; старый бинарь на новой схеме |
| статус `stale`, `running=false` | агент владельца, lease/epoch, `PORTAL_HA_STATUS_STALE_AFTER` |
| VIP не переезжает | маркеры `lease-*.ok`, `keepalived -t`, журнал keepalived |
| VIP на standby | маркеры и lease; VIP без lease не держится |
| lease не переходит | `nodes.status`, резервация операции, TTL; SQL не использовать |
| `undrain` → `node_offline` | гонка с heartbeat: повторить undrain через 20–60 с; перезапуск портала `draining` не снимает |
| нет SSE между нодами | прямой DSN, `LISTEN portal_changes`, журнал `change listener` |
| демон не отправляет UDP (`sendmmsg: EPERM`) | гонка активации: VIP поднялся раньше DNAT-шима и демона, conntrack без DNAT, ответ после SNAT падает на confirm clash. Закрыто в 1.2.0 и подтверждено живым клиентом во время failover: шим ставится до старта демонов, conntrack-записи окна активации снимаются перед стартом. Проверить `nft list table inet awgportal_shim`, `conntrack -L` и журнал агента `conntrack entries of the activation window were removed` |
| shim флапает | два активных интерфейса, `state.json` агента, `nft list table inet awgportal_shim` |
| update `update_verify_failed` | подпись, `SHA256SUMS`, `RELEASE.json`; проверку не отключать |

## 10. Что читать дальше

- [HA-INSTALL.md](HA-INSTALL.md) — установка и порядок запуска.
- [HA-TOPOLOGY.md](HA-TOPOLOGY.md) — топология, NLB и data VIP, статус, fence.
- [HA-UPGRADE.md](HA-UPGRADE.md) — обновление, откат, schema.max.
- [HA-AGENT.md](HA-AGENT.md) — `portal-agent`, сокет, права, команды.
- [HA-ACCEPTANCE.md](HA-ACCEPTANCE.md) — чек-лист, статус и skip-пункты.
