<!-- Last updated: 2027-02-27 -->
# Infrastructure

| Environment | What | Notes |
|---|---|---|
| `staging-eu` | Postgres 16 + the service | ours under the current permission; nightly import 02:00–03:00 |
| `prod-eu`, `prod-us` | production | read-only dashboards; changes only via the release pipeline |
| `ops-1` | job box | run long scripts here with `setsid nohup`, not on laptops |

## Restart the shadow run

1. `make shadow-stop` (drains the consumer, keeps the offset).
2. Deploy the new image to `staging-eu`.
3. `make shadow-start`; check the lag panel in Grafana drops below 1 min within 10 min.
