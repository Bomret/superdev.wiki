A scope run marks itself as live through its run lock, the file `<run-root>/run.lock`. A lock whose
modification time is under an hour old means a session is working on the run. An older lock means the run
stopped or crashed, and another session may take it over.

Every line written to the run's trace, `<run-root>/trace.log`, sets the lock's modification time to now.
A run that keeps working therefore stays live, however long it runs.

## Why it exists

A large run spends hours in implementer dispatches, reviews, and fix cycles. Each chain command refreshes
the lock at its own step, but those steps can be more than an hour apart. Without a refresh in between, a
busy run read as crashed, and a second session could create the run's scope checkout with
`git worktree add`. The trace is written throughout a run, so it is the refresh.

## Where you meet it

- **A second session** that runs `git worktree add` on a busy run's scope checkout is blocked by the
  `run-lock` hook.
- **`/superdev:status`** shows a busy run in its `running` row.
- **`/superdev:plan`** stops with `locked` on a busy run another session holds.
- **`/superdev:implement`** asks before it joins a busy run another session holds.

## What it does not change

- The refresh creates no lock. A run with no lock stays without one.
- The refresh changes only the lock's timestamp, never its content. A lock that is a symbolic link or a
  directory is left as it is.
- The one-hour threshold is the same. A run reads as crashed one hour after its last trace line.

## Limits

- A run that writes no trace line for over an hour reads as crashed while it works. A read-only reviewer
  dispatch that long is one example.
- A session end writes closing trace lines, so the lock stays fresh for an hour after the session stopped.
- The lock names no session. Another session's work in the run's trees keeps the run's lock fresh too.

There is nothing to configure.
