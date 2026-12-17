<!-- Last updated: 2027-03-04 16:40 -->
# Status

## Now

- Shadow run on `staging-eu` matches the legacy job for 6 of the last 7 days; 03-02 was off by 0.03 EUR on two refunds (P3, fixed in PR #212, merged 03-03).
- Backfill of 2026 transactions into `staging-eu` is 61% done (`logs/backfill/2026.log`, last line 03-04 16:31).

## In progress

| What | Owner | Where | Stops / due |
|---|---|---|---|
| 2026 backfill, batches of 50k rows | session "backfill" (Claude Code) | `ops-1`, `scripts/backfill.sh 2026`, log above | self-stop 03-05 01:45 (before nightly import); resumable |
| Load test at 300 rps | session "perf" (Codex) | `perf/run_300.sh`, Grafana "ledger-api / load" | 03-04 18:00 |

## Key dates

| Date | Event |
|---|---|
| 2027-03-14 18:00 | staging permission ends |
| 2027-03-25 | production shadow run starts (needs release review on 03-20) |
| 2027-04-15 | cutover target |

## Next

1. Finish the 2026 backfill, then rerun the shadow diff over all of 2026.
2. Load test at 500 rps after the 300 rps run is clean.
3. Draft the release-review doc (due 03-20).
