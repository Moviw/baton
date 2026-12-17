# Pitfalls

Append-only. Format: symptom → cause → avoid.

**P1 Prototype missed about 0.2% of payment updates.** Cause: polling by `updated_at` skips rows whose timestamp is written in a transaction that commits after the poll window closes. Avoid: consume the event stream (D3); never reconcile by timestamp windows. (2027-01-24)

**P2 Backfill slowed the nightly import to 3 hours and it missed its SLA.** Cause: the backfill held long transactions during the 02:00 import. Avoid: no backfill 02:00–03:00; batches of at most 50k rows; the script self-stops at 01:45. (2027-02-27)

**P3 Shadow run off by 0.03 EUR on refunds.** Cause: the legacy job rounds refund fees half-down, we rounded half-even. Avoid: refunds before 2026-07-01 use `legacy_refund_rounding()` (D5); the fixture `tests/fixtures/refunds_2026h1.json` covers both sides. (2027-03-03)

**P4 Tests pass locally but fail in CI on currency formatting.** Cause: CI containers use the C locale. Avoid: never format money with locale functions; use `Money.format()`. (2027-02-12)
