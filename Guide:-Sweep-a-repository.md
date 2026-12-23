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
| Configuration | Config documents that are absent, configured facts the repository no longer supports, and an `## Agent skills` block or tool names that do not fit `docs/agents/` |

The configuration leg reads `docs/agents/` and the `## Agent skills` block of the root instruction files. A block
that disagrees with its document, and a superdev command or path left in the block or under `docs/agents/`, reach the
intent as facts. A seed gap is a judgment you decide. A disagreement that the documentation leg reports too is listed
once, under configuration.

It then puts every judgment to you, in rank order, across as many questions as it takes, and writes the
ones that survive as a plan-ready intent record in the slice store. A question you leave unanswered does not
drop its judgments: they reach the intent labelled `unanswered`. Run `/superdev:plan` on that record and the
findings become slices.

## Running it

```
/superdev:sweep
/superdev:sweep plugin/
```

With no argument the sweep covers the whole tree. A path narrows the code and test legs to that subtree;
the documentation and configuration legs always read their own fixed set regardless. This is how you
handle a repository too large to read in one pass.

## What went unread

Before the legs run, the sweep makes a size caution, the forecast: which subtrees one pass would likely
miss. A forecast is a guess, so the report checks it afterwards. Each reader the legs dispatch ends its report with an `Unread:` line:
`none`, or each path it did not read in full. The report's **Swept set, reconciled** table holds one row per
leg: the leg's own set, what the forecast named, what the leg reported, the unread paths the forecast missed,
and the forecast subtrees the leg read after all. A leg that returns no line reads `not reported`, never
`none`. The configuration leg reads its small fixed set whole and shows `exempt`.

For each unread path the report names a narrower `/superdev:sweep <path>` that would cover it (a narrowing
pointer), or says that none exists: the documentation leg reads its fixed set whatever the path. The table
and these pointers
appear even when nothing survives, and the intent record carries them.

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
