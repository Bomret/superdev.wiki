`/superdev:document` brings a repository's documentation and its knowledge base into agreement with
the code. It adds what is new, corrects what changed, and deletes what is obsolete. It is the third
step of the command chain, after `/superdev:review`, and it also runs on its own.

This page explains the three modes, the two agents, the reader test, and the knowledge-base staging.

## Roles

The command itself is a controller. It reads the configuration, picks the mode, dispatches the agents,
and reports. Two agents do the work:

- **`doc-writer`** performs the documentation pass that `references/doc-pass.md` states. It rewrites
  the `AGENTS.md` hierarchy and the top-level docs the change touched, and it deletes stale text. It
  applies the content-type lens (**How it works: Content-type lens**) and the configured writing
  standard (**How it works: Writing standard**). It commits on the current branch, performs the
  knowledge-base pass, and never pushes, merges, or rebases.
- **`doc-reader`** reads the docs cold. It receives the file list, the path of
  `docs/agents/documentation.md`, a commit range, and the tree to
  check against, and no narrative of the work. It verifies every checkable claim against the
  repository, reports what fails, and changes nothing.

## Reconcile against a change

A git range (`BASE..HEAD`) or an area path gives a focused reconcile of what changed there. The chain
always passes a range: `/superdev:review` hands on `merge-base(base, <type>/<scope>)..<type>/<scope>`.
The writer starts from `git diff --stat` and `git log` over that range, then opens only the docs the
changed areas touch. An empty invocation gives a full reconcile of `README.md`, the whole `AGENTS.md`
tree, and the knowledge base against the current repository state.

## Audit the whole doc set

The argument `audit` inverts the order: the reader goes first, and the writer only fixes what the reader
finds. The audit set is the `AGENTS.md` hierarchy, `README.md`, `CONTEXT.md`, `docs/invariants.md`
where present, and the local knowledge-base pages where the backend is local `docs/kb/`. An optional
`## Audit set` section in `docs/agents/documentation.md` adds globs to that set.

The reader receives no writer commit range in an audit, which tells it to skip its writing-standard
pass. The reader also treats every hook-enforcement claim as load-bearing and verifies it against the
hook source under `hooks/`. With `--chained`, the audit runs as a `/superdev:sweep` leg. It dispatches
no writer, commits nothing, and returns its findings to the caller (**Guide: Sweep a repository**).

## Bootstrap a brownfield repository

An empty invocation on a repository whose convention is the `AGENTS.md` hierarchy, and whose root
`AGENTS.md` is absent, seeds the hierarchy instead of reconciling. The command asks once before it
writes anything. On a large repository it first fans out read-only explorer passes and hands the writer
compressed maps of structure, vocabulary, subsystem boundaries, and build conventions. A small
repository skips that step, and the writer explores it directly.

The writer seeds a root `AGENTS.md` with purpose, structure, stack, working rules, and a routing index.
It adds a child `AGENTS.md` only where a subtree is a durable boundary with rules of its own. It mines
an existing `README` or `docs/` tree as input and links to it instead of copying it. It proposes
`CONTEXT.md` glossary candidates in its report and commits none of them. The command presents the
candidates for confirmation or pruning, then re-dispatches the writer with the confirmed set. An empty
confirmed set means no `CONTEXT.md`.

A range or an area path never bootstraps, so the chain's doc pass cannot seed a whole repository's
docs. A repository with a custom documentation convention falls through to a normal full reconcile.

## The reader test

Every doc pass ends with a reader test, also a pass in which the writer changed nothing (ADR 0219).
The writer's report names the docs it changed and every doc it read and judged current. When it judged
no doc relevant, it states its reason instead. The reader's file list holds the changed docs, the
judged-current docs, and every staged knowledge-base page whose action is not `delete`. A writer report
that names no doc, with no page staged, leaves the reader nothing to test: the command then relays the
writer's reason and says the reader had no in-repo doc to test.

The reader checks the files in three passes. The cold read looks for ambiguity, assumed context,
contradiction, and a missing conceptual layer. The grounding pass checks every path, command, and
behavior claim against the repository: the scope checkout on a live run, the current checkout
otherwise. The writing-standard pass checks only the lines the range's commits added. On a live run the
range is the scope's own commits, which hold the writer's commits too, so the pass judges every doc line
the scope added. On an ad-hoc run the range is the writer's commits, and a writer that committed nothing
hands none, so that pass has no lines to judge and says so.

A staged page is checked like a doc. Its body's claims are grounded against the code. Its frontmatter
and its links into the wiki are no claims about the repository, and the writing-standard pass does not
read it, because a staged page is not in git.

The reader returns its findings most-severe-first: false claims, then incomplete ones, then style. The
command grants one fix round. It re-dispatches the writer with the findings in that order, and whatever
one round cannot reach goes into the report. A finding on a staged page goes to the same round, and
the writer corrects the staged file. The command runs no test command (ADR 0189). The report states
the reader test's result on every doc pass.

## The knowledge-base pass

`docs/agents/knowledge-base.md` names the backend, the audience, the language, and the outline. A value
of `none` skips the pass. A local `docs/kb/` backend gets its pages edited in place, since they are
repository files that ride the branch.

A remote backend gets staged pages, never a write. The writer puts one `.md` file per page under
`.superdev/kb-pending/<scope>/`, or under `.superdev/kb-pending/_adhoc/` outside a live scope run.
The frontmatter carries the title and an action of `upsert`, `patch`, or `delete`. Before it stages an
`upsert` over an existing page, the writer reads that page through `publish-kb.js --read` and records
the returned hash as `live-hash`. Nothing later in the chain sends the staged pages.
`/superdev:publish-kb` does, on the operator's own clock (**Guide: Publish to the knowledge base**).

## On a live scope run

When the range is a live superdev run, the command commits in the scope checkout and writes the run's
stage. A stage of `reviewed` becomes `documented`. A run with no review step recorded becomes
`documented-unreviewed`. A stage of `shipped`, `submitted`, or `closed` stays as it is. The command
also re-checks the Definition of Done ticks its own commits could affect (**How it works: Definition of
Done ticks**), and an untick keeps the stage where it stands.

A `lite` run performs the documentation pass inline, in its own context, and records that in the
ledger. The command takes no decision from that record: it dispatches the writer on every live run, so
the writer names the docs it judges current, and the reader tests them together with the scope's changed
docs and staged pages (**How it works: Inline documentation on the lite tier**).

## What it does not do

The command writes no code and no tests, never writes to a remote knowledge base, and never loops the
reader past one fix round. Without `docs/agents/documentation.md` and `docs/agents/knowledge-base.md`,
it suggests `/superdev:setup` and stops (**Guide: Install and configure**).
