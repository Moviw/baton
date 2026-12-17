# ledger-api

ledger-api replaces the nightly reconciliation batch in the old billing monolith with a service that reconciles payments as they arrive. Done means: the service runs in shadow mode on production for two weeks with totals matching the legacy job to the cent, then takes over (cutover target 2027-04-15).

## Reading order

1. `../AGENTS.md`: hard rules and current permissions.
2. `STATUS.md`: where things stand, what is running, what is next.
3. `DECISIONS.md`: read before changing direction.
4. `PITFALLS.md`: read before touching currency handling, the import, or the test fixtures.
5. `LOG.md`: history; read only to answer "why" or "when".
6. `INFRA.md`: environments, how to restart the shadow run.

## Where things are

| What | Where |
|---|---|
| Service code | `src/ledger/` |
| Migrations | `migrations/` (numbered, forward-only) |
| Shadow-run diff reports | `s3://ledger-api-reports/shadow/` (one file per day) |
| Backfill logs | `logs/backfill/` on the `ops-1` box |
| Dashboards | Grafana folder "ledger-api" |
