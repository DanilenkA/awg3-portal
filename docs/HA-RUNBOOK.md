# HA-RUNBOOK: эксплуатация двухнодового контура

Документ для администратора, который уже поставил HA-контур по
[HA-INSTALL.md](HA-INSTALL.md). Топология и границы —
[HA-TOPOLOGY.md](HA-TOPOLOGY.md), обновление и откат —
[HA-UPGRADE.md](HA-UPGRADE.md), агент — [HA-AGENT.md](HA-AGENT.md).

Все примеры используют documentation-диапазоны: `192.0.2.11` и `192.0.2.12` —
ноды, `192.0.2.10` — web-вход (NLB), `198.51.100.10` — data VIP. Замените их
на свои адреса.

## 1. Что где лежит

| Что | Где |
| --- | --- |
| Конфигурация портала | `/etc/portalawg3/portal.env`, `0600 root:root` |
| Секреты портала | `/etc/portalawg3/{db.dsn,secret.key,telegram.token}`, `0600 portalawg3` |
| Конфигурация агента | `/etc/portalawg3/agent.env`, `0640 root:portalawg3` |
| Inventory агента | `/etc/portalawg3/ha-network.yml` |
| Сокет агента | `/run/portalawg3/agent.sock`, `0600` |
| Маркеры keepalived | `/run/portalawg3/health/{lease,dataplane}-<vip>.ok` |
| Состояние агента | `/var/lib/portalawg3-agent/state.json` |
| Релизы | `/opt/portalawg3/releases/<версия>/` |
| Шаблоны HA | `/usr/local/share/portalawg3/deploy/ha/` |

`/run/portalawg3` сохраняется при остановке портала
(`RuntimeDirectoryPreserve=yes`): сокет агента и маркеры keepalived не
исчезают. Каталог очищается только перезагрузкой.

## 2. Быстрая проверка

```bash
for h in 192.0.2.11 192.0.2.12; do
  ssh admin@"$h" 'for u in portalawg3-agent portalawg3 keepalived angie; do
    printf "%s=%s " "$u" "$(systemctl is-active "$u")"; done; echo;
    curl -sS -o /dev/null -w "readyz=%{http_code}\n" http://127.0.0.1:8080/readyz'
done
curl -sS -o /dev/null -w 'vip=%{http_code}\n' http://192.0.2.10/healthz
```

Состояние кластера — только API, без SQL:

```bash
curl -fsS -b cookies -H 'Accept: application/json' \
  https://vpn.example.com/cluster | jq '{mode, nodes: [.nodes[] | {id,status,version}], roles}'
```

VIP и демоны на каждой ноде:

```bash
ip -brief address show
sudo ss -lunp | grep -E '6333[0-9]'
sudo nft list table inet awgportal_shim
ip rule show
```

Маркеры: `ls -l /run/portalawg3/health/`. На владельце интерфейса свежие
`lease-<vip>.ok` и `dataplane-<vip>.ok`; на standby маркеров нет.

## 3. Порядок запуска после перезагрузки

1. `portalawg3-agent` — создаёт `/run/portalawg3` и сокет.
2. `portalawg3` — проверяет сокет и canary `secret.key`.
3. `keepalived` — поднимает VIP по маркерам.
4. `angie` — слушает адрес ноды или web-VIP с `ip_nonlocal_bind`.
5. `portalawg3-approver` — singleton, берёт роль по `role_leases`.

```bash
sudo systemctl start portalawg3-agent
sudo systemctl start portalawg3
sudo systemctl start keepalived angie portalawg3-approver
```

Агент должен стартовать раньше портала: юнит содержит
`Before=portalawg3.service`. Если агент не поднялся, портал в HA-режиме не
стартует.

## 4. Статус, владение и роли

| Вопрос | Ответ |
| --- | --- |
| Кто владеет интерфейсом | `GET /cluster` → `ownership.leases[]`, или `GET /interfaces/{id}/ownership` |
| Почему статус `stale` | `staleReason` в ответе; владелец не публикует runtime дольше `PORTAL_HA_STATUS_STALE_AFTER` |
| Кто лидер approver | `GET /cluster` → `roles`; на экране «Кластер» |
| Какие операции идут | `GET /cluster` → `operations[]`, подробно `GET /cluster/operations/{id}` |
| Что видит агент | `GET /cluster` → `network` (`source: agent`), либо `portal-agent status` вручную |

Правило чтения статуса: runtime интерфейса публикует только владелец lease, а
читают его все ноды. Если строка наблюдения отсутствует, `lease_epoch` чужой
или наблюдение старше порога, статус `stale`, runtime нулевой. Это честное
состояние, а не ошибка панели.

## 5. Drain, undrain, cancel

Drain выводит ноду из ротации, не трогая data plane и VIP:

```bash
BASE=https://vpn.example.com
# drain standby
curl -fsS -b cookies -H 'Content-Type: application/json' \
  -H "X-CSRF-Token: $CSRF" -d '{"confirm":"node-b"}' \
  "$BASE/cluster/nodes/node-b/drain"
# вернуть в ротацию
curl -fsS -b cookies -H 'Content-Type: application/json' \
  -H "X-CSRF-Token: $CSRF" -d '{"confirm":"node-b"}' \
  "$BASE/cluster/nodes/node-b/undrain"
# отменить update/reboot/rollback
curl -fsS -b cookies -H 'Content-Type: application/json' \
  -H "X-CSRF-Token: $CSRF" -d '{"confirm":"<operation-id>"}' \
  "$BASE/cluster/operations/<operation-id>/cancel"
```

- `/readyz` во время drain отвечает 503, open SSE-потоки закрываются через
  `PORTAL_HA_DRAIN_DELAY`, затем HTTP-сервер.
- Повторный drain идемпотентен. Drain и undrain не отменяются через `cancel`:
  их снимает противоположная операция (409 `cluster.operation_not_cancellable`).
- Если `undrain` сразу после drain закрылся `failed 5 % node_offline`, это
  гонка с heartbeat: повторите через 20–60 с. Перезапуск портала drain не
  снимает.

## 6. Ручной failover интерфейса

```bash
curl -fsS -b cookies -H 'Content-Type: application/json' \
  -H "X-CSRF-Token: $CSRF" \
  -d '{"toNodeId":"node-b","confirm":"<interface-id>"}' \
  "$BASE/interfaces/<interface-id>/failover"
```

Проверка после переезда: операция `completed`, lease с новым `epoch` на целевой
ноде, VIP и демон только там, `dataplane-<vip>.ok` свежий, клиент восстановил
handshake. Ручной failover с живым клиентом даёт плановый перерыв около
`PORTAL_HA_DRAIN_DELAY`; это окно drain, а не залипание.

Если цель операции умерла, резервация не держит интерфейс: lease возвращается,
операция закрывается `failed` с причиной «target node went offline».

## 7. Недоступная база

1. Демоны и VIP на владельце продолжают работать: данные уже в памяти, а
   lease продлить нельзя.
2. Lease-маркер стареет, keepalived уходит в FAULT и снимает VIP. Это
   ожидаемое поведение: адрес без подтверждённого lease не держится.
3. Новый владелец не появляется, пока база недоступна: захват требует строки
   lease.
4. После возврата базы портал пишет `ownership database is back`, lease
   продлевается, VIP возвращается владельцу.

Проверять: журнал портала (`ownership database is unavailable/back`),
маркеры, `ip -brief address`. SQL-правки не нужны и не являются штатным путём.

## 8. Split-brain VRRP: проверка

Разрыв control-сети даёт два MASTER. Data plane при этом остаётся один, потому
что VIP требует свежего lease-маркера, а lease удерживает один узел. Web VIP
может дублироваться: кворума на двух нодах нет.

```bash
# на обеих нодах: отдельная таблица, не трогает inet filter
sudo nft add table inet ha_split
sudo nft add chain inet ha_split input '{ type filter hook input priority -10 ; policy accept ; }'
sudo nft add rule inet ha_split input ip protocol 112 drop
# снять: sudo nft delete table inet ha_split
```

Ожидание: оба узла MASTER, web VIP на обоих, data VIP только у владельца
lease. После снятия правила один узел BACKUP, VIP дедуплицируются. Это тест
поведения, а не разрешение на split-brain: power fence остаётся обязательным
для строгого контура.

## 9. Обновление, перезагрузка, откат

Порядок и проверки — [HA-UPGRADE.md](HA-UPGRADE.md). Коротко:

- обновляется только standby, владелец — после переезда интерфейсов;
- `portal-agent` обновляется отдельным шагом;
- `reboot` допускается только для standby;
- откат переключает симлинки, схема не откатывается;
- `cancel` в `installing` или `verifying` — best-effort: если релиз успел
  установиться, нужен ручной `rollback`.

## 10. Бэкап и восстановление

Обязательный минимум на каждом узле и вне его:

1. `secret.key` — без него приватные ключи пиров в базе не прочитать.
2. Дамп PostgreSQL — согласованно с writer-endpoint.
3. `/etc/portalawg3/` (env, DSN, inventory), юниты systemd, `state.json`
   агента.
4. Публичный `release-key.asc` и версии релизов в `/opt/portalawg3/releases/`.

Порядок восстановления ноды: остановить портал и агент, вернуть файлы и
релизы, поднять агент, затем портал, затем keepalived и Angie. Пустую базу до
старта портала не оставляйте: портал применяет миграции на старте, поэтому
сначала restore, потом start.

## 11. Диагностика

| Симптом | Где смотреть |
| --- | --- |
| портал не стартует: `PORTAL_HA_AGENT_SOCKET` | `systemctl status portalawg3-agent`, наличие `/run/portalawg3/agent.sock` |
| портал не стартует: canary | `secret.key` отличается от кластера |
| lease не переезжает | `GET /cluster`, `nodes.status` (draining/offline), журнал портала |
| VIP на standby или без lease | `ip -brief addr`, свежесть маркеров, `journalctl -u keepalived` |
| два MASTER | VRRP unicast, `ip protocol 112`, внешний fence |
| shim флапает | два активных интерфейса на одной ноде, `nft list table inet awgportal_shim` |
| reboot/update отказал `read-only file system` | `PORTAL_AGENT_UPDATES_DIR`, права каталога |
| reboot отказал `active data plane` | устаревший `state.json`, фактическое владение lease |
| SSE не идёт между нодами | `LISTEN portal_changes`, прямой DSN без PgBouncer |
| `sendmmsg: operation not permitted` | окно активации, `conntrack -L`, шим; в 1.2.0 закрыто сбросом conntrack |

Журналы: `journalctl -u portalawg3 -u portalawg3-agent -u portalawg3-approver
-u keepalived -u angie`. Каждый ответ API несёт `X-Request-ID` и
`X-Portal-Node`; по ним запрос находится в журнале ответившей ноды.

## 12. Чего не делать

- Не двигать VIP и не править `ip rule`, `nftables` и маршруты руками: агент
  пересобирает их при `activate`/`deactivate`, а ручная правка ломает сверку.
- Не писать в таблицы lease, узлов и операций через SQL: единственный штатный
  путь — API и агент. SQL-запись оставляет состояние, которое продукт не
  умеет согласовать.
- Не обновлять владельца data plane и не перезагружать его до переезда
  интерфейсов.
- Не запускать второй `approver` без `PORTAL_HA_ENABLED=true`: без HA он не
  видит роль и начнёт второй polling.
- Не оставлять `PORTAL_APPROVAL_MODE=telegram` без валидного токена: процесс
  не стартует.
