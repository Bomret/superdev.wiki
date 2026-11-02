A superdev run records two different kinds of trouble, and they answer different questions.

- **`**Degraded:**`** says how much of the chain actually ran. A dispatch the permission classifier
  denied, or a pass that could not reach what it needed.
- **`**Unresolved:**`** says whether the branch is sound. A defect the run found in your code and left
  standing.

This page covers the second.

## When an entry appears

A command writes an unresolved entry where the run **gives up**, never where the defect first appears:

- `/superdev:review`'s fix loop reaches its 3-strike cap with the scope still red.
- You decline a fix the review offered.
- The run is unattended and blocks at that cap.

A defect that gets found and then fixed leaves no trace. Nothing was left standing, so nothing is
recorded.

## What it looks like

```markdown
**Stage:** reviewed
**Unresolved:**
- scope suite red at the 3-strike cap — two fixture assertions in the payment path (2026-08-14)
```

`/superdev:status` reports it as an `unresolved:` line, alongside `degraded:`.

## What `/superdev:ship` does about it

Shipping is the one outward-facing step, so it is where the record is acted on.

- **Attended** — ship names what stands and asks once. Decline and it opens no pull request. Confirm and
  it opens the request and records that the scope shipped with the defect standing.
- **Unattended** — ship refuses, opens no pull request, and names what stands. The unattended run
  stops for that scope.

The pull-request body carries the bullets under their own heading, separate from `## Degraded passes`. A
run with no entries gets no empty heading.

## Clearing it

A run that comes back, fixes the defect, and gets a green suite clears the line:

```sh
node "${CLAUDE_PLUGIN_ROOT}/scripts/scope.js" unresolved clear --root <run-root>
```

Clearing is wholesale rather than per-bullet. The run that fixes the defect re-verifies the whole scope,
so there is nothing to match a bullet against. A run that fixes one defect of several stops at the cap
again and writes a fresh entry.

## What wholesale clearing misses

`unresolved clear` drops every bullet, not only the one a fix addressed. A green suite that re-verifies
the whole scope makes that safe, because the suite examines exactly what the red suite recorded.

`/superdev:review` can also write an entry from a declined finding that no test asserts, such as a
missing error path or an architectural objection. On a resumed review, a green exit run with a clean
verdict clears that bullet too, even though the suite never examined it.

The normal chain order keeps this rare. `/superdev:review`'s own clean-verdict clear stays the primary
path, and it re-examines findings before it clears them. Only a resumed run reaches the other path.

## What is not an unresolved defect

A **blocked slice**. It already carries a durable record — its own `blocked` status in the ledger's slice
table. The `**Unresolved:**` line is for scope-level defects, which had nowhere else to live.
