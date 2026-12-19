# portal-agent: привилегированная служба HA-узла

[English](en/HA-AGENT.md) · Русский

Документ описывает, что делает `portal-agent`, какие права ему
нужны, как он общается с порталом и что проверять при отказе. Установка —
[HA-INSTALL.md](HA-INSTALL.md); топология — [HA-TOPOLOGY.md](HA-TOPOLOGY.md).

## 1. Зачем отдельный процесс

Портал в HA-режиме не должен менять маршруты, nftables и запускать демоны
сам: перезапуск портала не имеет права ронять туннели, а обновление и reboot
не должны жить в обновляемом процессе. `portal-agent` держит data plane и
переживает рестарт портала.

| Что делает агент | Что не делает агент |
| --- | --- |
| запускает и останавливает `amneziawg-go` | не решает, кто владеет интерфейсом |
| строит NAT shim `awgportal_shim` | не двигает VIP |
| добавляет `ip rule` и таблицы маршрутов | не настраивает Angie, keepalived, Patroni |
| пишет `dataplane-<vip>.ok` | не ходит в интернет и не принимает TCP |
| выполняет update/rollback/reboot | не запускает произвольные команды |
| читает `notify_fifo` keepalived | не меняет конфигурацию keepalived |

Решение о владении принимает портал: lease и `epoch` в PostgreSQL. Агент
исполняет `prepare`/`activate`/`deactivate` с epoch и останавливается, если
epoch в запросе не совпадает с его состоянием.

## 2. Юнит и права

`deploy/systemd/portalawg3-agent.service`:

- `User=root`, `Group=portalawg3`;
- `EnvironmentFile=-/etc/portalawg3/agent.env`;
- `ExecStart=/usr/local/bin/portal-agent`;
- `Restart=always`, `RestartSec=3s`, `TimeoutStopSec=40s`;
- `KillMode=mixed`: сначала SIGTERM главному процессу, чтобы он снял правила и
  остановил демоны, затем остальной группе;
- `StateDirectory=portalawg3-agent` (`0700`), `RuntimeDirectory=portalawg3`,
  `RuntimeDirectoryPreserve=yes`: остановка одного юнита не удаляет общий
  каталог с сокетом агента и маркерами keepalived;
- `ReadWritePaths=/opt/portalawg3/releases /opt/portalawg3/frontend /usr/local/bin`:
  под `ProtectSystem=strict` это единственные каталоги, куда агент пишет при
  self-update; без них установка падает с `read-only file system`;
- `Before=portalawg3.service`: портал в HA-режиме проверяет сокет на старте.
- `ExecStartPost` ждёт появления сокета до 10 с: `Type=simple` сам по себе не
  гарантирует, что listener уже создан, а стартовая проверка портала требует
  сокет.

Штатная остановка (`systemctl stop`) даёт агенту бюджет 30 с
(`shutdownTimeout`): по `SIGTERM` он снимает правила и останавливает демоны,
оставляя `state.json` в `active`, чтобы следующий старт восстановил data plane.
Чтение `notify_fifo` прерывается по контексту и не ждёт следующего уведомления
keepalived, поэтому остановка не доходит до `TimeoutStopSec=40s` и не
завершается `SIGKILL`.

Ограничения:

```text
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/opt/portalawg3/releases /opt/portalawg3/frontend /usr/local/bin
ProtectHome=read-only
PrivateTmp=true
ProtectClock=true
ProtectHostname=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectKernelLogs=true
ProtectControlGroups=true
LockPersonality=true
RestrictSUIDSGID=true
RestrictRealtime=true
RestrictNamespaces=true
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_RAW CAP_CHOWN CAP_DAC_OVERRIDE CAP_FOWNER
```

`CAP_NET_ADMIN` и `CAP_NET_RAW` нужны для TUN, nftables, DNAT/SNAT, routing и
netlink. `CAP_CHOWN`/`CAP_FOWNER` — для сокета и state-файла, `CAP_DAC_OVERRIDE` —
чтобы читать `0600`-файлы портала. `CAP_SYS_BOOT` не нужен: reboot идёт через
systemd manager, а не через ядро. Агент не получает `CAP_SYS_ADMIN` и не
создаёт namespaces.

Портал работает под `portalawg3` с `CAP_NET_ADMIN`/`CAP_NET_RAW` для
firewall-менеджера (nftables stage 2), но DNAT/SNAT и маршрутами не управляет:
всё, что меняет ядро на data plane, идёт через сокет агента. `agent.env` —
`0640 root:portalawg3` и секретов не содержит.

## 3. Сокет и аутентификация

- Unix stream socket, по умолчанию `/run/portalawg3/agent.sock`, режим `0600`.
- Владелец — uid портала (`PORTAL_AGENT_CLIENT_UID`, по умолчанию пользователь
  `portalawg3`).
- На каждое соединение проверяется `SO_PEERCRED`: uid должен совпасть, иначе
  ответ `unauthorized` и закрытие. PID и uid пишутся в journald.
- Один запрос — одна строка JSON, один ответ — одна строка JSON. Лимит запроса
  1 МиБ, ответа 4 МиБ; таймаут чтения и записи 10 с.
- Неизвестные поля и неизвестные команды отклоняются.
- Секреты (приватные ключи интерфейсов, env обновления) идут по сокету, не по
  сети. Сокет не слушает TCP.

Проверка вручную:

```bash
systemctl status portalawg3-agent --no-pager
sudo ss -xl | grep agent.sock
sudo journalctl -u portalawg3-agent -n 50 --no-pager
```

## 4. Команды

| Команда | Назначение |
| --- | --- |
| `ping` | проверка живости и версии протокола |
| `status` | состояние демонов, VIP, nftables, policy routing, keepalived |
| `prepare` | подготовить интерфейсы без запуска (валидация inventory) |
| `activate` | поднять демоны, правила и маршруты с указанным epoch |
| `deactivate` | остановить демоны и снять правила |
| `stop` | остановить всё, что держит агент |
| `logs` | вернуть хвост журнала агента |
| `peer-status` | handshakes и counters пиров одного демона (портал не может читать root-сокет сам) |
| `counters` | running, pid и counters пиров одним чтением для статуса и статистики портала |
| `add_peer` | записать одного пира в запущенный демон, не трогая соседей |
| `remove_peer` | удалить одного пира по ключу, не трогая соседей |
| `update` | установить подписанный релиз из источника |
| `rollback` | переключить симлинки на установленный релиз |
| `reboot` | запланировать reboot standby-ноды |

Команды `update`/`rollback`/`reboot` принимает портал; вручную их не вызывают.
`reboot` требует `PORTAL_NODE_ID` в `agent.env`: запрос для другой ноды не
перезагрузит этот узел.

`add_peer`/`remove_peer` — точечная запись: полная `activate` заменяет список
пиров и сбрасывает handshake соседей, а эти команды меняют один ключ. Их
посылает портал после создания, правки, отключения, удаления, истечения,
расписания или ротации пира; старый агент отвечает `invalid_request`, и портал
явно логирует откат к полной активации. Демон не запущен — `daemon_not_running`,
портал поднимает интерфейс полным apply; ошибка UAPI — `apply_failed`.

## 5. Состояние и health-маркеры

Агент хранит состояние в `/var/lib/portalawg3-agent/state.json` (`0600`):
inventory, активные интерфейсы, epoch, результат последней операции. При
старте он восстанавливает data plane из состояния, не дожидаясь портала.

Маркеры в `/run/portalawg3/health`:

| Маркер | Кто пишет | Когда |
| --- | --- | --- |
| `lease-<vip>.ok` | портал | после продления lease; снимается при потере, fencing, drain, остановке |
| `dataplane-<vip>.ok` | агент | демоны живы, link UP, UDP-порт слушает, VIP на узле |

`keepalived` проверяет свежесть файлов через
`/usr/local/lib/portalawg3/portal-health-check.sh`. Пропавший `lease` уводит
VIP раньше, чем агент остановит демоны; пропавший `dataplane` не даёт держать
VIP на узле без демонов.

Команды `status` и `counters` — источник реального runtime. Владелец лизы
публикует `running`, `pid`, `listen_port`, `peer_count`, `vip` и `lease_epoch`
в `interface_node_state`; `runtime_observed_at` ставит БД. Standby и VIP читают
строку владельца. Если строки нет, `lease_epoch` чужой или наблюдение старше
`PORTAL_HA_STATUS_STALE_AFTER` (30 с), статус `stale` с причиной и нулевым
runtime. Переход в `stale` SSE-события не даёт: панель показывает его
15-секундным fallback-опросом.

FIFO `/run/portalawg3/keepalived/notify.fifo` создаёт keepalived. Агент читает
переходы MASTER/BACKUP/FAULT и отдаёт их в статусе; на экране «Кластер» они
видны как наблюдение.

## 6. NAT и policy routing

На владельце агент создаёт:

- таблицу `inet awgportal_shim` с DNAT `VIP:port` → `primary_ip:port` и SNAT
  обратного потока;
- `ip rule` по `fwmark` и таблицу маршрутов для peer-сетей каждого интерфейса;
- top-level `routes` из `version: 2` inventory: `ip route replace <to> dev
  <via>` в main-таблице с `protocol 200` — для пакетов из policy-таблиц и для
  LAN без mark. Чужой main-маршрут с тем же префиксом агент не перезаписывает
  и отвечает ошибкой.

На standby правил и демонов нет. При `deactivate` агент снимает правила и
маршруты (только свои: `protocol 200`); при `stop` — останавливает демоны.
Ручная правка nftables или `ip rule` ломает сверку и следующий `activate`.

Примеры и разбор: `deploy/ha/host-shim/README.md`,
`deploy/ha/host-shim/nftables.example`, `deploy/ha/network.example.yml`.

## 7. Обновление и откат

Агент проверяет подписанный бандл: GPG-ключ
`/etc/portalawg3/release-key.asc`, `SHA256SUMS`, SHA256 архива, `VERSION`,
`RELEASE.json` (версия, контракт, диапазон схемы), запрещённые пути и размеры.
Затем:

1. останавливает `portalawg3-approver` и `portalawg3`;
2. переключает симлинки на `/opt/portalawg3/releases/<версия>`;
3. копирует `frontend/`;
4. один раз выполняет `bin/portal migrate` транзиентным systemd-юнитом; миграции
   и подъём `cluster_meta.schema.max` идут в одном advisory-lock;
5. запускает портал и ждёт `/readyz`.

Если проверка не прошла, портал не останавливается. Если портал не поднялся
после установки, агент возвращает прежний релиз и запускает его. Схема не
откатывается; релиз, не поддерживающий текущую схему, отклоняется.

Подробный порядок и ограничения — [HA-UPGRADE.md](HA-UPGRADE.md).

## 8. Отказы

| Симптом | Причина | Действие |
| --- | --- | --- |
| `must run as root` | юнит запущен не от root | проверить `User=root` в юните |
| `unauthorized` в журнале | uid клиента не совпал | сверить `PORTAL_AGENT_CLIENT_UID` и пользователя портала |
| сокета нет | агент не стартовал или упал | `systemctl status`, `journalctl -u portalawg3-agent` |
| демоны не поднимаются | inventory, TUN, порт занят | `status`, `prepare`, `journalctl` |
| правила остались после остановки | аварийное завершение | запустить агент, он восстановит/снимет состояние; проверить `state.json` |
| VIP не уходит | stale-маркер не снят, keepalived не читает FIFO | проверить маркеры и `keepalived -t` |
| update `update_verify_failed` | подпись, SHA256, `RELEASE.json`, запрещённый путь | проверить `SHA256SUMS` и ключ, не отключать проверку |
| update `schema_incompatible` | релиз не поддерживает схему | выбрать совместимый релиз |
| update `update_busy` | другая операция | дождаться или разобрать зависшую операцию |

## 9. Границы

- Агент не запускает произвольные команды: только фиксированные юниты и
  `bin/portal migrate` транзиентным юнитом.
- Агент не исполняет скачанный бинарь до установки: доверие даёт подпись
  `SHA256SUMS` и `RELEASE.json`, совместимость схемы проверяется на старте.
- Агент не управляет VIP: VIP — собственность portalawg3, двигает его
  keepalived по маркерам портала; агент только пишет `dataplane-<vip>.ok`.
- Агент не решает ownership: это делает портал через lease/epoch.
- Агент не управляет NLB, router port forward и Proxmox nftables: это внешний
  путь заказчика до data VIP.
- Агент не публикует порты и не принимает трафик из сети.
