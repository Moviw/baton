# Log

Append-only, newest first. Corrections and anything removed from AGENTS, README or STATUS go here.

## 2027-03-04
- 300 rps load test started by session "perf" (STATUS).
- Backfill resumed at batch 412 after the 01:45 self-stop (`logs/backfill/2026.log`).

## 2027-03-03
- P3 found and fixed (PR #212). User decided to keep legacy rounding for old refunds (D5).
- Load tests up to 500 rps permitted (AGENTS).

## 2027-03-01
- Staging permission renewed until 03-14. The previous one (02-15 to 02-28) removed from AGENTS.
- Corrected STATUS: the backfill was 38% done, not 45%; the 45% counted a batch that had rolled back (checked against row counts in `staging-eu`).

## 2027-02-27
- Nightly import missed its SLA because of the backfill (P2). Backfill script now self-stops at 01:45.
