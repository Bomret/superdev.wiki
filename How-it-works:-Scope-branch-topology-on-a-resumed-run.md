`/superdev:implement` cuts one branch per feature, named after the feature label. This page explains what
that step does when the branch already exists.

## Run kind

Every run is one of three kinds. Phase 0 decides which, and both execution playbooks read the answer.

| Run kind | What it means | What the branch step does |
|----------|---------------|---------------------------|
| `fresh` | No ledger and no scope branch. | Cuts the branch from the base branch. |
| `appended` | A shipped ledger was rotated aside. The branch may still exist. | Reads the branch name from the ledger, then reuses the branch or cuts a fresh one. |
| `resumed` | A live ledger. The branch holds slice work that is not merged yet. | Switches to the branch. Cuts nothing. |

A `fresh` run that finds a branch already carrying its name stops instead of cutting one. That branch
belongs to an earlier scope. A non-squash merge left it standing after its run root was reaped. The run
names the branch it found and waits for someone to rename or delete it.

## The appended-run test

A second run over one feature happens whenever `/superdev:plan` appends slices to a feature that already
has them. `/superdev:ship` opens the pull request from the scope branch and never deletes that branch, so
the branch is often still there when the next run starts.

The run reads the branch name from its own ledger. It then checks whether that branch still exists with
`git rev-parse --verify`. A branch that fails this check is gone. Nothing survives to reuse, so the run
cuts a fresh branch from base, exactly as a `fresh` run does.

A branch that verifies is tested for containment with `git merge-base --is-ancestor`. Base holding every
commit on the branch means reuse loses nothing, so the run fast-forwards the branch to base and continues
without asking.

Commits that exist only on the branch make that test fail. The run prints those commits and asks what to
do. It never resets the branch on its own. A forcing flag would reset the branch and leave the earlier
slices unreachable from any branch, while the run ledger still records them as merged.

## What you may need to do

Your code host decides how often you see the question.

- **The host deletes the branch when the pull request merges.** The branch is gone. The next run cuts
  fresh with no question.
- **The host merges without squashing and keeps the branch.** The branch verifies and passes the
  containment test. You never see the question.
- **The host squash-merges and keeps the branch.** The branch verifies. The squash puts a new commit on
  base, and the branch's own commits are not ancestors of it, so the containment test fails. The run
  shows you the commit list and asks.

Renaming the branch is the remedy the run prints: `git branch -m <branch> <branch>-<date>`. The commits
stay reachable and the next run cuts a clean branch.

An unattended run (`--unattended`) blocks instead of asking, and opens nothing.

## Resuming a run

A resumed run is normal, not an error path. Its branch holds unmerged slice work, which is the point, so
neither the presence check nor the containment test runs. The full tier switches your checkout onto the
branch and stops if that checkout has uncommitted changes. The lite tier keeps working in its scope
worktree, and recreates that worktree from the existing branch when `/superdev:ship` has already removed
it.

See also: ADR 0028, and ADR 0004 for the append mode that makes a second run ordinary.
