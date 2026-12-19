# Statistics: periods, aggregates and retention

[Русский](../STATISTICS.md) · English

The "Statistics" section shows traffic and connections for a period, one chart
and tables of peers and interfaces. Numbers come from the sampler, not from live
daemon counters.

## Periods

| Period | Points | Window |
| --- | --- | --- |
| `24h` | hourly | current hour and 23 previous |
| `7d` | daily | current UTC day and 6 previous |
| `30d` | daily | current UTC day and 29 previous |

The window is UTC and half-open. A point that is still being filled is returned
as is, so the chart shows the current hour or day as a short point rather than
hiding it.

## Where the numbers come from

- `receivedBytes` is traffic from peers to the server (sampler `rx` column).
  `sentBytes` is from the server to peers (`tx`). The direction is from the
  peer's point of view.
- `sessions` is the number of sessions that started within the period. A session
  starts with the first handshake and ends when a handshake does not arrive for
  `PORTAL_STATS_SESSION_TIMEOUT`.
- Period sums and the chart read `traffic_hourly` for `24h` and `traffic_daily`
  for `7d` and `30d`. Tables read the same points joined with live rows from
  `peers` and `interfaces`, so names are current and a peer with no traffic in
  the period remains in the table with zeros.
- Lifetime counters on the "Status" screen read `traffic_lifetime`: an interface
  counter that the sampler increments by the same deltas as hourly points. It
  survives peer deletion and a retention pass; deleting an interface deletes its
  row together with the interface.

`online` in the peer list (`GET /peers`) is calculated from the last handshake
and the same `PORTAL_STATS_SESSION_TIMEOUT`, but it is not a session and not an
approval lease. The indicator answers the question "was there a handshake
recently", lives for 3 minutes and is not written to `peer_sessions`; the
approval lease lives for `PORTAL_APPROVAL_GRANT_TTL` (30 minutes by default)
after the last handshake and answers a different question: whether traffic may
be allowed.

## Endpoints (contract 0.41.0)

| Endpoint | Roles | Parameters |
| --- | --- | --- |
| `GET /stats/summary` | admin | `period` |
| `GET /stats/series` | admin, operator, user | `period`, `interfaceId` |
| `GET /stats/peers` | admin, operator, user | `period`, `interfaceId`, `sort`, `order` |
| `GET /stats/interfaces` | admin, operator | `period`, `sort`, `order` |

`sort` is `name`, `received` or `sent`; `order` is `asc` or `desc`. Sorting is
performed in SQL, not in memory.

Rows follow role rules: admin reads the whole node, operator reads its own
interfaces and interfaces for which it has been granted access (`view`, `toggle`
or `create`), user reads its own peers. Grants extend only statistics reading:
the summary `GET /stats/summary` remains admin-only. The `user` role gets an
empty interface list, and the screen hides the table. Someone else's
`interfaceId` narrows the response to an empty chart or table instead of 404.

`GET /system/status` gained `receivedBytes` and `sentBytes`: sums of
`traffic_lifetime`, shown as two cards on "Status".

## Sampler

`PORTAL_STATS_INTERVAL` is the interval for sampling counters and handshakes
from UAPI, 30 seconds by default. A value of `0` disables the sampler: read
endpoints return only rows already recorded.

Daemon counters are reset when an interface restarts. The sampler accounts for
this: it stores accumulated values and calculates the difference so that a reset
does not zero the total and bytes are not counted twice. Bytes transmitted
before the first sample fall into the first delta.

## Retention

`PORTAL_STATS_RETENTION_DAYS` (30 by default, range 1–3650) limits aggregates.
Maintenance runs in the portal process at start and then once an hour:

1. Rebuilds daily rows of closed days from hourly rows;
2. Deletes hourly and daily rows and closed sessions older than retention,
   aligned to UTC days.

The current day is not included in rebuilding: the sampler is still writing to
it. `traffic_lifetime` rows are not touched, so lifetime sums do not decrease. A
failed pass is written to the log and retried on the next tick: statistics do
not stop the portal.

## Screen

- Admin sees three cards (received, sent, connections), the chart and both
  tables.
- Operator sees the chart and both tables for its own and granted interfaces.
- User sees the chart and the table of its own peers.
- Units: KiB, MiB, GiB, TiB; the exact byte count is in the tooltip for each
  value.
- The chart is a local SVG component; no chart library was added.

## `/metrics`

The portal exposes Prometheus metrics on a separate loopback listener
`PORTAL_METRICS_ADDR` (`127.0.0.1:9090` by default; empty disables the listener).
The endpoint is not part of the API contract, and the public port does not serve
it: `/metrics` there responds 401 or 404. The set includes: build version,
sampler (peers, open sessions, traffic, interface restarts, number and time of
the last sample), firewall (applications, rule count, shadowed rules, time of
the last application) and key rotation counter.

## Diagnostics

| Symptom | Cause | Action |
| --- | --- | --- |
| all zeros | `PORTAL_STATS_INTERVAL=0` or the peer has not transmitted traffic | check the variable and a live handshake |
| chart is empty with live traffic | the sampler has not yet recorded or the period is outside retention | wait for the sampler period, increase retention |
| lifetime sums do not grow | sampler is disabled | enable `PORTAL_STATS_INTERVAL` |
| after deleting a peer, traffic disappeared from periods | aggregates are tied to the peer | expected; the node total remains in `traffic_lifetime` |
| no sessions | no handshake or `PORTAL_STATS_SESSION_TIMEOUT` is too short | check the handshake and the variable |
| the chart window responds 422 | more than 2000 points | narrow the window or use daily points |
