---
name: baton
description: >
  Keep a long-running project's context in a few small repo documents so that any
  agent (Claude Code, Codex, Cursor, Gemini CLI, a teammate) can pick up the work
  where the last one left it: hard rules, current permissions, status, decisions,
  pitfalls and a log. Use when starting or taking over a project that spans many
  sessions; when the user says "baton init", "baton sync" or "baton pause"; after
  finishing a piece of work, when the user makes a decision, when something breaks
  in a way worth remembering, and before a session ends; or when the project docs
  are stale, contradictory or too long.
---

# Baton

A project that runs for weeks outlives every agent session that works on it. Baton keeps
what the next session needs in the repository, in a fixed place, short enough to read in
a few minutes:

| File | Holds | Written how |
|---|---|---|
| `AGENTS.md` | First line points to `docs/README.md`. Hard rules. Current permissions with expiry. | Current version only, ≤ 40 lines |
| `CLAUDE.md` | One line: `@AGENTS.md` (Claude Code reads CLAUDE.md, other agents read AGENTS.md) | Never edited |
| `docs/README.md` | One-paragraph goal, reading order, where-things-are table | Current version only, ≤ 60 lines |
| `docs/STATUS.md` | Current state, work in progress (owner, stop time), key dates, next steps | Current version only, ≤ 80 lines |
| `docs/DECISIONS.md` | D1…Dn: decision / why / effect / the user's words and date | Append-only |
| `docs/PITFALLS.md` | P1…Pn: symptom → cause → avoid | Append-only |
| `docs/LOG.md` | Dated timeline, corrections, what was removed from the files above | Append-only, newest first |

Reference files go in `docs/` too, under any name, linked from README: for example
`INFRA.md` (machines, environments, restart steps) or `RESULTS.md` (numbers and where they
come from). Templates are in
`references/templates/`.

## Reading in (every new session)

1. Read `AGENTS.md`, then `docs/README.md`, then `docs/STATUS.md`.
2. Read `DECISIONS.md` before changing direction, and `PITFALLS.md` before touching
   anything the pitfalls name. Read `LOG.md` only to answer "why" or "when".
3. Check that STATUS matches reality (running jobs, branch, open PRs). If it does not,
   fix STATUS first and note the drift in LOG.

## Writing rules

1. **One current version.** Every file that is not append-only (AGENTS, README, STATUS
   and reference files such as INFRA) says only what is true now. A correction replaces the
   old text; the old text and the reason go to LOG. Never leave "update: actually…" layers.
2. **Quote the user.** Every decision and every permission records the user's own words
   and the date: `(user, 2027-01-12: "staging is yours until Friday")`. Quote only words the
   user actually wrote; otherwise write `(user, 2027-01-12, paraphrased: …)`. A change to the
   goal or a deadline is a decision too.
3. **Point to evidence.** Every status claim names where it can be checked: file and
   line, commit, run log, PR, dashboard URL.
4. **Verify before reuse.** A number or claim taken from an older doc or another agent is
   checked against the raw artifact before it is repeated. If it cannot be checked, say so.
5. **Append-only files are never rewritten.** To change a decision, add a new entry that
   names the one it replaces (`D14 supersedes D9`). Do not overturn a decision without
   asking the user.
6. **Permissions expire.** Each permission in AGENTS.md has scope, the user's words, date
   and an end time to the minute (if the user gave only a date, ask; until then read "until
   May 10" as May 10 00:00). When several jobs share a capped permission, each STATUS row
   states its share. At sync, remove expired permissions (to LOG) together with the rows and
   dates that depended on them, and add a Next item if renewal is needed.
7. **Repo docs vs agent memory.** Facts about the project (rules, decisions, pitfalls,
   status) go in the repo, where every agent and teammate sees them. Facts about the user
   as a person (tone, language, personal preferences) go in the agent's own memory. When
   the two disagree, the repo wins.
8. **Several agents at once.** Each in-progress row in STATUS names its owner (session or
   agent name). Edit only your own rows, with one exception: a row whose owner has ended and
   whose work has stopped may be cleared by anyone, with a LOG note. Append-only files are
   safe for everyone. Conflicts between agents go to the user; the answer becomes a decision.
9. **Write in the user's working language.** Keep the baton file names and their section
   headings in English so any agent can find them; other files keep their own headings.
10. **Committing the docs** follows the repo's own commit rule. If commits need the user's
   OK, leave the doc changes uncommitted and say so.

## Sync

Sync without being asked when you finish a piece of work, when the user decides something,
when you hit a pitfall, and before the session ends. The user may also say "baton sync".

1. STATUS: update state and in-progress rows; delete finished rows (they go to LOG).
2. LOG: one dated entry for what happened, including anything you removed from STATUS,
   README or AGENTS.
3. DECISIONS / PITFALLS: add any new ones from this stretch of work.
4. AGENTS: add new hard rules and permissions; drop expired permissions.
5. If a current-version file exceeds its line limit, compress it: keep what the next
   session needs, move the rest to LOG.
6. Update the `Last updated` line at the top of STATUS.

## Init and pause

- **"baton init"**: create the layout from the templates. In a repo that already has
  docs, read them first and migrate instead of overwriting. See `references/operations.md`.
- **"baton pause"**: shelve the project so someone can resume it months later. See
  `references/operations.md`.

## Long-running jobs

For training runs, migrations, batch jobs or deploys that outlive a session, read
`references/long-running-jobs.md`.
