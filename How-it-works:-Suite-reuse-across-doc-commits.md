superdev runs your full test suite in `/superdev:review` and records the result with the commit it ran on. `/superdev:ship` merges only a tip that carries a green result. The documentation step runs after the review and commits documentation changes, so the tip moves past the recorded commit. Tests verify what your project ships, and documentation is not part of it, so superdev runs no test after the review to cover those commits.

## What it does

A green full-suite result recorded on an earlier commit also covers the current tip when all of these hold:

- The earlier commit is an ancestor of the tip.
- Every file changed since ends in `.md`. A deleted file and both names of a renamed file count. `.MD`, `.mdx`, and `.markdown` do not qualify.
- No changed file is a test path, per the `## Test paths` section of `docs/agents/verification.md` at the tip, or the default patterns.
- `docs/agents/verification.md` itself did not change.
- No test run recorded at the tip failed, and the latest one, if any, does not read `unknown`.

No test needs to run at the tip. `/superdev:document` runs no test command.

## Where you meet it

`/superdev:ship`, `/superdev:submit-pr`, and `/superdev:review` all ask `scope.js suite reusable` whether the tip carries a green result. On a scope whose doc pass changed only Markdown, the answer is yes, and ship merges with no test run after the review.

A doc pass that touches anything else, such as a code comment, a test fixture, or the verification configuration, gets no Markdown-only carry. In a repository that declares a complete selector, ship then runs the focused command over every path changed since the green record, and merges when it passes. Without the declaration, ship refuses and points you to `/superdev:review <scope>`.

## What to watch for

A Markdown file your test suite reads or executes, such as a README run as a doctest, is covered only when it matches `## Test paths`. A change to one after the review carries with no run, so a breakage it causes shows up in the next scope's review.

## What to configure

Nothing.
