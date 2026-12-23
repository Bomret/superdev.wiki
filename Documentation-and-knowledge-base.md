`/superdev:document` brings a repository's documentation and its knowledge base into agreement with the
code. It adds what is new, corrects what changed, and deletes what is obsolete. It is the third step of the
command chain, after `/superdev:review`, and it also runs on its own. This page covers how the doc pass
works, the writing standard and the content-type lens it applies, how the knowledge base grows by topic, and
how a wiki page is linked from its parent.

## The doc loop

The command is a controller: it reads the configuration, picks the mode, dispatches two agents, and reports.

- **`doc-writer`** performs the documentation pass that `references/doc-pass.md` states. It rewrites the
  `AGENTS.md` hierarchy and the top-level docs the change touched, deletes stale text, and performs the
  knowledge-base pass. Over a range, it also corrects stale docs and comments anywhere in the repository
  (*What the pass corrects*). It commits on the current branch and never pushes, merges, or rebases.
- **`doc-reader`** reads the docs cold. It receives the file list, the path of
  `docs/agents/documentation.md`, a commit range, and the tree to check against, and no narrative of the
  work. It verifies every checkable claim against the repository, reports what fails, and changes nothing. `/superdev:publish-kb` dispatches it too when the base moved past
  a scope's staged pages (**Guide: Publish to the knowledge base**). That dispatch hands it the staged pages
  and the base ref, and no range: it checks their claims against the code at that ref.

### Three modes

- **Reconcile against a change.** A git range or an area path gives a focused reconcile of what changed
  there. The chain always passes the scope's own commits. The writer starts from `git diff --stat` and
  `git log` over the range, then opens the docs the changed areas touch and searches the repository for the
  names and rules the range changed. An empty invocation reconciles
  `README.md`, the whole `AGENTS.md` tree, and the knowledge base against the current repository.
- **Audit the whole doc set.** `/superdev:document audit` lets the reader go first, and the writer fixes only
  what the reader finds. The audit set is the `AGENTS.md` hierarchy, `README.md`, `CONTEXT.md`,
  `docs/invariants.md` where present, `docs/architecture.md` where it is a marked target
  architecture (**Planning a feature**), and the local knowledge-base pages. An optional `## Audit set` section
  in `docs/agents/documentation.md` adds globs. With `--chained`, the audit runs as a `/superdev:sweep` leg,
  dispatches no writer, and commits nothing (**Guide: Sweep a repository**).
- **Bootstrap a brownfield repository.** An empty invocation on a repository whose convention is the
  `AGENTS.md` hierarchy and whose root `AGENTS.md` is absent seeds the hierarchy instead. The command asks
  once before it writes anything. The writer seeds a root `AGENTS.md` and adds a child only where a subtree
  is a durable boundary with rules of its own. It proposes `CONTEXT.md` glossary candidates, and the command
  asks you to confirm or prune them before any is written. A range never bootstraps.

### What the pass corrects

Stale text outlives a change wherever it stands, so the pass does not stop at the files your scope touched. It corrects
text that says what the code does today.

- **Over a range**, it checks every comment in the non-Markdown files the range changed. It also corrects every stale
  doc and comment its search and its reading meet, whether or not your scope made it stale. **Over an area path**, it
  covers the comments in that area. A full reconcile edits no comment.
- **It rewrites comment text only**, never a code token. It leaves alone comments a tool reads, such as a lint
  suppression or a type directive, and license headers, generated and vendored files, changelogs, dated history, and
  test fixtures.
- **It reports a contradiction where the text may be right and the code wrong.** A module responsibility, a rule, an
  ADR's decision, or an invariant's statement stays as it is, and the report names `/superdev:plan`. A comment that is
  right where the code is wrong stays too, and counts as a code defect.
- **Corrections your scope did not cause** stand in their own list in the report. They land on the same branch in a
  commit of their own, unless their file also holds a correction your scope caused. A squash merge folds both commits
  into the feature.

In the target architecture, the pass corrects dead paths and the Divergences table alone (**Planning a feature**).

### The reader test

Every doc pass ends with a reader test, also a pass in which the writer changed nothing. The writer's report
names the docs it changed and every doc it read and judged current, or its reason when it judged no doc
relevant. The reader's file list holds those docs and every staged knowledge-base page whose action is not
`delete`. A marked target architecture joins the list too, also when the writer left it unchanged. It joins only beside
another doc or a staged page, and on its own it starts no reader test. On a lite run whose inline pass is still fresh, the inline pass's list takes the place of the
writer's report.

The reader checks the files in three passes. The cold read looks for ambiguity, assumed context,
contradiction, and a missing conceptual layer. The grounding pass checks every path, command, and behavior
claim against the repository. The writing-standard pass checks only the lines the range's commits added. A
staged page is checked like a doc, except that the writing-standard pass does not read it, because a staged
page is not in git.

The reader returns its findings most-severe-first: false claims, then incomplete ones, then style. The
command grants one fix round, and whatever that round cannot reach goes into the report. The command runs
no test command.

### On a live scope run

**A scope that changes only tests skips the pass.** Two things must hold. Every path the scope changes is a test path, per
`## Test paths` in `docs/agents/verification.md`. The run root's `dod.md` holds no `docs`-tagged line. An empty range is no
test-only scope. The command then dispatches no writer and no reader, stages no knowledge-base page, and says in one line
why it skipped. It still writes the stage, which records the stage and clears the docs step. A scope with a `docs`-tagged
line, or any non-test path, runs the pass.

On a live run, the command commits in the scope checkout and moves the run's stage: `reviewed` becomes
`documented`, and a run with no review recorded becomes `documented-unreviewed`. It re-checks the Definition
of Done ticks its own commits could touch, and settles the `docs` criteria (**Definition of Done and
verification**).

**A doc pass can restart the scope review.** A doc commit that unticks a Definition-of-Done line a scope review had met starts that review again once per scope run, at the stages `reviewed`, `documented`, and `submitted`. So does a related defect the doc pass meets and records (**Review**), sharing that one restart. The review's fix loop repairs the criterion or fixes the defect, and the chain continues from it. A second break or related defect in the same run starts no review, and an attended run prints `/superdev:review` instead. While a related defect stands, the doc pass writes no stage. In an unattended run, such as one `/superdev:afk` starts, the second break blocks the scope anchor. So does every other unattended exit of the doc pass that starts no next command before `shipped`. The anchor's comment names the stop. At `shipped` or later, a stop blocks nothing.

**The lite tier documents inline.** On a plan of three `behavior` slices or fewer, the controller has built every slice
itself and still holds the whole scope, so it performs the doc pass in its own context as the last step of
`/superdev:implement`. A dispatched writer would pay to rebuild the same picture from a diff. The inline pass
lists every doc it changed or judged current, and the ledger records the commit it saw.

**A fresh inline pass spares the writer.** The inline pass stays fresh while every commit after it on the
scope branch is a conflict-free merge of the base branch. `/superdev:document` then dispatches no writer,
says so in one line, and hands the inline pass's list and the staged pages to the reader. A reader finding
still gets its one writer fix round. Any other commit after the inline pass, such as a review fix or your
own commit, makes the pass stale, and so does an open `docs` criterion or a list that is missing or
malformed. The command then dispatches the writer as on any run.

The full tier keeps its dispatched writer only, because its slices are built in parallel worktrees and their
doc edits would collide on shared files such as the root `AGENTS.md`.

The command changes no code token and no test, never writes to a remote knowledge base, and never loops the reader
past one fix round. Without `docs/agents/documentation.md` and `docs/agents/knowledge-base.md`, it suggests
`/superdev:setup` and stops.

## Documents that name no tool

A team can share a repository with people who do not run superdev. A coding agent without it follows `AGENTS.md` into
`docs/agents/`, and it cannot run a superdev command. So every document superdev writes in your repository describes
the step in plain words: `docs/agents/`, the `AGENTS.md` hierarchy, the root instruction file, `CONTEXT.md`, ADRs, the
invariant register, the target architecture, and every other document there. It names neither superdev nor its
commands, scripts, or paths. The same holds for issues and pull requests (**The command chain**).

- **The exception** is a text about superdev itself, such as a defect in one of its commands or a product that connects
  to it. A value that holds the name, such as a repository name, stays as your repository holds it.
- **Text you already have** is reworded only in a paragraph a command edits anyway, or in a `/superdev:setup` re-run
  you accept. An accepted ADR keeps its text.
- **The `## Agent skills` block** of the root instruction file states each project rule in full. The documents under
  `docs/agents/` own the rules, and the block is their copy. Every doc pass compares the two and corrects the block,
  whatever the change touched. The doc reader does not ask to shorten the block, because the repetition is intended.

## The writing standard

A repository names the prose style its doc agents write in, as a `## Writing standard` section in
`docs/agents/documentation.md` that `/superdev:setup` writes. It holds one of three values:

- `controlled`: the language-neutral rule set the plugin ships, `references/controlled-prose.md`. This is the
  recommended value.
- A repo-relative path, such as `docs/style-guide.md`: the project's own style guide.
- `none`: no standard applies.

A style is a property of the repository, not of the agents. The pointer keeps the rules in one shipped file
that upgrades with the plugin.

**What `controlled` asks.** The standard merges rules that independent catalogues for technical
documentation reach from different languages, so every rule holds where a knowledge base's language is not
English. Strict mode covers procedural and safety text, with a 20-word sentence limit. Relaxed mode covers
descriptive prose such as `AGENTS.md` files, `README.md`, and knowledge-base pages, with a 25-word limit. The
rules ask for one name for one thing, the shorter and more common word, and the active voice, and forbid
hedging, evaluative adjectives, a count of a set that can grow, the semicolon, and the dash as punctuation.
Some choices cannot be language-neutral, such as the spelling convention and the number format: each
repository answers them once in its `## Writing standard` section.

**Who applies it.** `doc-writer` applies the standard to the prose it writes or rewrites, in the mode that
fits the text, and reads its own text against every rule before it commits. `doc-reader` verifies it on the
lines the range added and reports a breach as `style:`, the least severe tag. A section that names a missing
file fails no doc pass: the writer says so and continues without a standard.

**What it leaves alone.** Code, identifiers, command syntax, file paths, configuration keys, fenced blocks,
inline code, quoted output, and voiced prose such as a pitch are exempt. Turning the standard on rewrites
nothing: it binds only prose an agent writes or rewrites, so a repository's docs converge on it as they are
touched.

## The content-type lens

The content-type lens checks what kind of information a document gives its reader. `references/content-types.md`
names four kinds: **interface** (what a part is called), **reference** (data a reader looks up),
**conceptual** (why the thing exists and when to reach for it), and **procedural** (the steps of a task). The
type classifies a passage, not a file.

Reference text answers *what* and procedural text answers *how*. Neither answers *whether*. A reader who
cannot tell whether a thing applies to them cannot act on the document, however true it is. The lens asks one
question of every document: does a reader learn why this exists and when to use it?

`doc-writer` applies the lens in both passes, and it carries at least as much weight in the knowledge base,
whose topic pages are conceptual content by definition. The writer puts the conceptual layer where the reader
needs it, usually before the steps, and pads no document to reach all four types. `doc-reader` reports a gap
as `conceptual:` only where it leaves a reader unable to decide whether the thing applies to them. A pure
lookup table, a passage whose document already answers whether, and code are exempt.

The lens is never configurable and never `none`. A repository that declines a prose style still owes its
readers the conceptual layer: content coverage is a completeness property, not a style.

## The knowledge base grows by topic

`docs/agents/knowledge-base.md` names the backend, the audience, the language, and the **outline**. A value
of `none` skips the knowledge-base pass. A local `docs/kb/` backend gets its pages edited in place, because
they are repository files that ride the branch. A remote backend gets **staged pages** under
`.superdev/kb-pending/<scope>/`, never a write: one `.md` file per page, with the title and an action of
`upsert`, `patch`, or `delete` in its frontmatter. Before it stages an `upsert` over an existing page, the
writer reads that page and records its hash as `live-hash`, so a page changed in between is not overwritten.
`/superdev:publish-kb` sends the staged pages on your own clock (**Guide: Publish to the knowledge base**).

**Every page the doc pass writes is a topic page.** A topic page is a page the outline names by its exact
title, holding one subject a reader looks up, such as tests or review. Every scope whose change touches the
subject extends that page, so the page outlives the feature that first wrote it. The doc pass works each
passage into the page's own structure, never as a section per feature.

- An outline entry holding a placeholder, such as `How it works: <mechanism>`, names no page, and the doc
  pass writes no page under it.
- When no topic fits, the doc pass first extends the closest existing topic. Only when none can carry the
  text does it add one explicit entry to the outline, in the scope's doc commit, with the reason in the
  commit message and its report. It asks no question.
- A topic page is rewritten from its live body: every still-true passage another feature wrote stays, and
  only what the change affects changes.
- A change no reader of the knowledge base meets writes no page and adds no entry.
- A page the outline does not name, such as an existing per-feature page, is corrected when the change makes
  it stale, and receives no new text.

`/superdev:setup` proposes a topic outline of explicit entries for every backend, and a setup re-run offers
the topic rule to an outline that still holds a placeholder entry. An `(aggregate)` page, such as `Concepts`
here, is the one exception to whole-page staging: many scopes each contribute one section to it, staged as
`action: patch` and merged by heading.

## Pages linked from their parent

A wiki that cannot nest pages, such as a GitHub or Codeberg wiki, shows its structure only through links: a
page is reachable when its parent links to it. `/superdev:publish-kb` writes that link, so a page it
publishes never ends up an orphan.

When it publishes a page that names a parent, publish-kb reads the live parent. If no list item there links
the page by its title, it adds the page's link line under the parent's named section, after the last
top-level list item and everything that item carries, or as the section's first list item. It changes only
that one line. Deleting a page removes its link line, and leaves any other reference to the page in place,
listed in its report as **link kept in parent**. A page whose link could not be written is reported as **not
linked**, and a delete whose link could not be removed as **not unlinked**; the staged file stays, and the
next run tries again.

`/superdev:document` stages the parent, the section, and the link line for every page the outline places
under another page. To turn this on, add `- **Hierarchy:** links` to the `## Configuration` section of
`docs/agents/knowledge-base.md`, and name each page's parent and section in the outline. The link line's
address carries `{sub_url}` as written, and publish-kb replaces it with the address the wiki reports for the
page. The body format must be markdown, and an aggregate page cannot be a parent.

**A Forgejo or Codeberg wiki** can hold the knowledge base through your `tea` login. Pick **Forgejo / Gitea
repo wiki** in `/superdev:setup`: it fills in your host and `owner/repo`, checks that `tea`, a `tea` login for
the host, and `jq` are present, and declares body-link hierarchy. Create the root page first: a child
published before its root stays staged as not linked. A wiki that is enabled but empty answers its page
listing with "not found"; superdev then reads the repository, and treats the page as absent only when the
repository shows an enabled internal wiki. Gitea shares the API, but superdev has not tested it against
Gitea.
