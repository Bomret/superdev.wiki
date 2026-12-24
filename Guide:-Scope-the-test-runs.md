superdev runs your test suite at a few fixed points of a scope. The implementer's test-driven loop runs the test files it works on after every increment, and one file run over the changed test files closes each slice. When the last slice has landed, `/superdev:implement` makes one full run where your repository names no CI check. `/superdev:ship` takes the full-suite evidence once, on the head it merges: from the named CI checks, from the green record the run already holds, or from a local run. The scope review runs no full suite, and the documentation step runs no test. On a suite that finishes in seconds this is free. On a ten-minute suite the number of full runs decides the cost per scope.

This page covers the full command `docs/agents/verification.md` records, which step runs what, the affected form for a monorepo, and how to let a selector stand in for a full run. `plugin/references/test-selection.md` owns the rule, and every caller reads it at run time.

## Configure the commands

`docs/agents/verification.md` carries one command that runs as a test command: the **full command**, the first fenced block outside the `## Prepare command`, `## CI`, `## Complete selector`, and `## Test runners` sections. It runs verbatim and holds no `{paths}` token. A second fence elsewhere runs nowhere, and a `{paths}` token in the first fence is reported by `/superdev:setup check`.

`/superdev:setup` detects the full command from the manifests and writes it on your confirmation. This repository's own `verification.md` records:

````markdown
```sh
node scripts/run-tests.js
```
````

Keep everything else unfenced. A watch command, a coverage command, or sample output stays as prose or in a backtick span.

`/superdev:setup` also checks that the full command reaches every test framework the repository holds. It finds
each framework in the tracked files, outside vendored, dependency, and fixture trees, by a runner's config file, a
test-file spelling such as `*.bats` or `*_test.go`, or a runner among a manifest's dependencies. It then follows
the full command through the scripts it resolves to, and runs
nothing. A framework the command does not reach is named with its evidence, and setup proposes a command that
reaches all of them. To leave a framework out on purpose, keep an unfenced line beside the first fence:

````markdown
Excludes: bats — the shell tests run only in the release workflow
````

`/superdev:setup check` reports an unreached framework as drift unless such a line names it. Where setup cannot
follow a command to the end, it says so and reports no gap. Its test-paths proposal also covers the test-file
pattern of every framework it found, and an answer of "No suite" beside framework evidence is checked once.

Three optional sections follow, each holding one command or list. `## Timing command` is read only by a test audit (**Guide: Audit tests**). `## Test runners` lists the runner texts your tests run under, one backtick span per list item (`node --test`, `pytest`, `go test`). `/superdev:setup` pre-fills it from your commands, and the test guard reads it (**Tests**). `## Complete selector` is described below.

## What runs where

Every step inside the loops makes a file run, `scope.js test path <file>... -- <command>`, which runs the named test files and nothing wider. Each caller builds its own set:

- The implementer's test-driven loop, and the lite tier's inline loop: a failing-test step runs the test file it works on. One final run, `scope.js test path --since <slice base> -- <command>`, follows the last commit and runs the test files the slice changed. The verb takes the changed paths from git, so the loop builds no path list in the shell. A slice that changes no test file makes no final run.
- A fix loop cycle: the test files its finding names, or the files the cycle's commits changed, as `--since <cycle-base>`. A finding that names no failed test file closes with one full run at the cycle's tip.
- The documentation step: none. It runs no test command, also where it rewrites comments in code files.

The full command runs where the integrated branch is judged:

- **The run handoff.** After the last slice, where no `## CI` section names a check, `/superdev:implement` runs the full command once and records the result. A red result blocks nothing there: the scope review reads it as red evidence, and its fix loop closes it unless you set it aside when the review asks (**Tests**).
- **`/superdev:ship`** reuses a green record the head still earns, on the same commit or across later commits the carry covers, and runs the full command otherwise. With named CI checks, ship runs nothing locally and reads their status instead (**Tests**).
- `/superdev:review` runs no full suite on its own. A red suite record that you do not set aside, or a failed named check, opens a fix cycle.

A slice merge runs no suite, on either tier. A break between two slices that each pass alone surfaces in the handoff's full run or in ship's evidence, and the review's fix loop repairs it.

A test run at a tree it already passed runs nothing: `scope.js test` prints the earlier pass and exits 0 (**Tests**).

## Affected suites in a monorepo

In a monorepo the full command may take an affected form. It runs the projects a change reaches, plus every project that depends on them, as the repository's dependency-graph tool computes it: `nx affected -t test --base=main`, `turbo run test --affected`, `pnpm --filter "...[main]" test`, or `dotnet-affected`. Selection by path prefix does not qualify. A change to a shared library reaches every project depending on it, and a prefix match over changed paths cannot see that dependency. The form exits green when a change reaches no project, such as a docs-only change.

`/superdev:setup` proposes this form as the full command when it finds such a tool, verifies the tool's affected syntax against its official docs, and probes the form in a throwaway worktree before writing it. The form has to pass on the base tip, select a project after a probe commit to a leaf project, and execute at least one test on that commit. A form that fails any probe is not written, and setup names the reason. A tool that is not installed is named with its install command. Plain Bun, npm, or yarn workspaces with no such tool have no affected mode and keep the whole-suite command.

A named CI check may run the affected form too: list the check in `## CI` when it runs the repository's full command on every pull request.

## When no full command runs

A `verification.md` with no fenced block, or no file at all, runs no suite. A run given a ref whose range changed no test file runs nothing, and a loop never swaps in the full command.

## Let a selector stand in for a full run

On its local path, a scope runs the full suite at the run handoff, and ship runs it again where no record covers the head. A full run can take minutes, so superdev reuses a green result where the code a run exercises has not changed. This guide shows how to let it reuse more.

### Why declare a complete selector

By default a green suite record carries across a range of Markdown commits, and across a range of test files and Markdown where an earlier file run named each test file. Any other change forces a new full run. If a command of yours selects every test a changed path can affect, you can say so, and superdev then trusts a passing run of it over the changed paths.

### Declare it

Add a `## Complete selector` section to `docs/agents/verification.md`. It holds the selector's own command in its first fence, with the `{paths}` token where the changed paths go, and lists the files that implement test selection, one per list item, each in backticks:

````markdown
## Complete selector

The selector selects every test a changed path can affect.

```sh
node scripts/run-tests.js --related {paths}
```

- `scripts/run-tests.js` — the selector
````

`/superdev:setup` asks for this declaration where your runner maps source files to the tests covering them, derives the command in a `{paths}` form with the runner's pass-with-no-tests flag (`npx vitest related --passWithNoTests {paths}`, `npx jest --passWithNoTests --findRelatedTests {paths}`), and writes the section on your yes. A runner that maps nothing gets no question. Declare it only when the claim is true: a wrong declaration lets a regression through a gate.

### What changes once declared

- **The carry.** A green suite record carries across a range of other changes when `scope.js test selector --since <record commit>` passed on a clean tree at the tip and its recorded path set named every changed path itself. A directory covers no file under it. A changed selector file, or a changed run configuration in `verification.md`, always forces a full run, and so does any failed run at the tip.
- **Ship covers a late change.** When commits land after the green record, such as a doc pass that changes more than Markdown, `/superdev:ship` runs the selector over every path changed since that record before it runs the full suite. A pass merges with no full run and no second review. A fail records the suite red, and ship asks you whether to merge that commit anyway (**Tests**). A no merges nothing and points you to `/superdev:review <scope>`. Where the base branch has moved past the tip, ship does not ask at this point. It tests the merged tip, and asks only if that run does not end green either. The same run covers the tip after a base merge and before the push, and it needs a green record at an earlier commit than the tip.
- **The recorded rerun.** When one full run fails on a single test file, the controller can record a rerun with `scope.js suite rerun <test-file> <triage-ref>`. The controller first files a triage record, an issue in the slice store that quotes the failure and gives the rerun its cited reason. The failed record then passes the gate once that file alone passes on a clean tree at the tip. Only one full run at the tip may have failed, and a tip takes one rerun. The rerun needs no selector, and a doc pass's Markdown-only commits after it carry as they do after a green record.

### Where to look next

The contract of each verb is in `scripts/AGENTS.md` of the repository, and the decisions behind the two commands, the complete selector, the recorded rerun, and the reuse of a pass are the architecture decision records numbered 0172, 0175, 0313, and 0315 in the [`docs/adr/` folder](https://github.com/Bomret/superdev/tree/main/docs/adr).

## What this does not do

superdev performs no test-impact analysis of its own. It hands your selector the changed paths, and your runner decides which tests those reach.

Quoting a changed path keeps the shell from splitting it. It does not keep the runner from reading a path shaped like `--config.js` as an option. Neither `vitest related` nor `jest --findRelatedTests` documents a `--` separator for its own argument parsing.
