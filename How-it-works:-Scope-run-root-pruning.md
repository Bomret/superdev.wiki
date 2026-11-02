superdev keeps a **run root** for every scope: `.superdev/scopes/<scope>/` holds `ledger.md` and
`dod.md`, the post-mortem trail for that run. A `Stop` hook, `scope-prune`, deletes that directory once
the run is finished and stale. A run root stays in place until all of the conditions below hold.

## When a run root is removed

`scope-prune` deletes a scope's run root only when every condition holds:

- The scope's branch is **merged into the current branch, or gone**.
- The run root has sat untouched for **7 days or more**.
- The ledger's stage reads **`closed`**, which `/superdev:wrap-up` writes. A run at `shipped` is never reaped.
- No `scopetree` or `slicetrees` directory remains under the run root.

Any one condition failing keeps the run root in place. The hook never guesses, and it never touches a run
still in progress.

## Why "merged or gone"

An ordinary merge keeps every commit's ancestry, and `git branch --merged` lists the branch once it does.
A **squash merge** does not. It folds every commit into one, so none of the original commits become
ancestors of the base branch. `git branch --merged` never lists a squash-merged branch, no matter how long
you wait.

A code host that squash-merges also deletes the source branch afterward. That deletion is the only local
trace the merge leaves behind. `scope-prune` treats a gone branch the same as a merged one, so a
squash-merged scope is reclaimed like any other finished scope.

A prune rule that relies on ancestry alone never fires for a squash-merged scope. A prune that does not run
makes no noise, so the gap stays invisible. The "merged or gone" test closes it.

## Fail-closed on absence

`scope-prune` reads branch absence only from refs the repository already holds, local and
remote-tracking together. A remote-tracking ref you have not fetched still counts as present. An
unfetched repository never prunes a scope on stale information. When the hook cannot tell whether a
branch is truly gone, it leaves the run root alone.

## Watching a scope near the end of its run

`/superdev:status` collapses a scope whose ledger stage reads `shipped` or `closed` to one line, such as
`<scope>  (closed)`. The line replaces the usual slice tally.

A `closed` line means `scope-prune` reclaims this run root once it goes stale. A `shipped` run is not
reclaimed until you run `/superdev:wrap-up`.

A degrade record or a staged knowledge-base page for that scope still shows underneath the collapsed
line. Nothing else records either one.

## Keeping a run root longer

superdev has no built-in way to extend the seven-day window for one scope. To keep a run root past that
point, copy it elsewhere before the window elapses.
