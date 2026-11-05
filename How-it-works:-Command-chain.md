This page explains the implement chain: the four commands that carry a plan from its first slice to an
open pull request. `/superdev:implement` puts every slice on the scope branch. `/superdev:review` checks
the integrated branch against the Definition of Done. `/superdev:document` reconciles the docs.
`/superdev:submit-pr` opens the pull request. Each command stops, reports, and prints the next one with
its range already resolved. Nothing runs the next command for you.

The tail is a chain rather than one invocation for two reasons (ADR 0013). You can inspect the scope
branch between steps, and a step you do not want right now costs nothing. The ledger in the run root
remembers where a scope stands, so each command can run in a fresh conversation.

## The four commands

**`/superdev:implement`** drives the plan's slices to merge as a dependency-ordered graph. Once every
slice sits on the scope branch, run handoff runs no test suite. Its handoff pass settles the
scope-level Definition of Done criteria, writes the stage `merged`, and prints
`/superdev:review <base-sha>..<branch>`. The scope checkout and the run lock stay standing.

**`/superdev:review`** in scope mode runs the focused command over the files the scope changed. It dispatches `final-reviewer` against the anchor's title and the path to `dod.md`, so
the reviewer derives its own criteria before it reads the plan's. Findings enter the fix loop that
**How it works: Review fix loop** covers. On a clean verdict it runs the full suite once, the scope's one
full-suite run, and a green result writes `reviewed` and prints
`/superdev:document <range>`.

**`/superdev:document`** dispatches `doc-writer` over the scope's range, then reader-tests the result
with `doc-reader` in a fresh context, with one fix round. It commits in the scope checkout, writes
`documented`, and prints `/superdev:submit-pr <scope>`. On the lite tier the implement step already did
the writer's work inline, and document still dispatches the writer and the reader (**How it
works: Inline documentation on the lite tier**).

**`/superdev:submit-pr`** gates on the stage, asks once about anything that has not run or stands
unresolved, pushes the scope branch, and opens the pull request. It writes `submitted` and prints
`/superdev:ship <scope>`. **Guide: Ship and wrap up** covers that command and the human-only tail after
it.

Every command in the chain also works outside it. `/superdev:review` on a commit range, a branch, or a
path is read-only. `/superdev:document` with no range reconciles the whole doc tree.

## The stage line

The ledger's `**Stage:**` line names the last completed step: `planned`, `implementing`, `merged`,
`reviewed`, `documented`, `submitted`, `shipped`, and `closed`. A scope where `/superdev:document` ran
before `/superdev:review` reads `documented-unreviewed`. A stage write never moves a run backwards, so
running an earlier command again does not undo a later one's progress. One exception serves freshness:
a review whose fix loop lands commits over `documented-unreviewed` writes `reviewed`, because those
commits made the doc pass stale. `/superdev:status` reports the stage of every run.

A command finds its scope checkout from disk, and reads the branch from the ledger's `**Branch:**` line
rather than guessing it from the slug. A chained command refreshes the run lock's modification time when
the lock exists, and never creates one. **How it works: Run state on the scope anchor** covers the
snapshot each write publishes to the anchor.

## Execution tiers and their reviewers

`/superdev:implement` derives the tier from the slice count on every run. Three slices or fewer is
`lite`. More than three is `full`. `/superdev:plan` names the tier a plan triggers.

On the **full** tier, each unblocked slice runs in parallel, in its own slice worktree, with its own
`implementer` subagent. A `behavior` slice then gets two reviews before the controller merges it. The
`slice-reviewer` checks the slice against its specification and re-runs the suite itself. The
`simplicity-reviewer` scans the slice diff for over-engineering, and the controller applies the cuts it
warrants. A `mechanical` or `docs` slice gets neither review: the suite is its net. The controller alone
merges, which the `merge-guard` hook enforces.

On the **lite** tier, the controller implements each slice itself, test-first, in one scope worktree.
There are no slice worktrees, no parallel workers, and no per-slice review. The controller performs the
documentation pass inline before it hands off.

The whole-scope review step differs between tiers in one reviewer. `final-reviewer` always runs. It
checks plan alignment and invariant compliance first, then reviews adversarially on five axes:
correctness, consistency, whole-scope brevity, security, and performance. The `simplicity-reviewer` runs
on a `lite` scope, where it is the run's only over-engineering pass. On a `full` scope the review skips
it, because every behavior slice already had a per-slice pass (ADR 0037). Duplication that only the
integrated view reveals belongs to `final-reviewer`'s brevity axis.

The `simplicity-reviewer` is the over-engineering reviewer. It reads a diff for unnecessary complexity
only. It names what to delete, what the standard library ships, what the platform does natively, which
abstraction has one implementation, and which logic shrinks. It ends with the net lines it could remove.
It is read-only, and its findings are advisory: they never block a merge or a handoff on their own.

Every dispatch names its model explicitly, which the `model-explicit` hook enforces. `final-reviewer`
runs on `opus`, `slice-reviewer` on `sonnet`, `simplicity-reviewer` on `haiku`, and an implementer on
`haiku` for a mechanical slice or `sonnet` for a judgment slice.

## Unattended runs

Each chain command accepts `--unattended` as an argument to that one invocation. It is never written to
the run root, so an interrupted unattended run leaves the next command asking its questions as it always
does (ADR 0016). A command carrying the token never asks a question and never starts an interview
command such as `/superdev:setup` or `/superdev:plan`.

At each stop, the command takes the standing answer written for that stop. A stop with no standing answer
blocks: the command moves the scope anchor to `blocked`, comments on it naming the stop and the reason,
and leaves the scope branch standing. Whoever invokes a chain command passes the token, a person or an
external loop. superdev ships no driver for it. `/superdev:ship`, `/superdev:verify-ship`, and
`/superdev:wrap-up` carry no unattended mode.

## Where the chain waits for a human

The chain stops after every command. Each one prints the next command. The conversation is disposable
at that point, because the ledger, `dod.md`, and the scope branch carry everything the next command reads.

Inside a command, an attended run stops to ask at these points:

- `/superdev:implement` finds the feature unreleased in the slice store, or finds contradictions between
  slices.
- `/superdev:review` returns a finding, a broken criterion, or a red suite, and asks once what to fix.
- `/superdev:submit-pr` finds a step that has not run, or an unresolved defect standing.
- A fix loop reaches its cap with a Critical or Important finding remaining. The run stops with an
  unresolved defect recorded, and a human resumes it.

The chain ends at `/superdev:submit-pr`. Merging, verifying the deployed system, and closing the anchor
are human-only commands, and no unattended run reaches them.
