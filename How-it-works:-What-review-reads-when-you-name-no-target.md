`/superdev:review` with no argument and `/superdev:review .` at the repository root review the same
subject. Both mean "the current state of this repository", so the spelling you type does not change
what review reads.

## What review reads

Review tries each step in order and takes the first one that finds a subject:

1. **Uncommitted changes.** When the working tree has changes, review reads them. When a scope run waits
   for review, review names it in one line, so you know it passed one over.
2. **The branch against base.** When the current branch has commits ahead of the base branch, review
   reads them.
3. **A scope run.** Review looks for scope runs that wait for review (stage `merged` or
   `documented-unreviewed`). It reviews one run against its Definition of Done. With several, it asks
   which one, and an unattended run stops and lists them.
4. **The whole repository as it stands.** When no step above finds a subject, review reads every file at
   `HEAD`. It first lists every scope run with its stage, so you see a run you meant to name. This review
   only reads: it writes no run state and fixes nothing, also in an unattended run.

## Where you meet it

You type the command by hand. The implement chain always passes an explicit range or scope, so it never
reaches these steps.

## What stays a path, and what stops

- `.` from a subdirectory reviews that directory: its changes, or its files as they stand. A submodule,
  a nested repository, and another worktree's root are paths too. Only a path whose top level is the
  repository's own top level counts as no argument.
- An argument that names nothing review can resolve, such as a mistyped branch or scope, stops with the
  argument named. It never falls through to a whole-repository review.
- A path outside the checkout stops with the argument named, and so does `..` at the top level.
- A ref must name a commit. A name such as `HEAD:README.md` names a file, so review stops on it.
- A branch or range accepts git's revision syntax, such as `HEAD~3`, `main^`, or `@{u}`. A range may leave
  one half empty: `main..` and `..main` read the empty half as `HEAD`. A range with both halves empty
  stops.
- A branch or range that holds whitespace or a shell character, or starts with `-`, is refused before it
  reaches git.

Under `/superdev:sweep`, review skips step 3, so a sweep never starts a scope review.
