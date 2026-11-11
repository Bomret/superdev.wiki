This page explains how `/superdev:review` fixes the Minor findings of an ad-hoc review without a plan.
An ad-hoc review is one with no superdev run behind it: a range, a branch, a path, or standing code.
Without this step, a few-line fix would cost a whole scope: a plan, a scope branch, a pull request, ship,
and wrap-up.

## When the review offers it

The review asks one question, fix the Minors inline or leave them, when every condition holds:

- You run the review attended, without `--chained` or `--unattended`.
- No Critical or Important finding stands, and the focused test run did not fail.
- At least one Minor finding stands. A warranted over-engineering cut counts as a Minor finding.
- The subject ends at a commit: a range, a branch, a path diff over committed changes, or standing code.
  Uncommitted changes in the working tree get no offer, because superdev does not commit your work in
  progress.
- No `review-fix/` branch exists yet for the reviewed commit.

A Critical or Important finding gets no inline fix. The review names `/superdev:plan`. A
remainder of only Minor findings that you leave, or that gets no offer, names no next command.

## What a yes does

The fix never touches your checkout. Your `HEAD`, index, working tree, branches, and tracked `.gitignore`
stay as they are.

1. The review cuts a new branch `review-fix/<short SHA>` from the reviewed commit, into a fix worktree
   under the main working tree's `.superdev/review-fixes/`. Where `.superdev/` is not ignored, it adds it
   to the repository's `info/exclude`.
2. It runs the repository's prepare command in the fix worktree.
3. One `implementer` fixes the whole list there. The review itself fixes nothing.
4. One focused test run covers the paths the fix changed.
5. The review's own `final-reviewer` re-reviews only the fix's commits, closes or keeps each listed
   finding, and reports any defect the fix introduced.

That is the only cycle: no second fix, no full-suite run, and no further over-engineering pass.

## What you get

The report names the branch, its commits, what changed, the test result, and what the re-review still
lists. It also says how to bring the branch in: `git merge review-fix/<short SHA>`, or a cherry-pick of
its commits. The review merges, pushes, and opens nothing. It removes a clean fix worktree and keeps the
branch. A dirty worktree stays, and the report names it.

When the re-review still lists a Critical or Important finding, or the focused run failed, the review
names `/superdev:plan`. Otherwise it names no next command and names the fix branch.

When a step fails before the fix lands, such as an existing branch, a failed prepare command, a denied
dispatch, or a fix with no commit, the review stops, says why, and leaves no new empty branch or worktree.
