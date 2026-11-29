superdev runs your test suite many times during a scope. The implementer's test-driven loop runs it after every increment, and the slice reviewer runs it again. `/superdev:ship` takes the full-suite evidence once, on the head it merges: from the named CI checks, or from a local run where `docs/agents/verification.md` names none. The scope review runs no full suite. The documentation step runs no test. On a suite that finishes in seconds this is free. On a ten-minute suite it costs hours per scope.

This page covers the two commands `docs/agents/verification.md` records, which step runs which, the affected form for a monorepo, and when the full command runs anyway. `plugin/references/test-selection.md` owns the rule, and every caller reads it at run time.

## Configure the commands

`docs/agents/verification.md` carries two fenced code blocks in every repository with a suite. Both are taken by position:

- **The full command** is the first fenced block. It runs verbatim.
- **The focused command** is the second fenced block. What defines it is that it costs less than the full suite.

`/superdev:setup` detects the full command from the manifests and derives the focused one from the runner it found. It writes both on your confirmation. The derivation takes one of two branches:

- A runner that maps source files to the tests covering them gets a `{paths}` form carrying that runner's pass-with-no-tests flag: `npx vitest related --passWithNoTests {paths}` or `npx jest --passWithNoTests --findRelatedTests {paths}`. superdev substitutes the shell-quoted changed paths for the token. The flag keeps a change set holding no tests green, which a change of only prose or only source files reaches.
- A runner that maps nothing gets a form without the token. It is either a fixed fast subset (`pytest tests/unit`, `go test ./internal/...`, `cargo test --lib`), which always collects tests, or a self-detecting flag (`npx vitest --changed --passWithNoTests`, `npx jest -o --passWithNoTests`), which computes the change set itself.

A repository with a suite never records `none` as the focused command. Where the full suite is already cheap, or no cheaper subset exists, the second block repeats the full command, and the reason stands beside it as prose. This repository's own `verification.md` has two different blocks. The full run takes about 90 seconds, and the focused form runs the always-on checks plus only the suites the changed paths reach:

````markdown
```sh
node scripts/run-tests.js
```

```sh
node scripts/run-tests.js --related {paths}
```
````

Keep everything else unfenced. A watch command, a coverage command, sample output, or the reason for a repeated command stays as prose or in a backtick span. A fenced one lands in the focused slot, and every step then runs it as the focused command. A third fence is read as nothing.

`/superdev:setup` also checks that the full command reaches every test framework the repository holds. It finds
each framework in the tracked files, outside vendored, dependency, and fixture trees, by a runner's config file, a
test-file spelling such as `*.bats` or `*_test.go`, or a runner among a manifest's dependencies. It then follows
the full command, or the whole-repo command where one is configured, through the scripts it resolves to, and runs
nothing. A framework the command does not reach is named with its evidence, and setup proposes a command that
reaches all of them. To leave a framework out on purpose, keep an unfenced line beside the first fence:

````markdown
Excludes: bats — the shell tests run only in the release workflow
````

`/superdev:setup check` reports an unreached framework as drift unless such a line names it. Where setup cannot
follow a command to the end, it says so and reports no gap. Its test-paths proposal also covers the test-file
pattern of every framework it found, and an answer of "No suite" beside framework evidence is checked once.

Two optional sections follow the same rule, each holding one command in a backtick span. `## Timing command` is read only by a test audit (**Guide: Audit tests**). `## Whole-repo command` is described below.

## What runs where

Every step inside the loop runs the focused command, except a test-first step's own test-file run. Each caller builds its own changed-path set:

- The implementer's test-driven loop, and the lite tier's inline loop: a failing-test or passing-test step runs the test files that hold the tests it works on directly, through `scope.js test path <file>... -- <command>`. The focused command runs once, over the slice base against the working tree, after the commit and before the fail-to-pass run, as `scope.js test focused --since <slice base>`. The verb takes the changed paths from git, so the loop builds no path list in the shell, and it refuses an empty set instead of running the full command. Where the focused fence repeats the full fence, `scope.js test path --since <ref> -- <command>` runs the changed test files that still exist. A step that works on no test file runs over that whole set too, and a focused command with no `{paths}` runs unchanged. A step therefore pays only for the suites it works on.
- The slice reviewer's independent re-run: the slice branch against the scope branch, on a re-review too.
- The documentation step: none. It runs no test command, also where it rewrites comments in code files. `/superdev:ship` takes the full-suite evidence on the head it merges (**Tests**).
- A fix loop cycle: the commits that cycle's implementer landed, named by the cycle's base as `--since <cycle-base>`.
- A fail-to-pass run: every path the change touched, in both of its runs. It uses the focused command where
  that command carries `{paths}`, and the full command otherwise. It is no suite run and records no suite
  result (**Tests**).

The full command runs where the finished branch is judged:

- `/superdev:ship` runs it on its local path, on the head it merges, when no `## CI` section names checks. It reuses a green suite record the head still earns, on the same commit or across Markdown-only commits since, and runs the full command otherwise. Its result is the suite record. With named CI checks, ship runs nothing locally and reads their status instead (**Tests**).
- A base merge into the scope branch in `/superdev:ship` is covered the same way. `/superdev:implement` merges the base into the scope branch without running a suite (**Scope runs**).
- `/superdev:review` runs no full suite. Its fix loop runs the failed test files and the focused command inside each cycle, and a red suite record or a failed named check opens a fix cycle.

A slice merge runs no suite, on either tier. A break between two slices that each pass alone surfaces in ship's full-suite evidence, and the review's fix loop repairs it.

## Affected suites in a monorepo

In a monorepo the full command may take an affected form. It runs the projects a change reaches, plus every project that depends on them, as the repository's dependency-graph tool computes it: `nx affected -t test --base=main`, `turbo run test --affected`, `pnpm --filter "...[main]" test`, or `dotnet-affected`. Selection by path prefix does not qualify. A change to a shared library reaches every project depending on it, and a prefix match over changed paths cannot see that dependency. The form exits green when a change reaches no project, such as a docs-only change.

`/superdev:setup` proposes this form when it finds such a tool, verifies the tool's affected syntax against its official docs, and probes the form in a throwaway worktree before writing it. The form has to pass on the base tip, select a project after a probe commit to a leaf project, and execute at least one test on that commit. A form that fails any probe is not written, and setup names the reason. A tool that is not installed is named with its install command. Plain Bun, npm, or yarn workspaces with no such tool have no affected mode and keep the whole-suite command.

A repository with an affected form also records a `## Whole-repo command` section, one command in a backtick span that runs every project's suite:

```markdown
## Whole-repo command

`nx run-many --target=test --all`
```

`/superdev:ship` runs it on its local path in place of the full command, and merges only a tip it passed on. An absent section leaves the full command as the whole suite, and every caller unaffected.

## When the full command runs anyway

Two states send a caller to the full command:

- **The changed-path set is empty and the focused command consumes `{paths}`.** A substitution over no paths would report green having tested nothing. A fixed fast subset or a self-detecting flag carries no token and runs unchanged.
- **`verification.md` carries one fenced block.** This records a repository whose focused command was never configured. A prose caller stops, runs no command, and names `/superdev:setup`. `/superdev:plan` and `/superdev:implement` invoke setup on this state before they continue.

A `verification.md` with zero fenced blocks, or no file at all, runs no suite.

## Let a focused run stand in for a full run

On its local path, a scope runs the full suite at ship: on the head it merges, and again after a base merge. A full run can take minutes, so superdev reuses a green result where the code a run exercises has not changed. This guide shows how to let it reuse more.

### Why declare a complete selector

By default a green suite record carries across a range only when every changed path is Markdown and a passing test run at the tip backs it. Any other change forces a new full run, even when a focused run over the changed paths already covered it. If your focused command selects every test a changed path can affect, you can say so, and superdev then trusts a passing focused run.

### Declare it

Add a `## Complete selector` section to `docs/agents/verification.md`. List the files that implement test selection, one per list item, each in backticks:

```markdown
## Complete selector

The focused command selects every test a changed path can affect.

- `scripts/run-tests.js` — the selector
```

`/superdev:setup` asks for this declaration when your focused command carries `{paths}`, and writes the section on your yes. Declare it only when the claim is true: a wrong declaration lets a regression through a gate.

### What changes once declared

- **The carry.** A green suite record carries across a range of non-Markdown changes when a passing focused run on a clean tree at the tip named every changed path itself. A changed selector file, or a changed `verification.md`, always forces a full run, and so does any failed full run at the tip. A directory named in the focused run covers no file under it.
- **Ship covers a late change.** When commits land after the green record, such as a doc pass that changes more than Markdown, `/superdev:ship` runs the focused command over every path changed since that record before it runs the full suite. A pass merges with no full run and no second review. A fail records the suite red and points you to `/superdev:review <scope>`. The same run covers the tip after a base merge and before the push, and it needs a green record at an earlier commit than the tip.
- **The recorded rerun.** When one full run fails on a single test file, the controller can record a rerun with `scope.js suite rerun <test-file> <triage-ref>`. The controller first files a triage record, an issue in the slice store that quotes the failure and gives the rerun its cited reason. The failed record then passes the gate once that file alone passes on a clean tree, and a focused run covering the whole range passes too. Only one full run at the tip may have failed, and a tip takes one rerun. The gate needs the base branch to judge the range.
- **The control run's run line.** The fail-to-pass check runs the range's tests twice. Its first run, the control run, writes a `run` line to the run trace, like any observed test run, so the carry can count it as the focused run. Every `run` line ends with the directory the command ran in, relative to the tree root. The check reuses a control only from a `path` run made at the root, so a run from a subdirectory never stands in for it.

### Where to look next

The contract of each verb is in `scripts/AGENTS.md` of the repository, and the decisions behind the complete selector, the recorded rerun, and the control run are the architecture decision records numbered 0172, 0175, and 0194 in the [`docs/adr/` folder](https://github.com/Bomret/superdev/tree/main/docs/adr).

## What this does not do

superdev performs no test-impact analysis of its own. It hands your runner the changed paths, and your runner decides which tests those reach. A runner that cannot narrow gets a fixed subset or the full command repeated.

Quoting a changed path keeps the shell from splitting it. It does not keep the runner from reading a path shaped like `--config.js` as an option. Neither `vitest related` nor `jest --findRelatedTests` documents a `--` separator for its own argument parsing.

