## What it does

A superdev run tests each slice where the slice is built and reviewed, and tests the integrated scope once,
as a whole, before the review. A merge itself runs no test command.

- **Each slice.** The implementer runs the slice's tests as it builds the slice. On a plan of more than
  three slices, the slice reviewer runs them again on its own. On a plan of three slices or fewer, the run
  builds each slice inline and runs its tests before it commits the slice.
- **The integrated scope.** Once every slice is on the scope branch, the run runs your full test command
  once. A red result starts a fix loop before the run hands the scope to the review. This run catches two
  slices that each pass alone and break together.
- **A base merge.** When the run brings your base branch into the scope branch, at the start of
  `/superdev:implement` and in `/superdev:ship`, it runs the full test command once right after the merge. In
  `/superdev:ship`, a configured whole-repo command replaces the full command.
  A red result in `/superdev:implement` dispatches no slice: an attended run asks which slices fix it and
  runs only those, and an unattended run stops. A red result in `/superdev:ship` merges nothing.

A slice that meets a failing test it did not cause reports it, and the fix loop on the integrated scope
repairs it.

A merge or pull you make yourself, outside a superdev run, runs no test command.

## Where you meet it

You meet it during `/superdev:implement` and `/superdev:ship`. The run's own output shows each result, and
the run trace records each run.

## How to configure it

The run uses the commands in `docs/agents/verification.md`, which `/superdev:setup` writes: the full command,
and the focused command each slice runs over its own changed files. With no test command configured, no
run happens, and the run records none.
