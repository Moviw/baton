# Long-running jobs

Training runs, data migrations, batch jobs, deploys: anything that runs longer than the
session that started it. These rules come from jobs that went wrong.

## Before launch

- **Have a permission.** Shared machines, budgets, production systems and other people's
  time need a current entry in AGENTS.md. Propose the plan with time and cost estimates and
  wait for the user's agreement; record the permission first, then launch.
- **Check the target is free right before launch,** not an hour earlier. "Idle" in a
  monitor is not proof that nobody has reserved it.
- **Bind to stable identifiers** (device UUID, instance id, host name), not positions that
  change after a reboot or repair, and record the mapping in the run's metadata.

## The job itself

- **Self-stop before the permission ends.** Every job gets a deadline it enforces itself,
  with margin, and leaves resumable state.
- **Resumable and idempotent.** Re-running the job skips work already done (done markers,
  checkpoints, output-exists checks). A restart never repeats a destructive step.
- **Detached, not babysat.** Launch with `setsid nohup … &` (or the platform's job runner)
  and let it run. Do not keep an agent polling it; check when the user asks or when a
  watcher reports a stall or the end.
- **One writer per file.** Parallel workers write separate files and merge on read; shared
  appends on network filesystems are not safe.

## While it runs

- **Do not edit a running shell script.** Bash reads scripts incrementally, so edits land
  mid-execution. To extend a run, write a new script that waits for the old one to finish.
- **Stop only your own processes,** by PID, after checking owner and command line. Your
  username does not prove a process is yours. Anchor `pgrep -f` patterns with `^`, or
  they match the shell that runs the pgrep.
- **Record it in STATUS:** host, script, log path, owner, self-stop time.

## After

- Record outcome, evidence path and any surprise in LOG; new surprises go to PITFALLS.
- Release the resource and remove the permission if it was only for this job.
