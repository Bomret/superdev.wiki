superdev writes tests on your behalf, one slice at a time, and runs your suite at fixed points of a scope run.
This page covers when a run runs your tests, how a run reuses a pass, what keeps the suite cheap, and how to
configure all of it. **Guide: Scope the test runs** covers configuring the full command and the selector step by
step.

## The two test commands

superdev runs two kinds of test command. A **file run** runs named test files, through `scope.js test path <file>... --
<command>`, and the command filters to those files by the runner's own means. The **full command** is the first
fenced block of `docs/agents/verification.md` outside its `## Prepare command`, `## CI`, `## Complete selector`, and
`## Test runners` sections and runs whatever your repository calls its full suite, an affected form
included. Every run inside a slice's build loop and a review's fix loop is a file run. The full command runs once
where a scope's integrated work is judged.

## When a run runs your tests

A run tests each slice where the slice is built, and takes the full-suite evidence for the integrated scope at the
run handoff and at ship.

- **Each slice.** The implementer runs each increment's one test file once, through `test path <file> -- <command>`.
  After the last commit, one file run over the test files the slice changed is the final check. The run first
  lists them with `scope.js test files --since <ref>`, which takes the paths from git: committed and uncommitted changes
  plus untracked files git does not ignore. It then names them in your runner's own form through `scope.js test path
  --listed <ref> <file>... -- <command>`, which runs the command exactly as given. A slice that changes no test file makes no final run. On a plan of three `behavior` slices or fewer,
  the run builds each slice inline and runs its tests before it commits the slice. No slice runs the full suite, and the
  slice reviewer reads the slice's recorded runs from the run trace. Every test run, in the main session and in a subagent, runs in the background,
  and the run waits it out (**One run at a time**, below).
- **The run handoff.** When the last slice has landed, `/superdev:implement` makes the one full run of the build,
  `scope.js test full` in the scope checkout on the tip, and records its result. It makes the run only where
  `docs/agents/verification.md` names no check in its `## CI` section and has a full command. A red result blocks
  nothing there: the scope review reads it as red evidence, and asks you whether to set it aside.
- **The scope review.** `/superdev:review` starts no full-suite run. At entry it reads two kinds of red
  evidence: a red suite record at the tip or an ancestor of it, and a failed named CI check on the pull
  request's head. Review raises that check only where the head is the tip or an ancestor of it. A later passing run
  that covers the head closes it. Each one is a Critical finding in its fix list. A fix cycle closes a finding that names
  failed test files with a file run of each, and a finding that names none with one full run at the cycle's tip.
- **A base merge.** `/superdev:implement` brings your base branch into the scope branch before its first
  slice and runs no suite: ship's full-suite evidence covers that merge.
- **Ship.** `/superdev:ship` takes the full-suite evidence for the head it merges. Where
  `docs/agents/verification.md` lists named CI checks in its `## CI` section, every named check must read green
  on that exact commit, and ship runs nothing locally. Otherwise ship reuses the green record the handoff or an earlier
  run wrote where the record or a carry covers the head, and runs the full command on that head where none does. A red
  result merges nothing unless you accept it (**A suite result you decide to accept**). Where the full run failed in
  exactly one test file, superdev first files a triage record quoting the failure and reruns that file alone, once. A
  clean pass counts the head as green.

A slice that meets a failing test it did not cause names it and fixes nothing. The review's fix loop repairs
it. A merge or pull you make yourself, outside a superdev run, runs no test command.

### One run at a time

Several superdev sessions, and the parallel implementers inside one run, can test one repository on one machine at
the same moment. Their combined load slows every run and fails some falsely, and two runs can clash on a fixed port or
one local database. So each repository has a pool of **test slots**, one by default, shared by its main checkout and
every worktree superdev creates. Each `scope.js test` and `scope.js prepare` call holds a slot while its command
runs, and a call that finds none free waits.

- **Where you meet it.** A waiting call prints one line on stderr, such as `test: waiting for a test slot; held by
  test in <tree> (pid <pid>), record <path>`, naming the run it waits on and the file that records it.
- **What the wait changes.** Nothing a run records: its duration, tree state, and outcome read as they
  would with no wait.
- **A run that died.** Its slot frees on its own: a record whose process is gone, one whose process id now belongs
  to a different process, or one from before a reboot, is taken over by the next waiter. On macOS and Linux, a test command that outlives its superdev process keeps the slot until
  it ends.
- **The test audit's timing run.** `/superdev:review-tests` runs the repository's timing command through
  `scope.js test timing`, so it holds a slot too, and the run time it reports leaves out the wait. A run of that
  kind records a `timing` run line, which no suite record, carry, or red-evidence check counts as a run of the full
  suite.
- **Calls that wait for nothing.** A refused call, a run reused from an earlier pass, and a preparation whose earlier
  result still holds or that has no command run no command and take no slot.
- **The background wait.** Because a run may wait for a slot first, every test run and preparation runs in the
  background with its exit status written to its output file, and the session checks for that line at most every
  170 seconds. Bash's 600000 ms ceiling never ends a run that waits or runs long.

### A pass at an unchanged tree runs once

Every `scope.js test` run line records a hash of the working tree: tracked, untracked, and Markdown files count,
ignored files do not. When the latest run of the same command over the same test files at the same tree hash passed,
`scope.js test` runs nothing. It prints the run it matched, writes an ordinary pass line with a duration of 0, and exits
0, so every reader of the run trace reads the reuse as the pass it is.

- **A rerun after a red result still runs.** A later failing run of those files, or a later failing full run, lets the
  run go ahead.
- **What stays outside the key.** Ignored files such as `node_modules` and `.env`, and the environment, are no part of
  it. A dependency reinstall or an environment change with no tracked change reuses an earlier pass.
- **A timing run never reuses.** Its caller reads the command's own output and duration.

### A failing run's output tail

`scope.js test` passes the command's output through to you live and keeps the last 200 lines (at most 64 KiB) of a
failing run's combined output in the run root's `tails/` directory. The run's trace line points at that file, and the
newest 20 tails stay. A passing run, a reused pass, and a run outside a scope's checkouts keep none. The tail is the
record of why a run failed: superdev reads no runner's output format. Because the output passes through a watcher, a
test command that checks for a terminal finds none and prints no color and no live progress. After a failing run, an implementer building a slice appends one line to its progress log saying what failed and
what it tries next, and [`scope.js conduct status`](https://github.com/Bomret/superdev/wiki/The-command-chain) shows the log's last line.

### CI as the full suite

Many repositories already run the whole suite in CI on every pull request. A local run then repeats that work,
blocks the session, and cannot reach services, secrets, or platforms the machine lacks. Record the checks that
together run the whole suite in a `## CI` section of `docs/agents/verification.md`, one name per list item in a
backtick span, or `none`. `/superdev:setup` proposes the names the code host reports. A check you do not list
counts for nothing, so a CI that runs only part of the suite records `none`. With named checks, neither the run
handoff nor ship runs the full command locally. A review fix cycle still makes one full run when it closes a failed
named check.

With named checks, ship reads the check status for the head it merges, through the code-host document's
`## Check status` read script, and `scope.js ci` judges it. Every named check green merges. While a check is
pending, ship waits in the background through `scope.js ci --wait`, which reads the check status again every 30
seconds for up to 60 minutes and ends at the first green, failed, or unjudgeable verdict. A check still pending at
the deadline refuses, naming the commit, and you run ship again to wait again. A code-host document without the
read script gets one read, and a pending check refuses at once. superdev never starts, re-runs, or cancels a CI
run. A failed check refuses and points you to `/superdev:review <scope>`, which
starts its fix loop from that failure.

### After the review

`/superdev:ship` merges only a head whose full-suite evidence it read. On the local path that is a green suite
record, or your waiver for that commit (**A suite result you decide to accept**). The documentation step commits after the review, so the tip moves past the
recorded commit. Documentation is not part of what your project ships, so superdev runs no test after the
review to cover those commits: `/superdev:document` runs no test command.

A green result recorded on an earlier commit also covers the current tip. The earlier commit must be an ancestor of
the tip, the run trace must back it, and `docs/agents/verification.md` must keep its run configuration: the full
command, the selector's command and listed files, the prepare command, and the test paths. An edit to its prose or
its timing command keeps the carry. The changes since take the first rung that fits:

1. **Markdown only.** Every changed file ends in `.md`, counting deleted files and both names of a renamed one, and
   none is a test path (`.MD`, `.mdx`, and `.markdown` do not qualify). The carry needs no run.
2. **Markdown and test files a file run already named.** Every other changed file is a test-path file that exists at
   the tip and that an earlier file run named itself. A `--listed` run names no file, so a helper it listed never
   qualifies. The carry needs a passing file run of the changed test files at
   the tip, on a clean tree.
3. **Any other change.** The carry needs your repository's `## Complete selector`, a command with `{paths}`, and a
   passing run of it over the changed paths at the tip, each path named itself. A repository with no declaration, a
   changed selector file, or a changed run configuration runs the full command instead.

No test run recorded at the tip may have failed, and the latest one, if any, does not read `unknown`. A doc pass
that touches anything else, such as a code comment, takes a rung of its own. Where no rung covers the tip, ship runs
the full command on it before it merges. `/superdev:submit-pr` runs no test.

### A suite result you decide to accept

A local run can end without a green result for a reason outside your change, such as a package feed that limits
requests, a missing `docker`, or a suite your machine cannot finish. superdev then asks you, and a **suite waiver** is
your yes. It exists for repositories that name no CI check. A named check takes no waiver.

- **At ship.** Ship asks after its run ended red, denied, or unfinished, never before a run. The question names the
  commit, how the run ended, and the failed test files where they are known. A yes merges exactly that commit, with no
  further suite run. A new commit, a documentation-only one included, needs its own evidence.
- **At the scope review.** The review asks before its first reviewer starts, when the recorded local result is red. A
  yes sets that result aside: it raises no finding and uses no fix cycle. It approves no merge, and ship still takes its
  own evidence.

A no, or an answer that is not clearly a yes, leaves everything as it is without a waiver. A waiver answer neither gives nor
withdraws your approval to merge. An unattended run asks nothing. It accepts a waiver you gave earlier for the same commit.
A conducted run relays the question to you.

The anchor's run state shows each waiver with the commit, the failed files, and any words you add to your answer. The
pull request's text shows them too for a waiver you give before the pull request opens. The
suite result itself keeps its red or denied reading. A run you pick up on another machine from its issue takes no waiver over.

## Whether a test can fail

A passing test proves little when the test could not have failed. A test-first slice shows a failing run of each
new test before the implementation that makes it pass, and the run trace records that order. Whether a test would
detect its own change is a reviewer's judgment: the review checklist's **Tautological test** entry names a test that
asserts nothing the code could get wrong, and the reviewer reads the assertions for it. superdev reruns no test
against the pre-change code.

## A flaky test

A test is flaky when it both passes and fails at one commit with nothing changed. The builder notices it within
the runs it already makes, and makes no extra run to hunt it.

- **A flaky test the builder's own range adds or modifies** is never skipped, slept around, or retried until
  green. The builder finds its root cause. With none found, it deletes a test it added, or puts back a test it
  modified as it stood at the slice's base, and reports why as a concern. An acceptance item left without a test
  then reads uncovered, until a stable test replaces it.
- **A flaky test the range did not touch** is an inherited failure. The builder names it and records it as an
  observation for triage, and the slice goes on.

## What keeps the suite cheap

Each slice is judged on its own, so nothing in the loop asks what the suite costs as a whole. In a repository
where superdev has built many features, that shows as a slow suite: tests that re-prove a case an earlier
slice covered, and tests that start a containerized database to check what an in-memory fake would check as
well.

**The implementer looks first.** Before its first failing test for a slice, the implementer looks at the tests
that already exercise the interface, and reports what it found: you cannot replace a test you never looked
for. It takes the cheapest fixture that proves the behavior. A heavy fixture, such as a container, a real
database, or a live network, is for the case where that integration *is* the behavior under test. Both rules
hold on either tier.

**Review looks for two smells.** The review checklist carries **Redundant test coverage**, a new test
re-proving a case an existing test covers, with the covering test named, and **Overweight fixture**, a test
standing up a heavier fixture than its behavior needs, with the lighter form named. A plan of more than three
`behavior` slices applies the lens per slice and again at the scope review. A plan of three or fewer applies it once, at
the scope review.

**The test audit covers the suite you already have.** The two smells stop new bloat. For a suite that is
already slow or thin, run the test audit:

```
/superdev:review-tests
```

It sweeps the whole test tree for tests that cost more than they prove, measured through the repository's
optional timing command, and reads the source for untested symbols and missing cases. It is read-only: it
ranks the findings, and hands the ones you keep to `/superdev:plan` as an intent record. **Guide: Audit tests**
walks through a run. superdev enforces no runtime budget and deletes no test itself.

## How to configure it

Everything a run's tests read comes from `docs/agents/verification.md` and the operator file
`.superdev/info.json`.

- **Prepare command.** Before its first test run, every worktree a run creates or reuses runs the
  repository's **prepare command**, when `docs/agents/verification.md` names one, such as a dependency
  install.
- **Lock files.** A dependency lock file (`package-lock.json`, `bun.lock`, `yarn.lock`, `Cargo.lock`,
  `go.sum`, `packages.lock.json`, and the other common ones) is never a test path, wherever it sits and
  whatever `## Test paths` says.
- **Test paths.** The `## Test paths` list classifies a file as a test, which decides the carry rungs above.
- **Test slots.** `verification.testSlots` of `.superdev/info.json` sets how many runs of the repository may
  run at once on this machine, a whole number from 1 to 64, 1 when unset. `/superdev:setup` asks for it. More than
  one slot lets runs clash on fixed ports, databases, or containers they share again.
- **Markdown your suite reads.** List a Markdown file your suite reads or executes, such as a README run as a
  doctest, under `## Test paths`. A change to an unlisted one after the review carries with no run, so no test sees
  it.
