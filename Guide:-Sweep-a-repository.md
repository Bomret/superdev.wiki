A repository you have driven for many scopes accumulates drift. Code that two slices implemented twice,
documentation describing a shape the code left behind, tests re-proving a case an earlier one already
covered, and configuration naming a command the toolchain dropped. None of it fails a build. All of it
costs you the next time someone reads the repository.

`/superdev:sweep` is the periodic pass that finds it.

## What it does

The sweep runs four read-only legs over the tree and merges what they find into one ranked report:

| Leg | What it looks for |
|-----|-------------------|
| Code | Correctness, security, duplication, and convention drift in the standing code |
| Documentation | Claims the repository no longer supports, read cold and grounded against the code |
| Tests | Dead and expensive tests, ranked by measured cost |
| Configuration | Config documents that are absent, and configured facts the repository no longer supports |

It then puts the judgments to you in a single round, and writes the ones that survive as a plan-ready
intent record in the slice store. Run `/superdev:plan` on that record and the findings become slices.

## Running it

```
/superdev:sweep
/superdev:sweep plugin/
```

With no argument the sweep covers the whole tree. A path narrows the code and test legs to that subtree;
the documentation and configuration legs always read their own fixed set regardless. This is how you
handle a repository too large to read in one pass — the sweep tells you when it hits that ceiling, and
names what went unread rather than reporting silently on a fraction.

## It writes nothing

The sweep is read-only on the repository. Its one write is the intent record, or, where the record cannot
be written whole, the intent file under the git-ignored `.superdev/brainstorm/` directory. It changes no
tracked file. Two sweeps of the same tree on one day leave two records.

This holds even where a leg would ordinarily act. `/superdev:document audit` run directly repairs what it
finds, and `/superdev:review-tests` run directly asks you about each judgment and writes its own intent record.
Invoked as legs of a sweep, neither does: they hand their findings back and the sweep decides. Running
either command yourself is unchanged.

## When to reach for it

The sweep is a survey, not a gate. It sits outside the plan and implement chain, and nothing in a feature's lifecycle waits on it. Reach for it on your own clock: before a release,
before handing the repository to someone else, or on whatever interval your drift accumulates at.

For a single change, `/superdev:review` is the faster answer. The sweep earns its cost when the question
is about the repository rather than about a diff.
