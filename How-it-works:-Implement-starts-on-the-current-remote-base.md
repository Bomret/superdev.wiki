
`/superdev:plan` cuts the scope branch from your local base branch. Some time can pass before you run
`/superdev:implement`. In that time another scope can ship, or the code host can merge pull requests that
your clone never fetched. Without a check, every slice would build on the old base, and the drift would
show only at `/superdev:ship`, after the review and the documentation pass already ran.

So every `/superdev:implement` run brings the remote base into the scope branch before its first slice.
This happens on every invocation, including a run that resumes after an interruption. The run runs no
test suite before the first slice.

## What the run does

1. It checks that the scope's checkout has no uncommitted change and no unfinished merge. If it finds
   either, it stops and discards nothing. One exception exists for a small plan (three slices or fewer,
   the inline tier): when a slice is in progress, the uncommitted change is that slice's own work. The run
   then skips the whole base step, says so, and resumes the slice. The next invocation brings the base in.
2. It fetches the base branch from the remote named in `docs/agents/code-management.md`. The fetch never
   asks for a password and has a time limit.
3. It moves your local base branch forward to the fetched commit, but only when no worktree has that
   branch checked out and the move is a fast-forward. This changes a branch pointer and no files. If git
   refuses, the run says why and leaves your local base branch where it was. Step 4 runs either way.
4. It merges the fetched commit into the scope branch, in the scope's own checkout. Your own checkout is
   never touched. Whether the merge was needed or the scope branch already held the commit, the run
   records the fetched commit in the run's ledger.

Then the run starts its slices.

## Where the merge is tested

`/superdev:implement` runs no full test suite. The full suite runs once per scope, in `/superdev:review`,
after the review's verdict comes back clean. That run tests the merged base together with every slice. At
its entry, the review runs the cheaper focused command over the files the scope changed, so a test the
base broke usually shows up before the reviewer reads the code.

A test that the base broke can fail while a slice is being built. The builder names it as a failure the
slice did not cause, does not fix it, and does not block the slice on it. The review's fix loop repairs it.
An unattended run behaves the same way.

## Why the run records the fetched commit

Review, the documentation pass, and the hand-off to the final reviewer all look at this scope's own commits
only. They start from the scope's range base. Your local base branch often stays behind the fetched commit,
because git will not fast-forward a branch that a worktree has checked out. If the range started from the
local base, the merged remote commits would show up as the scope's own work. The recorded commit lets the
run start the range after them. The range base is the newer of the merge base of your local base branch and
the scope branch, and the recorded commit, when that commit is part of the scope branch. A scope with no
recorded commit uses the merge base alone.

## Conflicts

The scope branch carries the glossary, ADR, and invariant changes that `/superdev:plan` wrote, and
other scopes edit the same files. Most conflicts there are additions on both sides, so the run keeps both.
An ADR or invariant number that this scope added, and that the base also took, moves to the next free
number, and the run updates every reference to it and reports the change. A number the base already
holds never moves. When the two sides made incompatible decisions, the run aborts the merge, leaves the
checkout clean, and asks you to resolve the conflict. An unattended run blocks.

## When the remote cannot be reached

No remote, a failed fetch, a fetch that runs out of time, or a remote without the base branch: the run
continues on your local base branch, records no fetched commit, and records a degraded pass. Repeated
offline runs record the same reason once. The pull request body lists it, so a reviewer knows the base was
not refreshed.

The decisions are ADR 0120 and ADR 0192 in the repository.
