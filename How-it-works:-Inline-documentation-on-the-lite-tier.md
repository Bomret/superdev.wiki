A plan of three slices or fewer runs on the **lite** execution tier, where superdev's controller
implements every slice itself instead of dispatching implementer subagents. On that tier the controller
also writes the documentation, in its own context, as the last step of the run.

## Why it works this way

Writing documentation wants context. Checking it wants fresh eyes.

A lite run finishes holding the whole scope: it read every specification, wrote every test, and made every
decision. Dispatching a separate writer afterward pays a second time to rebuild that same picture from a
commit diff. So the controller writes the docs while it still knows them, and `/superdev:document` keeps
the part a hot context cannot supply — the cold reader that never saw the work and therefore catches
claims the author cannot see are wrong — and dispatches the writer as well, so every pass names the docs
it judged current and every pass gets a reader test.

The **full** tier keeps its dispatched writer. Its slices are built in parallel worktrees and merged one
at a time, so per-slice documentation edits would collide on shared files such as the root `AGENTS.md`.

## What you see

A lite run's `/superdev:implement` ends by updating the in-repo docs and the knowledge base, then hands
off to `/superdev:review` as before. Nothing new to run.

`/superdev:document` on that scope runs as on any run (ADR 0219):

- It dispatches the `doc-writer`, which reconciles what the inline pass left and names every doc it
  judged current.
- It dispatches the `doc-reader` over the docs the writer changed, the docs it judged current, and the
  knowledge-base pages the run staged, with the scope's own commits as the range.
- A reader finding still gets exactly one `doc-writer` fix round, most-severe-first.

## Why the run records the inline pass

The ledger records that the controller wrote the docs, and `/superdev:review`'s fix loop clears that
record when it lands commits, because the docs written before it are stale. `/superdev:document` takes no
decision from the record, so a run whose review fixed something and a run whose review changed nothing
get the same document step.

## Configuration

None. The behavior follows from the tier, which superdev derives from the slice count on every run and
never persists. `/superdev:document` still runs on demand against any range, and `/superdev:document
audit` is unaffected.
