A plan of three slices or fewer runs on the **lite** execution tier, where superdev's controller
implements every slice itself instead of dispatching implementer subagents. On that tier the controller
also writes the documentation, in its own context, as the last step of the run.

## Why it works this way

Writing documentation wants context. Checking it wants fresh eyes.

A lite run finishes holding the whole scope: it read every specification, wrote every test, and made every
decision. Dispatching a separate writer afterward pays a second time to rebuild that same picture from a
commit diff. So the controller writes the docs while it still knows them, and `/superdev:document` keeps
only the part a hot context cannot supply — the cold reader that never saw the work and therefore catches
claims the author cannot see are wrong.

The **full** tier keeps its dispatched writer. Its slices are built in parallel worktrees and merged one
at a time, so per-slice documentation edits would collide on shared files such as the root `AGENTS.md`.

## What you see

A lite run's `/superdev:implement` ends by updating the in-repo docs and the knowledge base, then hands
off to `/superdev:review` as before. Nothing new to run.

`/superdev:document` on that scope is cheaper than it used to be:

- It dispatches the `doc-reader` alone, over the doc files the run's own commits touched.
- It dispatches nothing at all when those commits touched no doc file.
- A reader finding still gets exactly one `doc-writer` fix round, most-severe-first.

## When the full writer comes back

Three cases put the dispatched `doc-writer` back in the loop, each on purpose:

- **The review had to fix something.** `/superdev:review`'s fix loop landed commits, so the documentation
  written before it is stale. The review clears the run's record of the pass and the next
  `/superdev:document` runs the writer.
- **The run ended early.** An interrupted lite run never reached its doc step, so it recorded no pass and
  the writer runs as it always did.
- **The run was full-tier.** Nothing changed there.

## Configuration

None. The behavior follows from the tier, which superdev derives from the slice count on every run and
never persists. `/superdev:document` still runs on demand against any range, and `/superdev:document
audit` is unaffected.
