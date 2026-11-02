superdev runs your test suite many times during a scope. The implementer's test-driven loop runs it after every increment, and the slice reviewer runs it again. The scope review runs the full suite once, and a base merge in `/superdev:ship` runs it again. The documentation step runs no test. On a suite that finishes in seconds this is free. On a ten-minute suite it costs hours per scope.

This page covers the two commands `docs/agents/verification.md` records, which step runs which, the affected form for a monorepo, and when the full command runs anyway. `plugin/references/test-selection.md` owns the rule, and every caller reads it at run time.

## Configure the commands

`docs/agents/verification.md` carries two fenced code blocks in every repository with a suite. Both are taken by position:

- **The full command** is the first fenced block. It runs verbatim.
- **The focused command** is the second fenced block. What defines it is that it costs less than the full suite.

`/superdev:setup` detects the full command from the manifests and derives the focused one from the runner it found. It writes both on your confirmation. The derivation takes one of two branches:

- A runner that maps source files to the tests covering them gets a `{paths}` form carrying that runner's pass-with-no-tests flag: `npx vitest related --passWithNoTests {paths}` or `npx jest --passWithNoTests --findRelatedTests {paths}`. superdev substitutes the shell-quoted changed paths for the token. The flag keeps a change set holding no tests green, which a change of only prose or only source files reaches.
- A runner that maps nothing gets a form without the token. It is either a fixed fast subset (`pytest tests/unit`, `go test ./internal/...`, `cargo test --lib`), which always collects tests, or a self-detecting flag (`npx vitest --changed --passWithNoTests`, `npx jest -o --passWithNoTests`), which computes the change set itself.

A repository with a suite never records `none` as the focused command. Where the full suite is already cheap, or no cheaper subset exists, the second block repeats the full command. The reason stands beside it as prose. This repository's own `verification.md` has that shape:

````markdown
```sh
bun run test
```

```sh
bun run test
```

**No cheaper focused command, deliberately.** The suite is already cheap: it finishes in seconds, ...
````

Keep everything else unfenced. A watch command, a coverage command, sample output, or the reason for a repeated command stays as prose or in a backtick span. A fenced one lands in the focused slot, and every step then runs it as the focused command. A third fence is read as nothing.

Two optional sections follow the same rule, each holding one command in a backtick span. `## Timing command` is read only by a test audit (**Guide: Audit tests**). `## Whole-repo command` is described below.

## What runs where

Every step inside the loop runs the focused command. Each caller builds its own changed-path set:

- The implementer's test-driven loop, and the lite tier's inline loop: a failing-test or passing-test step runs over the test files that hold the tests it works on. The last run before the implementer reports, and before the lite tier commits a slice, runs over the slice base against the working tree. A step that works on no test file runs over that whole set too, and a focused command with no `{paths}` runs unchanged. A step therefore pays only for the suites it works on (ADR 0139).
- The slice reviewer's independent re-run: the slice branch against the scope branch, on a re-review too.
- The documentation step: none. It runs no test command. The suite record carries across Markdown-only doc commits, so `/superdev:ship` needs no second full run (**How it works: Suite reuse across doc commits**).
- A fix loop cycle: the commits that cycle's implementer landed.
- A fail-to-pass run: every path the change touched, in both of its runs. It uses the focused command where
  that command carries `{paths}`, and the full command otherwise. It is no suite run and records no suite
  result (**How it works: Fail-to-pass run**).

The full command runs where the finished branch is judged:

- `/superdev:review` on a scope runs it once, after the verdict first comes back clean. This exit run is the scope's one full-suite run, and its result is the suite record. It reuses a green suite record the branch tip still earns, on the same commit or across Markdown-only commits since. At its entry, the review runs the focused command over the files the scope changed and records no suite result.
- A base merge into the scope branch in `/superdev:ship` runs it once right after the merge and records the result. `/superdev:implement` merges the base into the scope branch without running a suite (**How it works: Implement starts on the current remote base**).
- The review's fix loop runs the focused command inside each cycle. A red exit run opens a fix cycle.

A slice merge runs no suite, on either tier. A break between two slices that each pass alone waits for the review's exit run, whose fix loop repairs it.

## Affected suites in a monorepo

In a monorepo the full command may take an affected form. It runs the projects a change reaches, plus every project that depends on them, as the repository's dependency-graph tool computes it: `nx affected -t test --base=main`, `turbo run test --affected`, `pnpm --filter "...[main]" test`, or `dotnet-affected`. Selection by path prefix does not qualify. A change to a shared library reaches every project depending on it, and a prefix match over changed paths cannot see that dependency. The form exits green when a change reaches no project, such as a docs-only change.

`/superdev:setup` proposes this form when it finds such a tool, verifies the tool's affected syntax against its official docs, and probes the form in a throwaway worktree before writing it. The form has to pass on the base tip, select a project after a probe commit to a leaf project, and execute at least one test on that commit. A form that fails any probe is not written, and setup names the reason. A tool that is not installed is named with its install command. Plain Bun, npm, or yarn workspaces with no such tool have no affected mode and keep the whole-suite command.

A repository with an affected form also records a `## Whole-repo command` section, one command in a backtick span that runs every project's suite:

```markdown
## Whole-repo command

`nx run-many --target=test --all`
```

`/superdev:submit-pr` runs it once on the scope branch's tip before opening the pull request and opens none when it fails. `/superdev:ship` merges only a tip it passed on. A review entered while the suite record reads red of kind `whole` runs it in place of the full command. An absent section leaves the full command as the whole suite, and every caller unaffected.

## When the full command runs anyway

Two states send a caller to the full command:

- **The changed-path set is empty and the focused command consumes `{paths}`.** A substitution over no paths would report green having tested nothing. A fixed fast subset or a self-detecting flag carries no token and runs unchanged.
- **`verification.md` carries one fenced block.** This records a repository whose focused command was never configured. A prose caller stops, runs no command, and names `/superdev:setup`. `/superdev:plan` and `/superdev:implement` invoke setup on this state before they continue.

A `verification.md` with zero fenced blocks, or no file at all, runs no suite.

## Let a focused run stand in for a full run

A scope runs the full suite at its gates: after the base merge, at the scope review, and at the run handoff. A full run can take minutes, so superdev reuses a green result where the code a run exercises has not changed. This guide shows how to let it reuse more.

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
- **Ship covers a late change.** When commits land after the review, such as a doc pass that changes more than Markdown, `/superdev:ship` runs the focused command over every path changed since the green record before it refuses. A pass merges with no full run and no second review. A fail records the suite red and points you to `/superdev:review <scope>`. The same run covers the tip after a base merge and before the push, and it needs a green record at an earlier commit than the tip.
- **The recorded rerun.** When one full run fails on a single test file, the controller can record a rerun with `scope.js suite rerun <test-file> <triage-ref>`. The controller first files a triage record that quotes the failure. The failed record then passes the gate once that file alone passes on a clean tree, and a focused run covering the whole range passes too. Only one full run at the tip may have failed, and a tip takes one rerun. The gate needs the base branch to judge the range.
- **The control run's run line.** The fail-to-pass check runs the range's tests twice. Its first run, the control run, writes a `run` line to the run trace, like any observed test run, so the carry can count it as the focused run.

### Where to look next

The contract of each verb is in `scripts/AGENTS.md` of the repository, and the decisions are in ADR 0172, ADR 0175, and ADR 0194 under `docs/adr/`.

## What this does not do

superdev performs no test-impact analysis of its own. It hands your runner the changed paths, and your runner decides which tests those reach. A runner that cannot narrow gets a fixed subset or the full command repeated.

Quoting a changed path keeps the shell from splitting it. It does not keep the runner from reading a path shaped like `--config.js` as an option. Neither `vitest related` nor `jest --findRelatedTests` documents a `--` separator for its own argument parsing.

