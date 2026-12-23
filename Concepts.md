The terms an adopter configures or sizes. `/superdev:setup` records the choices (and, for the toolchain,
its findings) in the repo, so the plan and implement loop never hardcodes a specific tool. Each
mechanism built on these terms has its own **How it works:** page.

## Slice store

Where a feature's plan lives: a global **Definition of Done** plus every vertical slice (a small,
independently-green unit of work with its own spec, acceptance criteria, and dependencies on other
slices). `/superdev:plan` writes it; `/superdev:implement` reads it and drives each slice to done.

Options: GitHub Issues (each slice becomes an issue; the epic link and each dependency are two
separate, native GitHub relations — see ADR 0011 in the repository's `docs/adr/`), Jira (each slice becomes an issue, dependencies become "blocked by" links), Forgejo/Codeberg
Issues (each slice becomes an issue; a dependency is a `**Depends on:**` body-text line, or the
instance's native dependency link when its issue-dependencies unit is enabled), or another tracker
described in prose.

`/superdev:setup` also records an **assignee**: the account every issue a
run creates — the epic and each slice — is assigned to. It defaults to whoever the API token belongs to,
or you can name a different account (useful when a shared or bot token files the issues), or `none` to
leave issues unassigned. This is store configuration, not a property of any one slice — every issue a
plan creates shares the same owner. See
**Planning a feature**.

## Code host

Where the feature branch is pushed and the pull/merge request opens — GitHub, a self-hosted
Forgejo/Codeberg instance, or another host. Includes the default posture (draft, ready, or push-only)
and the base branch to target. Without a host CLI available, superdev falls back to pushing the branch
and printing a ready-to-run command to open the PR yourself.

## Documentation (in-repo)

Durable technical docs live as a hierarchy of `AGENTS.md` files: a root file with project-wide rules
and a child file per subtree that has its own durable boundary. `/superdev:plan` also records
architecture decisions, a glossary, invariants, and the target architecture alongside this hierarchy.
`/superdev:document` reconciles the whole hierarchy with the code as the third step of the chain that
`/superdev:implement` starts, described on the `The command chain` page, and can also run in an **audit** mode on demand, or **bootstrap** a hierarchy from
scratch in a repo that has none yet.

The root instruction file also holds an `## Agent skills` block, which states the project's rules in full for any
coding agent. It is the one intended copy: the documents under `docs/agents/` own the rules. Every document superdev
writes in your repository describes its steps in plain words and names no superdev command, unless superdev itself is
the subject.

A single-source rule underpins the whole hierarchy: state a fact once, in the place that owns it, and
point to it from everywhere else. A restated fact drifts the moment the owning place changes, and review
is what catches two documents that state one rule differently. A handful of deterministic **drift
assertions** in superdev's own test chain check mechanical facts only — for example, a check that every
`references/*.md` path referenced from prose still exists. None checks how a clause is worded.

A repo also names a **writing standard**, the prose style `doc-writer` applies and `doc-reader`
verifies. See
**Documentation and knowledge base**.

Both doc agents also apply a **content-type lens**: does a document tell the reader why a thing exists
and when to reach for it, not only what it's called (interface), what to look up (reference), or how to
perform it (procedural)? Unlike the writing standard, this lens is never configurable and never `none`,
because content coverage is a completeness property, not a style one. See
**Documentation and knowledge base**.

## Knowledge base

A knowledge base is a separate record for readers. It holds guides, topic pages, and concepts. It stays
distinct from the `AGENTS.md` files, which serve agents working in the repository. A repository can
configure none.

Two kinds of backend exist. A local backend keeps every page as a file under `docs/kb/`. Its pages ride
the same branch as the code, so the doc pass edits them directly and stages nothing. A remote backend
holds pages outside the repository. A wiki and Confluence are two examples. Only `/superdev:publish-kb`
calls a remote backend, and only once a human decides the feature has reached its readers.

`/superdev:setup` records the backend, its audiences, its language, and an agreed outline in
`docs/agents/knowledge-base.md`. Every outline entry names one page by its exact title, and that page
holds one subject a reader looks up: a **topic page**. The outline names no page per feature, and an
entry holding a placeholder, such as `How it works: <mechanism>`, names no page at all.

The doc pass writes the knowledge base. `/superdev:document` runs it, and on the `lite` tier
`/superdev:implement` runs it inline first. `/superdev:plan` writes no page. The pass puts each passage a
change calls for on the topic page whose subject it belongs to, and works it into that page's own
structure. Every scope that touches a subject extends the same topic page and keeps every still-true
passage other scopes wrote on it. When no topic fits, the pass extends the closest one. Only when none can
carry the passage does it add one entry to the outline, in the scope's doc commit, and state why.

For a remote backend the pass writes each page as a staged file under `.superdev/kb-pending/<scope>/`
instead of sending it. A staged file carries a `title` and one of three actions. `upsert` creates or
replaces a whole page. `delete` removes a page, and finds nothing to do when the page is already gone.
`patch` replaces or adds one section of an aggregate page.

A topic page has many writers, so an `upsert` of a page that already exists carries a `live-hash`: the
hash of the live body the pass read and rewrote. `/superdev:publish-kb` replaces the page only while the
live body still matches that hash. When two scopes stage the same topic page, the first one to publish
lands, and the second stays staged with a `live-hash` mismatch in the report. Re-running
`/superdev:document` for the second scope re-reads the live page and re-stages it with a fresh hash.

Some pages collect one section from every scope that touches a topic. This `Concepts` page works this
way. The outline marks such a page `(aggregate)` and names the heading level its sections take. A scope
that touches an aggregate page always stages a `patch`, never an `upsert`, and the sections it did not
write stay on the page. `/superdev:publish-kb` merges a `patch` with a deterministic script,
`scripts/kb-patch.js`. It finds the live section by its heading and replaces it, or appends the new
section when the heading is absent yet. The script leaves the rest of the page untouched.

## Toolchain

The repo's package manager and its build/lint/format/release commands, plus pointers to the linter and
formatter configs and any style-prose docs (`CONTRIBUTING`, `CODING.md`, coding-guideline sections in
`AGENTS.md`). `/superdev:setup` **detects** it rather than asking you to choose a backend — it scans
build/package manifests, formatter/linter configs, and style docs, records one section per workspace in
a monorepo, and asks you to confirm only the components it can't infer (an oddly-named script, an opaque
build target). Tooling a config file implies but no command runs is noted as not wired. The **test**
command is never restated here — it stays the single source in Verification, below. Re-running setup
reconciles the profile in place: newly-found tooling is added, changed tooling is updated, removed
tooling drops out, and your confirmed descriptions of still-present components are kept.

## Verification

Verification is the repo's own test command, recorded in `docs/agents/verification.md` by
`/superdev:setup`. It is the suite `/superdev:ship` takes as evidence for the head it merges, run locally or
read from named CI checks (see [Tests](https://github.com/Bomret/superdev/wiki/Tests)). `/superdev:review` and `/superdev:implement` run no full suite, and no hook runs
one on a merge. A repo with no `docs/agents/verification.md` has no suite, and no step runs one.

The file carries up to two fenced code blocks, taken by position. The first is the **full command**, run
verbatim. The optional second is the **focused command**: the one every step inside the implement loop
runs — the implementer's TDD increments, the lite tier's inline loop, and the slice-reviewer's re-run. The
documentation step runs no test command.

What makes a command the focused one is that it **costs less than the full suite**, not that it narrows
by path. Three shapes qualify, and setup picks among them from the runner it detects:

- A runner that maps a source file to the tests covering it — `vitest related`, `jest
  --findRelatedTests` — gets a **`{paths}` form**, and it carries that runner's pass-with-no-tests flag.
  Without the flag, a change set holding no tests reports red rather than green, which the documentation
  step meets on every scope because its range is prose.
- A runner with no such mapping gets a **fixed fast subset** instead — `pytest tests/unit`, the unit
  tests with the slow integration tests left out. It names its own tests rather than deriving them from
  the change set, so it always collects tests and never meets the failure above.
- A **self-detecting runner flag** — `vitest --changed`, `jest -o` — carries no `{paths}` token either,
  but computes the change set on its own exactly as a `{paths}` form does, and can collect nothing from
  an empty one. It carries that runner's own pass-with-no-tests flag for the same reason a `{paths}` form
  does (`vitest --changed --passWithNoTests`, `jest -o --passWithNoTests`).

A repo records **no focused command** in two cases only: the full suite is already cheap, or no cheaper
subset exists to name. Setup records which case applied, as prose beside the single block, never fenced —
a fenced reason would be read as the focused command itself. Every caller then runs the full command,
which is what a repo configuring nothing keeps.

The **full suite** runs once for every scope, at `/superdev:ship`, after the pull request opens and on the exact
head ship merges. Where `docs/agents/verification.md` lists named CI checks in a `## CI` section, ship reads
those checks instead and runs no suite locally. Otherwise ship runs the full command on that head, unless a
recorded green result or a carry the tip still earns covers it (ADR 0255). `/superdev:review` starts no
full-suite run, and a fix cycle's implementer runs its own focused tests. `/superdev:implement` runs no full suite at all.

An optional `## Timing command` section holds a command reporting what the suite's tests cost. It lives
in a backtick span rather than a fence, so it never lands in the focused slot, and a test audit is its
only reader.

## Execution tiers

Unlike the concerns above, this isn't something you configure or detect. `/superdev:implement` derives
it automatically, every run, from how many slices the plan has:

- **Full** (more than 3 slices): unblocked slices run in parallel, each in its own isolated git
  worktree with its own implementer. Behavior slices get a separate correctness review and an
  over-engineering review before the controller merges them one at a time.
- **Lite** (3 slices or fewer): the controller implements each slice itself, test-first, in a single
  dedicated scope worktree. Your own checkout is never switched. There are no per-slice worktrees, no
  parallel workers, and no per-slice review, because the overhead isn't worth it for a plan this small.

Either tier hands off the same way. `/superdev:implement` stops once every slice sits on the scope
branch. `/superdev:review` and `/superdev:document` carry the run to a finished branch, and
`/superdev:submit-pr` opens the pull request. `/superdev:ship` then merges it and applies the deploy
posture. `/superdev:verify-ship` settles the criteria only a deployed system can show, and
`/superdev:wrap-up` closes the scope anchor and cleans up the run. See
**The command chain**.
`/superdev:plan` tells you up front which tier your slice count will trigger.

## Unattended runs

superdev ships no command that drives the chain unattended. Any chain command (`/superdev:implement`,
`/superdev:review`, `/superdev:document`, `/superdev:submit-pr`) accepts `--unattended`, an argument to
that one invocation rather than a property of the run: a stop with a **standing answer** takes it, and a
stop with none blocks the scope anchor instead of asking. Whoever invokes the command, a person or an
external loop, passes the token. `/superdev:ship` carries no unattended mode.

## Deploy posture

What `/superdev:ship` does with a feature's deploy targets once its pull request has merged. You choose
it once per repository, in `docs/agents/deployment.md`, through `/superdev:setup`:

- `none` deploys nothing. This is also what a repository without `docs/agents/deployment.md` gets.
- `manual` prints each target's deploy command for you to run.
- `auto` runs each target's command against the merged commit.

Each feature names its targets on its scope anchor, on a `**Deploy:**` line that `/superdev:plan` writes.
superdev never deploys under `auto` unless you chose it, and never during an unattended run.

## Seed gaps and seed deviations

Each config document under `docs/agents/` starts from a seed that ships with the plugin. Later releases
add sections and rules to the seeds, and a configured repository does not receive them on its own. A
**seed gap** is a seed section your document lacks, or a seed rule a section lacks or contradicts.
`/superdev:setup check` lists the seed gaps for each document, and a `/superdev:setup` re-run offers to
add each one. Where the seed asks for a value specific to your repository, such as a triage label, the
re-run asks the same question a first setup asks.

A slice-store seed leaves out a rule that holds on every backend, because one shared contract in the plugin states
it. A document written from an older seed still carries the rule in full. That copy keeps working, because a
document's own statement of a rule wins over the contract. `/superdev:setup check` lists each such **moved rule** as a
seed gap. A re-run shows your text beside the contract's, and removes your copy when you apply it.

A difference that consists only of a superdev command, script, or path in your text is no gap. A re-run offers those
replacements as one diff per file.

A gap can be deliberate, for example a link direction your tracker uses the other way round. Record it
as a **seed deviation** when the re-run offers it. The deviation goes into the document's own
`## Seed deviations` section with your reason, and setup does not report it again. A rule you keep in
full this way stays as you wrote it. Switching to a different backend writes the new seed fresh and drops
the old deviations.

You can also record a deviation for the tool-name diff, for a part of the
`## Agent skills` block, and for the target-architecture marker.

A deviation can go stale when a later release renames the rule it names. `/superdev:setup check` lists
such a **stale deviation** without reporting it as a gap, and a re-run offers to drop it or keep it. A
kept one is offered again until you drop it.

## Prepare command

A new git worktree holds the tracked files only. Installed dependencies, such as a monorepo package's
`node_modules/` or the output of `dotnet restore`, are ignored files, so a worktree superdev creates for a test
run has none of them, and its tests can fail for that reason alone. The prepare command is the one shell command
that makes such a worktree ready to run the tests, usually the repository's install.

It lives in an optional `## Prepare command` section of `docs/agents/verification.md`, in a backtick span, in
one of three states:

- **A command**, such as `bun install --frozen-lockfile`. superdev runs it at the root of every worktree it
  creates or reuses for a test run, before that worktree's first test run: the scopetree at implement start and
  again at review start, each slicetree, a recreated scopetree, and the fail-to-pass run's own worktree before
  each of its two runs.
- **`none`**: a new worktree runs the tests as it stands, and nothing is prepared.
- **Absent**: no section, or a section holding neither. Nothing is prepared, and a fail-to-pass run runs its own
  control instead of reusing a passing run from the run trace, because it cannot know that its worktree holds
  what that run's tree held.

The playbooks call `scope.js prepare <tree>`, which runs the command that tree's own configuration states. A
preparation is no test run. One that fails, or that changes a tracked file, stops the step and names the command and what happened; in a fail-to-pass
run it makes the outcome `unknown` with a `prepare=` reason, which no reviewer reads as a verdict.

`/superdev:setup` proposes the command from the repository's manifests and lockfiles, or `none`, runs a proposed
command once in a probe worktree before it writes it, and `setup check` reports a missing section. See ADR 0218
in the repository's `docs/adr/`.

## Commit convention

The commit convention is your repository's rule for the text superdev writes there: every commit, every merge commit,
and every pull-request title. It lives in the `## Commit messages` section of `docs/agents/code-management.md`, as one
prose rule with one example for each of the three kinds.

**Why it exists.** A repository can enforce its own message format with a commit-msg hook, a commitlint config, or a
review rule. superdev writes commits by your rule, so the hook accepts them and nothing has to bypass it.

**How you set it.** `/superdev:setup` proposes the rule from what the repository already shows: commitlint configs,
commit-msg hooks, and the subjects of recent commits other than merges and release-bot commits. Conflicting evidence
appears side by side, and setup writes only the rule you confirm or edit. A repository without the section follows
Conventional Commits. A later `/superdev:setup` run offers the section to a document that lacks it, and offers to move a
commit rule written under another heading, since superdev reads only `## Commit messages`.

**What a rule can use.** A rule can name the kind of change a commit makes, the feature's change type, the feature's
slug (the second segment of its scope branch name), and the slice's or feature's issue reference. superdev never invents a value the rule requires and it was not given.

**When git refuses.** A hook that refuses a commit or a merge stops the run with git's own output. superdev never
passes `--no-verify` and never rewrites the message to get past the hook. An unattended run, one started with the `--unattended` flag, blocks there.

## Test slots

A test slot is one place in a repository's pool of test runs that may run at once on this machine. The
`scope.js test`, `scope.js fail-to-pass`, and `scope.js prepare` calls of the main checkout and of every worktree
share the pool, and a call waits while every slot is held. Two repositories never wait on each other.

You size the pool per machine with `verification.testSlots` in `.superdev/info.json`, a whole number from 1 to 64.
Unset, the count is 1: most test runners already use every core, so one run at a time is close to the machine's
throughput and free of port and database clashes. Raise it only when your suite's runs share no fixed port,
database, or container. `/superdev:setup` asks for the count. The **Tests** page covers what a waiting run shows
and how a dead run's slot frees.

## Child deadline

The longest time one headless `claude -p` session may run when `/superdev:afk` or `/superdev:conduct` starts it.
Without a limit, a session that hangs would hold the run that started it for good. You choose the deadline once per
run, in the same question as the permission mode: 4 hours is offered first, 8 hours second, and you can type any
other length in minutes or hours. The run records it, and a resumed run keeps it.

Each session start, and each resume of a conducted session, gets the whole deadline. A session still running at its
deadline is stopped together with every process it started: superdev sends a polite stop first and a forced one five
seconds later. `/superdev:afk` then reports the anchor as failed, with the timeout as its reason.
`/superdev:conduct` reports the participant as failed, and a rerun offers to resume it, or only a fresh start where the session ended before it wrote a transcript.

An afk run recorded by a superdev release without the deadline can be resumed, and the resume settles its interrupted
anchors, but it starts no session. Discard it and start a fresh run. A conducted run recorded without the deadline asks for it once when you rerun it.
