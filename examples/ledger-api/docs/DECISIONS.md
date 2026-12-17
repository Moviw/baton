# Decisions

Append-only. Ask the user before overturning any entry; record the change as a new entry.

**D1 Store amounts as integer minor units with an ISO currency code; no floats anywhere.** (user, 2027-01-18: "integers, period")
Why: the legacy job's float rounding is the source of half the known mismatches.
Effect: `Money` type in `src/ledger/money.py`; float columns rejected by a migration lint.

**D2 Cutover gate: two weeks of production shadow run with zero unexplained cent differences.** (user, 2027-01-18)
Why: finance signs off only on exact totals.
Effect: the diff report must classify every difference as explained (with a ticket) or unexplained.

**D3 Reconcile on arrival via the payments event stream, not by polling the database.** (user, 2027-01-25: "go with the stream")
Why: polling missed late updates in the prototype (P1).
Effect: consumer in `src/ledger/consumer.py`; the polling prototype was deleted on 01-27.

**D4 Production migrations only through the release pipeline.** (user, 2027-02-08: "no hand-run migrations on prod, ever")
Why: a hand-run index build locked a table on another project.
Effect: hard rule in AGENTS.md.

**D5 Keep the legacy rounding bug for refunds created before 2026-07-01.** (user, 2027-03-03: "match the old numbers for old refunds, fix it going forward")
Why: those totals are already reported to finance; changing them would reopen closed months.
Effect: `legacy_refund_rounding()` applies only to refunds created before 2026-07-01; see P3.
