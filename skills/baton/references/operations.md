# Init and pause

## baton init

### Empty repository

1. Copy `templates/AGENTS.md`, `templates/CLAUDE.md` and `templates/docs/*` into the repo.
   If `CLAUDE.md` already exists, add the line `@AGENTS.md` to it instead of replacing it.
2. Ask the user three things, in one message: what the project is and what done looks
   like; the hard rules (what must never happen); any current permissions or deadlines.
3. Fill README, AGENTS and the key dates in STATUS from the answers. Quote the user.
   Delete the template's placeholder lines (`<…>`) once filled; leave a section empty
   rather than inventing content.
4. Write the first LOG entry: `baton init`, date, what was filled from where.

### Repository that already has docs

Migration is a reorganization, not a rewrite. Nothing is deleted until the user agrees.

1. Inventory: list every doc an agent or person would read (README, AGENTS.md, CLAUDE.md,
   docs/, notes, TODO files, wiki exports). For each, note what kind of content it holds.
2. Map each piece to its baton home:
   - rules and "never do X" → AGENTS hard rules (the project's own rules override the
     template's examples)
   - permissions, grants, access windows → AGENTS current permissions; if they live in an
     outside system (a booking sheet, a ticket queue), AGENTS points to it
   - goal, reading order, locations → README
   - current state, running work, TODO, dates → STATUS; an existing "paused" or "shelved"
     section stays as STATUS's Paused section
   - "we decided", "the user wants", rationale → DECISIONS
   - "watch out", "this broke because", workarounds → PITFALLS
   - dated history, old reports, superseded status → LOG
   - reference material (infra, results, data dictionary) → its own file in docs/,
     linked from README
   - preferences about the user as a person (language, tone) → not the repo: list them for
     the user to keep in their agent's memory
3. Show the user the mapping as a table (source → destination, and what would be dropped
   as stale) and wait for approval. The approved table is the permission to move and
   remove the old files.
4. Move the content:
   - Keep existing IDs, wording and quotes as they are. Do not reformat old decisions or
     pitfalls into the template, and never invent quotes; the template applies to new
     entries.
   - A file that maps whole to one destination is renamed with `git mv` (history follows
     it). A file split across several destinations is removed after its content has moved;
     git history keeps it.
   - Do not translate or restyle reference files. If one is stale and you cannot verify
     it, add a one-line warning at its top instead of rewriting it.
   - Mark anything you could not verify as unverified rather than dropping it.
5. Run a sync, so the current-version files meet their line limits.

## baton pause

Shelve the project so that someone can resume it months later with nothing but the repo.
First ask the user, in one message, for what only they know: until when the project is
shelved, how long outside artifacts are kept, and anything they must do in the meantime.
If the pause moves the goal or a deadline, record that as a decision.

Then replace the Now, In progress and Next sections of STATUS with one
`## Paused (YYYY-MM-DD)` section (keep Key dates that still apply):

1. **State:** what is finished, what was in flight and where it stopped (commit, step,
   checkpoint, PR).
2. **Where things are:** every artifact outside the repo (servers, buckets, caches,
   archives, credentials *locations* — never the secrets), and how long each is kept.
3. **What was removed:** anything deleted while shelving, and how to rebuild it.
4. **What the user still has to do:** dated items that cannot wait for the resume.
5. **How to resume:** the first three steps, in order.

Then: stop or hand back every job and permission this project holds, remove all current
permissions from AGENTS (they go to LOG), and write a LOG entry for the pause.
