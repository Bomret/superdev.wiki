A suite superdev has driven for many scopes grows tests that re-prove a case an earlier slice already
covered, stand up a container to prove what a fake proves, or exercise a component that is gone. Every
merge and every CI run pays for all of them. Code written before superdev, or outside it, has the
opposite problem: functions no test calls, and functions tested on the success path alone.
`/superdev:review-tests` finds both, and hands you a triaged list of what to do about it.

Every run does two audits. The **cost audit** prices the tests that exist. The **gap audit** reads the
code outside your test paths and names what no test proves.

It is read-only from start to finish. It writes no test, runs no coverage tool, runs no fix loop, opens no
branch, and leaves every tracked file untouched.

## Running it

```
/superdev:review-tests            # the whole repository
/superdev:review-tests src/api    # just that path, for both audits
```

Before it audits anything, the run states the test set and the source set it will read: each one's file
count, what it was derived from, and how the source set is split into batches. Say the word if a set is
wrong.

The test set comes from your test command. The source set is every tracked file outside your test paths
(the `## Test paths` section of `docs/agents/verification.md`, or the defaults when you have none), minus
docs, configuration (dot-prefixed files included), lockfiles, binary assets such as images, fonts,
archives, and media, any `vendor/` or `node_modules/` directory, and the `dist/` and `build/` directories
at the repository root. A
repository with no test file still gets a gap audit, and one with no source file still gets a cost audit.

## Configuring the timing command

Add a `## Timing command` section to `docs/agents/verification.md` with the command in a backtick span:

```markdown
## Timing command

`npx vitest run --reporter=verbose` — prints per-test durations.
```

**Use a backtick span, not a fenced code block.** superdev reads the fenced blocks in that file and takes
the first two as the full and focused test commands. A fenced timing command would be run
as the focused suite in any repository that configures no focused command.

The audit runs the command through the test verb's timing kind, `scope.js test timing`, never on its own.
So the timing run holds a test slot like every other superdev test run: at the default of one slot it never
runs beside another superdev test run of the same repository, whose load would inflate the very durations it
measures. Where your runner prints no per-test durations, the total the audit reports is the command's own
run time, which the verb prints as `test: timing ran <ms> ms` and which leaves out any wait for the slot. The
report says when its durations may include other runs anyway: when `verification.testSlots` in
`.superdev/info.json` allows more than one run at once, or when the run held no slot. You can run the same
timing run yourself with `node <plugin root>/scripts/scope.js test timing`; it refuses, naming
`## Timing command`, when the section holds no command.

`/superdev:setup` proposes this command for a runner that reports durations, and records the reason when
your runner reports none. Without the section, a run still reports — the cost audit labels itself
`unmeasured` and ranks its findings by judgment instead of by seconds. The gap audit needs no timing.

## What the cost audit reports

Five categories, ranked by cost:

| Category | What it names |
|---|---|
| Redundant coverage | A test re-proving a case another test already covers, with that test's location |
| Overweight fixture | A container, a real database, or a live network where a fake or a direct call proves the same thing |
| Tautological test | An assertion that recomputes the expected value the way the code does |
| Dead or ignored test | A test whose subject is gone, or which the runner skips |
| Expensive test | A measured duration out of proportion to what the test proves |

One auditor reads the test tree in one pass and never splits it, because a redundant pair has two halves
and a split read sees only one of them. Any part too large for that pass is named in the `Unread:` line.

## What the gap audit reports

Two categories, in a table of their own:

| Category | What it names |
|---|---|
| Untested | A function, method, or class no test reaches. A file no test reaches at all is one finding listing its exported symbols |
| Missing case | A symbol whose tests leave out a named case: null, empty, negative, out of range, invalid input, or a failure path |

A test reaches a symbol through a caller, a spawned process, a command, or a registry too, so indirect
coverage counts. A test of a same-named function in another module does not. The table is ranked by risk:
trust boundaries first (parsing outside input, I/O, authentication, money), then exported symbols, then
internal ones. Each finding carries a one-line reason for its rank.

The gap audit reads statically, so every finding is labelled `static`: a judgment from reading the code,
not a coverage measurement. A large source set is split into directory batches that are read in
parallel.

Both auditors end their reports with an `Unread:` line: `none`, or each file they did not read in full. The
report carries one combined line: each audit's and each batch's paths, every batch that never returned, and
any part of the test tree too large to sweep. An audit that did not run, such as a cost audit over a
repository with no tests, reads `not run` with its reason, never `none`. "The suite earns its runtime." and
"No test gaps found." appear only when nothing went unread.

## Agreeing with it

A dead or ignored test is a fact, so it goes through without a question. Everything else is put to you in
a single round of checkboxes, one question for cost findings and one for gap findings, where **ticking a
box means you disagree**. Each one you tick is then discussed on its own:

- A cost finding is dropped when you name what the test proves that nothing else does.
- A gap finding is dropped when you name where the case is already covered, or why it needs no test.

Any other answer keeps the finding, labelled `disputed`. Findings past what one round holds carry into the
intent labelled `unconfirmed`. Nothing is built from them unread: `/superdev:plan`'s own interview is the
second gate.

## What you get

The surviving findings of both audits land as a plan-ready intent record in the slice store, and the run
prints the `/superdev:plan` line that names it. Where the record cannot be written whole, the intent stays a
file under `.superdev/brainstorm/`, and the report says it exists only in this checkout. A run where neither audit finds anything says so
and writes nothing. A run where one audit finds nothing says which.

`/superdev:sweep` runs the same two audits as its test leg, and ranks the gap findings alongside the
other legs' findings.

