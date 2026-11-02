Every ADR and every invariant takes the next free number when `/superdev:plan` records it. Two scopes that run in parallel can still take the same number. Their files have different names, so git reports no conflict, and the duplicate would land without a warning. superdev compares the numbers themselves at both points where a scope branch takes in the base branch.

## Where you meet it

- **At implement start.** The base step brings the base branch into the scope branch. Before it merges, it checks each ADR number and invariant id that the scope adds. When the base already holds one, the scope's number moves to the next free one, and every citation on the scope branch follows. The run's report names each renumber, old and new.
- **At ship.** Before `/superdev:ship` merges the base one last time, it runs the same check. A collision stops ship, and nothing merges. Ship names each collision and the number it should take. Renumber on the scope branch, then run `/superdev:review` and `/superdev:ship` again.

## What counts as a collision

- An ADR number that the scope adds in one ADR directory, and that the base already holds there under another path. A file the scope renames into a number counts as added. Each bounded context with its own `docs/adr/` is compared on its own.
- An invariant id that the scope adds to `docs/invariants.md`, and that the base already holds with different entry text.

Two cases are no collision. The same ADR file, or an identical invariant entry, on both sides means the scope took it in from the base. A base ADR at a path the scope started from, which the scope has since renamed or replaced, no longer carries the number after the merge. A file the base itself renamed or added is a different ADR, so renaming one ADR to two paths, one on each side, collides.

The next free number is free on every other live run too. Both points compare against each other running scope whose branch exists, so two collisions never take one number. A run whose branch is gone is skipped and never blocks another run.

A repository without an ADR directory or an invariant register has nothing to compare, and the check reports nothing.

## Configuration

Nothing to configure. The check reads the ADR directories and the invariant register at their documented paths.
