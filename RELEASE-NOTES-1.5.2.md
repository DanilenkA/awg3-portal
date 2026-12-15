# portalAWG3 1.5.2

Hotfix агента обновления. Контракт API 0.39.0 и схема БД 32 не менялись.

## Исправления

- **Self-update агента.** В `portalawg3-agent.service` добавлены
  `ReadWritePaths=/opt/portalawg3/releases /opt/portalawg3/frontend /usr/local/bin`.
  Под `ProtectSystem=strict` без них установка релиза падала на
  `unlinkat ... read-only file system`.
- **Регрессия.** `scripts/check-ha-templates.sh` проверяет наличие этих путей в
  юните, чтобы sandbox снова не сломал обновление.

## Обновление

1.5.0 и 1.5.1 с прежним юнитом не могут обновиться через API: новый агент должен
получить исправленный unit вручную или ролью `vpn_ha`. После установки unit и
агента self-update снова работает. Схема 32 не меняется, `portal migrate` не
требуется.

## Проверки

- `make test-ha-templates` — PASS, включая новую проверку путей.
- Приватные и публичные бандлы проверяются `bundle-verify`,
  `bundle-verify-ha`, `ha-bundle-verify` и подписью `09D7…1A12`.
- GitHub Actions не запускался: workflows отключены до снятия квоты.

## Ограничения

- Если в `agent.env` переопределены `PORTAL_AGENT_RELEASES_DIR`,
  `PORTAL_AGENT_BIN_DIR` или `PORTAL_AGENT_SPA_DIR`, для них нужен отдельный
  systemd drop-in с соответствующими `ReadWritePaths`.
