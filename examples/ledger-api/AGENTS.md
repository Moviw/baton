# ledger-api: rules for every agent

New session: read `docs/README.md` first, then `docs/STATUS.md`. Keep these docs current as described in the baton skill (sync after each piece of work).

## Hard rules

- Never run migrations against `prod-eu` or `prod-us`. Production migrations go through the release pipeline only (D4).
- Never touch the `billing-legacy` database: another team owns it and reads from it nightly.
- Reconciliation totals must match the legacy job to the cent on the shadow run before any cutover (D2).
- Do not print or commit secrets; they live in the team vault under `ledger-api/*`.
- Commit or push only when the user asks; open PRs as drafts.

## Current permissions

- `staging-eu` database: schema changes and backfills allowed (user, 2027-03-01: "staging is yours until the 14th, just don't break the nightly import"). Ends 2027-03-14 18:00; self-stop 17:00. Nightly import runs 02:00–03:00: no backfill in that window.
- Load tests against `staging-eu` up to 500 rps (user, 2027-03-03: "500 is fine, ping me before going higher"). Ends with the staging permission.
