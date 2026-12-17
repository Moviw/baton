# baton

**Context that outlives the session.** A skill that keeps a long-running project's rules, permissions, status, decisions and pitfalls in a few small files inside the repo, so that any agent (Claude Code, Codex, Cursor, Gemini CLI) or teammate can pick up the work where the last one stopped.

[中文说明](README.zh-CN.md)

## Why

A project that runs for weeks sees dozens of agent sessions. Each new session starts blank, and the expensive knowledge is exactly what is easy to lose: what the user decided and why, what must never happen, which shared resources you may use until when, and what broke last time. Baton puts that knowledge in fixed places, in a fixed format, with rules that keep it short and true.

It grew out of several months of research projects (model training on shared GPU clusters, papers under deadline) run mostly by agents, and it works the same way for product development, operations or any other long task.

## The layout

```
AGENTS.md          hard rules + current permissions (with expiry); first line points to docs/README.md
CLAUDE.md          one line: @AGENTS.md
docs/
  README.md        goal, reading order, where things are          (current version, ≤ 60 lines)
  STATUS.md        state, work in progress with owner, dates, next (current version, ≤ 80 lines)
  DECISIONS.md     D1…Dn: decision / why / effect / user's words   (append-only)
  PITFALLS.md      P1…Pn: symptom → cause → avoid                  (append-only)
  LOG.md           dated history and corrections                   (append-only)
```

The core rules:

- **One current version.** Status files say only what is true now; corrections and history go to the log.
- **Quote the user.** Decisions and permissions record the user's words and the date.
- **Point to evidence** for every status claim, and **verify** numbers from older docs before repeating them.
- **Permissions expire**, and long jobs stop themselves before they do.
- **Several agents can work at once**: each in-progress item names its owner.

## Use

You only need three phrases, and usually none:

| Say | What happens |
|---|---|
| `baton init` | creates the layout; in a repo with existing docs, proposes a migration and waits for your OK |
| `baton sync` | updates status, log, decisions and pitfalls. Agents also do this on their own after each piece of work, after your decisions, and before a session ends |
| `baton pause` | shelves the project: what is where, what was removed, how to resume |

A new agent needs no instruction: `AGENTS.md` tells it what to read.

See [`examples/ledger-api`](examples/ledger-api) for a filled-in workspace.

## Install

Claude Code:

```bash
git clone https://github.com/Moviw/baton && cp -r baton/skills/baton ~/.claude/skills/
```

Codex:

```bash
git clone https://github.com/Moviw/baton && cp -r baton/skills/baton ~/.codex/skills/
```

Other agents: copy `skills/baton/references/templates/` into your repo; the agent reads `AGENTS.md`. Paste the writing rules from `skills/baton/SKILL.md` into `AGENTS.md` if your agent does not support skills.

## License

MIT
