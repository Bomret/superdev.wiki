superdev writes tests on your behalf, one slice at a time. Each slice is judged on its own, so nothing
in the loop ever asked what the suite costs as a whole. In a repository where superdev has built many
features, that shows up as a suite taking minutes: tests that re-prove a case an earlier slice already
covered, and tests that start a containerized database to check something an in-memory fake would have
checked just as well.

This page describes what superdev does about that, and what you can do with it.

## What the implementer does

Before writing its first failing test for a slice, the implementer looks at the tests that already
exercise the interface it is about to test. It reports what it found. This is what makes its existing
"replace, don't layer" rule usable — you cannot replace a test you never looked for.

When it picks a fixture, it takes the cheapest one that actually proves the behavior. A heavy fixture —
a container, a real database, a live network — is for the case where that integration *is* the behavior
under test, not for the case where it is merely the most realistic option available.

Both apply whether superdev runs your slices through subagents or inline, so the rule does not depend on
how large your plan happened to be.

## What review looks for

The review checklist carries two smells:

- **Redundant test coverage** — a new test re-proving a case an existing test already covers. The report
  names the covering test's location, so you can decide which of the two to keep.
- **Overweight fixture** — a test standing up a heavier fixture than its behavior needs. The report
  names the lighter form.

Which reviews see them depends on your plan's size. A plan of more than three slices is reviewed per
slice *and* as an integrated whole, so both passes apply the lens. A plan of three or fewer has no
per-slice review at all, so the lens applies once, at the whole-scope review.

## Auditing a suite you already have

The two smells above only stop new bloat. For a suite that is already slow, point an ad-hoc review at
it:

```
/superdev:review tests/
```

A path resolves to the *diff* under it, which on a clean checkout is empty; where it is, the review falls
back to the files under that path as they are, and reports what it would prune. Untracked files are
staged first, repo-root wide, so a test file you haven't committed yet is included rather than silently
skipped. The over-engineering reviewer is skipped for this — its rubric reads a diff, and it targets
production code rather than tests.

The review is read-only, as every ad-hoc review is. It reports; you decide what to delete.

This works for any path, not only a test tree — reviewing an existing module you never changed now
produces findings instead of silence.

## What this deliberately does not do

superdev does not measure your suite's runtime, does not enforce a runtime budget, and does not prune
anything itself. It reports a judgment about specific tests, with the cheaper alternative named, and
leaves the decision with you.
