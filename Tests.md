superdev writes tests on your behalf, one slice at a time, and runs your suite at fixed points of a scope run.
This page covers when a run runs your tests, how superdev checks that a new test could fail, what keeps the
suite cheap, and how to configure all of it. **Guide: Scope the test runs** covers configuring the full and
focused commands step by step.

## When a run runs your tests

A run tests each slice where the slice is built and reviewed, and takes the full-suite evidence for the
integrated scope once, at ship, on the exact head it merges.

- **Each slice.** The implementer runs each increment's one test file once, through `test path <file> -- <command>`.
  After the last commit, the focused command runs once over the slice's changed files, as the final GREEN and final check.
  The loop names the slice base as a ref, `scope.js test focused --since <ref>`, and the verb takes the paths from git:
  committed and uncommitted changes plus untracked files git does not ignore. It runs before the fail-to-pass run. On a plan of more than three slices, the slice reviewer runs them again on
  its own. On a plan of three slices or fewer, the run builds each slice inline and runs its tests before it
  commits the slice. No slice runs the full suite. Every test run, in the main session and in a subagent, runs in the background,
  and the run waits it out (**One run at a time**, below).
- **The scope review.** `/superdev:review` starts no full-suite run. At entry it reads two kinds of red
  evidence: a red suite record at the tip or an ancestor of it, and a failed named CI check on the pull
  request's head. Review raises that check only where the head is the tip or an ancestor of it. A later passing run
  that covers the head closes it. Each one is a Critical finding in its fix list, and its fix cycles prove the repair with the
  failed test files and the focused command.
- **A base merge.** `/superdev:implement` brings your base branch into the scope branch before its first
  slice and runs no suite: ship's full-suite evidence covers that merge.
- **Ship.** `/superdev:ship` takes the full-suite evidence for the head it merges. Where
  `docs/agents/verification.md` lists named CI checks in its `## CI` section, every named check must read green
  on that exact commit, and ship runs nothing locally. Otherwise ship runs the full command, or a configured
  whole-repo command in its place, on that head, unless a recorded green result or the carry already covers it,
  and a red result merges nothing.

A slice that meets a failing test it did not cause names it and fixes nothing. The review's fix loop repairs
it. A merge or pull you make yourself, outside a superdev run, runs no test command.

### One run at a time

Several superdev sessions, and the parallel implementers inside one run, can test one repository on one machine at
the same moment. Their combined load slows every run and fails some falsely, and two runs can clash on a fixed port or
one local database. So each repository has a pool of **test slots**, one by default, shared by its main checkout and
every worktree superdev creates. Each `scope.js test`, `scope.js fail-to-pass`, and `scope.js prepare` call holds a
slot while its command runs, and a call that finds none free waits.

- **Where you meet it.** A waiting call prints one line on stderr, such as `test: waiting for a test slot; held by
  test in <tree> (pid <pid>), record <path>`, naming the run it waits on and the file that records it.
- **What the wait changes.** Nothing a run records: its duration, tree state, outcome, and exit status read as they
  would with no wait. A fail-to-pass check takes its slot before any of its bounds starts.
- **A run that died.** Its slot frees on its own: a record whose process is gone, or one from before a reboot, is taken
  over by the next waiter. On macOS and Linux, a test command that outlives its superdev process keeps the slot until
  it ends.
- **The test audit's timing run.** `/superdev:review-tests` runs the repository's timing command through
  `scope.js test timing`, so it holds a slot too, and the run time it reports leaves out the wait. A run of that
  kind records a `timing` run line, which no suite record, carry, or red-evidence check counts as a run of the full
  suite.
- **Calls that wait for nothing.** A refused call, a preparation whose earlier result still holds or that has no
  command, and a fail-to-pass check settled from earlier runs run no command and take no slot.
- **The background wait.** Because a run may wait for a slot first, every test run, fail-to-pass check, and
  preparation runs in the background with its exit status written to its output file, and the session checks for that
  line at most every 170 seconds. Bash's 600000 ms ceiling never ends a run that waits or runs long.

### CI as the full suite

Many repositories already run the whole suite in CI on every pull request. A local run then repeats that work,
blocks the session, and cannot reach services, secrets, or platforms the machine lacks. Record the checks that
together run the whole suite in a `## CI` section of `docs/agents/verification.md`, one name per list item in a
backtick span, or `none`. `/superdev:setup` proposes the names the code host reports. A check you do not list
counts for nothing, so a CI that runs only part of the suite records `none`.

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
record. The documentation step commits after the review, so the tip moves past the
recorded commit. Documentation is not part of what your project ships, so superdev runs no test after the
review to cover those commits: `/superdev:document` runs no test command.

A green result recorded on an earlier commit also covers the current tip when all of these hold:

- The earlier commit is an ancestor of the tip.
- Every file changed since ends in `.md`, counting deleted files and both names of a renamed one. `.MD`,
  `.mdx`, and `.markdown` do not qualify.
- No changed file is a test path, per `## Test paths` in `docs/agents/verification.md` at the tip.
- `docs/agents/verification.md` kept its run configuration: the full and focused commands as written, the
  whole-repo command, the prepare command, the test paths, and the complete-selector declaration. An edit to its
  prose, its timing command, or a fence's language tag keeps the carry. A refusal names the part that changed.
- No test run recorded at the tip failed, and the latest one, if any, does not read `unknown`.

On the local path, `/superdev:ship` asks `scope.js suite reusable` whether the tip carries a green result. A doc
pass that touches anything else, such as a code comment or a test fixture, gets no carry. In a repository that
declares a complete selector, ship then runs the focused command over every path changed since the green
record. Where no record or carry covers the tip, ship runs the full suite on it before it merges.
`/superdev:submit-pr` runs no test.

## Whether a new test can fail

A passing test proves little when the test could not have failed. A test-first slice shows a failing run
before the implementation that makes it pass, and the run trace records that order, but the trace accepts a
failing run for any reason. It never runs the new tests against the code as it stood before the change. The
**fail-to-pass run** closes that gap with a measurement.

### The run and its outcomes

`scope.js fail-to-pass <base>..<tip>` runs the tests the change's paths select twice, in a throwaway
worktree detached at `<tip>`:

1. The first run uses the changed code. The tests must pass.
2. The verb clears everything the first run left, and puts every changed file outside the test files back as
   it stood at `<base>`.
3. The second run uses the same command. The tests must fail.

The outcome comes from both runs:

- **`fail-to-pass`.** The tests passed with the change and failed without it. They discriminate.
- **`pass-to-pass`.** The tests passed both times. They do not exercise what the change did.
- **`unknown`.** The run could not judge: the tests did not pass against the changed code, a run outlasted
  its bound or ended by a signal, a test command could not start (`start-failed:<code>` in the reason), or
  the prepare command failed (`prepare=` in the reason), or an overlay run could not combine the fix's test changes with the range's tip (`overlay=conflict`). The second run's bound is ten times the first run's
  duration or 10 seconds, whichever is larger, because code that lacks the feature can hang.

The verb reads exit statuses only, removes its worktree when it ends, and never touches your working tree.
Inside a run it appends one `fail-to-pass` line to the run trace. That line counts as no test run.

**Settled from the trace.** Inside a run, the verb first reads the run trace. A test-first step already records a
failing run of each test file before the change and a passing run after it, and that is the evidence the two
runs would produce. The verb settles with no run, no worktree, and no prepare command when, for every test
file the range changes, the range's slice shows this sequence after that file's last edit: a failing run that
names the file alone, then an edit outside the test paths, then a passing run that names the file, made after
the last such edit at the range's tip on a clean tree. Only runs made at the tree root count. The outcome line
then reads `fail-to-pass` with the reason `settled-from-trace`. A trace that holds no such sequence, and any
run outside a run root, takes the two runs above.

### The findings it raises

The controller runs the verb wherever a change that touches both a test file and another file is complete:
on the full tier before `slice-reviewer` reads a `behavior` slice and after each of its fix cycles, on the
lite tier before a `behavior` slice is recorded as merged, and after each fix cycle in `/superdev:review`. A
change that touches only test files, or whose test-file changes are all deletions, has nothing to judge: the
verb refuses the range, and no finding follows.

The reviewer gets each range's mechanical verdict from one read-only call, `scope.js fail-to-pass-check`. It reads the
run trace and the range's commits and prints one of `fail-to-pass`, `pass-to-pass`, `closed`, `unknown`, `missing`,
`test-only`, `no-test-change`, or a `behind` verdict (below). The reviewer keeps the judgments no verb can make: whether the recorded command runs
every test file the change adds or modifies, and whether a change read as `test-only` or `no-test-change` adds
behavior. It applies two Important findings:

- **Pass-to-pass.** The latest outcome reads `pass-to-pass`. Strengthening the test closes it, and only an
  overlay run records the closure: the fix's implementer runs `scope.js fail-to-pass <base>..<tip> --tests-from
  <fix-base>..<fix-tip> -- <command>` over the finding's own range, with the fix's range as `--tests-from`. The
  verb takes the fix's test changes onto that range's tip, and a `fail-to-pass` outcome makes the verdict read
  `closed`. A run from the same base to a later tip closes nothing. An overlay run that cannot combine the fix's
  test changes with the tip records `unknown` (`overlay=conflict`), and the finding stays open.
- **Missing fail-to-pass run.** The change touches a test file and another file, and the trace holds no
  outcome over its range, or a change outside the test files adds behavior that no outcome covers. The controller answers it by running the verb itself.

A later commit that changes no test file leaves an earlier outcome standing. Where no outcome line sits at the
range's tip, the latest outcome line at an earlier commit of the range counts when only commits that change no test
file follow it (a rename out of the test paths is a change). The verdict then reads `behind <outcome>`, or `behind
closed` where an overlay run closed it, and names the files those commits change. The reviewer reads them: a
comment-only or documentation-only change adds no behavior and the outcome counts, and a change that adds behavior
draws **Missing fail-to-pass run**.

Both take the 3-cycle fix cap. At the cap, a remainder of only these findings proceeds, and the final report
names each one. Beside a Critical or Important finding of another kind, they block.

**Unclosable findings.** Some Pass-to-pass findings no fix can close, and the reviewer marks them
unclosable, with the case and its reason, in exactly four cases: (a) the change's behavior lies wholly in
test files; (b) a test pins existing behavior on purpose; (c) the change's edits outside the test files only
restructure or remove code, as a refactor does; (d) the behavior lies where the repository's test runner cannot exercise it, and the reason names the verification made instead. An unclosable finding stays Important but enters no fix list,
and the slice or scope proceeds with it at once. The reviewer judges the mark again at every review, and an
implementer's claim of a case is input the reviewer checks, never a verdict it adopts.

An `unknown` outcome draws no finding and starts no fix cycle. The first `unknown` of a scope run that the
scope itself did not cause becomes an observation: a triage record naming the gap.

### What it cannot see

- A test of a symbol the change introduces fails before the change in every language, so it reads
  `fail-to-pass` whether or not its assertions discriminate. The review checklist's **Tautological test**
  entry covers that case by reading.
- The grain is the whole change. A weak test beside a discriminating one reads `fail-to-pass`.
- A test inside a production file is no test-path file, so the run never sees it.
- With no test command configured, the verb runs nothing.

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
slices applies the lens per slice and again at the scope review. A plan of three or fewer applies it once, at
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
  whatever `## Test paths` says. The put-back returns it to the base with the manifest it derives from, so a
  locked restore in the prepare command still matches. A manifest under a test path stays a test file.
- **Test command and test paths.** The fail-to-pass verb reads `docs/agents/verification.md` at `<tip>`: the
  test command, the `## Test paths` list that classifies a file as a test, and the prepare command. It runs
  the focused command over the changed paths where that command carries `{paths}`, and the full command
  otherwise.
- **Fail-to-pass bounds.** Two keys of `.superdev/info.json` change the verb's bounds:
  `verification.failToPassFloorMs` (the 10-second floor) and `verification.failToPassControlMs` (the first
  run's bound, 300000 ms by default).
- **Test slots.** `verification.testSlots` of `.superdev/info.json` sets how many runs of the repository may
  run at once on this machine, a whole number from 1 to 64, 1 when unset. `/superdev:setup` asks for it. More than
  one slot lets runs clash on fixed ports, databases, or containers they share again.
- **Markdown your suite reads.** A Markdown file your suite reads or executes, such as a README run as a
  doctest, is covered only when it matches `## Test paths`. A change to one after the review carries with no
  run.



