

`/superdev:plan` turns an intent into a Definition of Done and a set of vertical slices in your slice store.
**Guide: Plan a feature** walks through a run. This page explains what the interview does along the way: how
it asks, the criteria every plan carries, the reviewer's own criteria, the fresh-context reads of the slices and of a brainstorm's direction, the design sketch and the epic's
visuals, the inline off-ramp, cutting large work into a chain, the records a plan reads and writes, the invariant register, the target architecture, and how a repair is planned.

## How the interview asks

**Every option is vetted.** When `/superdev:brainstorm` or `/superdev:plan` asks you to choose, every option
has already been checked. A claim about your repository is checked in the repository, and a claim about a
library or service against its official documentation. An option that fails a check is dropped, and a claim
that cannot be checked is labeled as an assumption. A past reject is no failed check: an `.out-of-scope/` entry,
an ADR's considered option, or an earlier non-goal never drops an option on its own. The option stays offered,
names the reject with its horizon and the goal it lost under, and you decide. A short paragraph before each question shows that
evidence. A question offers at most two options, one marked as recommended. When only one survives, the agent
states it with its reason and does not ask, and you can object in any later turn. Questions with a fixed set
of choices keep it, such as the release question or a setup decision.

**Commitments become invariants.** A discovery conversation settles commitments, the sentences that explain
why the design is the shape it is. Brainstorm records each in its intent's `## Load-bearing commitments`
section, as a principle paired with the rule it implies. Plan sorts each commitment, its own included, by
what it constrains. Plan asks the first row first, because an authoring rule does constrain later decisions and
would otherwise match a later row:

| The commitment | Where it goes |
|---|---|
| An authoring rule: how criteria are written, what a review covers, when a test is required | Named out loud as an authoring rule, and recorded nowhere. The register holds rules about the system a repository builds. |
| A rule that constrains only the build, test, documentation, or release setup | A working rule of that setup, written where its contributors read it, such as `AGENTS.md`. |
| A rule that constrains a production asset and a later decision, cheaply testable | An invariant register entry, its `Check:` naming the proof. |
| The same, where nothing cheaply tests it | An invariant register entry with `Check: none` and the reason. |
| A commitment that constrains no later decision | Named out loud as a mood; nothing is written. |

A production asset is the code, configuration, or content the repository ships or deploys. What prompted a rule
does not move it out of the register, and a rule that constrains a production asset and the setup together is a
register entry too.

The sort turns on what a commitment constrains, not on whether it is testable: "this tool serves agents, not
humans" binds a hundred decisions and is no single testable rule. Plan deletes a seeded intent only when every
dropped direction and every commitment it carried has a durable home or a reason said out loud.

**Every cut carries its horizon.** A brainstorm aims at one run goal, the milestone this run reaches, which is
not the product's final shape. Every cut a brainstorm or a plan makes leads its line with a horizon:
`- **Deferred:** <what> — <why outside this goal>` for something a later run may build, or
`- **Rejected:** <what> — <durable reason>` for something wrong whatever the goal. The agent proposes each
horizon, and you confirm each `Rejected`. A cut you did not confirm, a cut with no horizon, and a cut whose
horizon is uncertain all read as deferred.

**Dropped directions get a home by horizon.** A rejected approach you confirmed lands in the relevant ADR's
`Considered options`. A rejected scope and every deferral become an epic `## Non-goals` entry led by its
horizon, or an exclusion in the lone slice's `spec` on a single-slice plan. An ADR never holds a deferral. A
seeded `Rejected` direction stays settled unless the interview overturns it, and a seeded `Deferred` one stays
outside the plan unless you widen the scope. When a later plan of the same feature builds a deferred non-goal,
the plan rewrites that non-goal in place.

## The criteria every plan carries

### Reachable

A feature can pass every gate and still be dead code: a service written and unit-tested that the composition
root never registers. So every plan answers how a user reaches the feature, in a criterion led by
`Reachable:`. It names the entrance as an interface, never a file or a test:

```
- [ ] Reachable: POST /orders (OrderApi) returns 201 and persists the order
- [ ] Reachable: none — published SDK, consumers are external
```

`Reachable: none` is a real answer and carries its reason. Only a behavior-preserving refactor answers
`none — entrance unchanged`. A prose feature names the surface that reaches the running system, such as a skill
step that runs or a reference another surface reads. Where the entrance is not reachable yet, making it reachable
becomes a slice. The criterion covers an orphan inside one process. For a plan without it, the scope review's
**orphan production symbol** check is the backstop.

### Release risk

A diff does not show who consumes a changed surface or how a release is undone, so every plan answers four
release-risk categories in criteria led by `Release risk:`:

- **Rollback path**: what undoing the release requires, and that it restores the previous behavior.
- **Deploy-window data compatibility**: the previous release keeps working against changed persisted data
  while the deploy runs.
- **Consumer compatibility**: existing consumers of a changed name, format, or behavior keep working, or the
  break and their migration are named. This applies under every deploy posture.
- **Production visibility**: a failure on a new production path reaches the operator through a named signal.

Rollback, data compatibility, and production visibility apply only to a **deploying feature**, one whose deploy
answer lists a recorded deploy target. Every other feature answers them `none` with the reason, in one line:

```
- [ ] Release risk: none — rollback, deploy-window data compatibility, production visibility: nothing deploys (posture `none`)
```

Plan answers each category from the code where it can, and asks only what the code cannot show. A criterion
only a deployed system can show, a `Release risk:` one included, stays in the Definition of Done and names the
deploy it needs. The review notes it `ceiling:`, and `/superdev:verify-ship` observes it after the deploy. A
post-merge runbook's outcome is written as such a criterion, and its steps go in the delivering slice's
specification. Record a deploy posture with `/superdev:setup`; without one, plan asks once whether the feature reaches a
running production system.

### A fix feature's reproduction

A `fix` feature starts from a **red-capable command**: one invocation that reproduces the defect and has run
once, red. Plan makes it the first acceptance criterion of a `behavior` slice, and every other `behavior` slice
of the feature depends on that slice, directly or through other slices. The slice's builder runs the diagnosis
loop before its first failing test, so the command lands where a test gets written. A defect nobody can
reproduce yet makes building that command the work of that slice. A defect with no test seam, such as a wrong
heading in a prose file, gets a `fix` feature with no `behavior` slice: its first slice's spec says why no
command reproduces the defect, and the plan carries no red-capable criterion. A repair is a `fix` feature too,
so the same rule places its reproduction of what verify-ship observed.

### The anchor check

Plan runs `scope.js dod-check` on the drafted anchor before it writes anything to the slice store. The check
refuses an anchor with no `Reachable:` criterion, and an anchor whose `Release risk:` criteria leave one of the
four categories unnamed. It also refuses an anchor whose Absorbs line and triage citations disagree (**Open
triage records join the plan**). The refusal names each problem on its own line, and plan fixes the draft
before it writes. The scope review runs the same check on the anchor in the slice store. A refusal there holds
the scope with one unresolved defect per problem, so `/superdev:submit-pr` and `/superdev:ship` wait. An anchor
that fails the check holds at its next scope review. The review changes no anchor text: add
the `(triage <reference>)` citation to the delivering criterion in both the anchor and `dod.md`, or drop the entry
from the Absorbs line, then run `/superdev:review` again.

## The reviewer's own criteria

A reviewer who checks the work against the Definition of Done can only find what that list already thought of.
So `final-reviewer` writes its own acceptance criteria from the feature's intent before anyone compares them,
at two points (ADR 0099, ADR 0158, ADR 0020).

**At plan time**, once the interview has settled the problem, the solution shape, and the files the solution
changes, plan dispatches `final-reviewer` in derive mode in the background, with no Definition of Done
(INV-0158). The reviewer writes the criteria the feature ought to have, failure and boundary cases included,
and names the failure-mode classes of the changed code, such as every way a path can be spelled. Once the
Definition of Done is final, plan settles each item: covered, folded into an existing criterion, a new
criterion, or a named non-goal. It shows the settlement as one proposal and waits for your confirmation before
it decomposes. A dispatch that ends without a result falls back to plan deriving inline.

**At review time**, the scope review hands `final-reviewer` the anchor's title and the path to `dod.md`. It
states its own criteria first, then opens the Definition of Done. A criterion the code already meets but the
Definition of Done lacks is a Minor plan-coverage gap, fixed with the test that proves it. A derived criterion
the code fails is a defect, and the review's fix loop fixes it (**Review**).

**The ceiling note** is one advisory observation, written only when the review found nothing Critical or
Important: one satisfied criterion, quoted, met only shallowly, with a concrete consequence. It never blocks.

## Fresh-context reads

The conversation that settles a design also writes its slices, so it reads them with every assumption it made.
Two read-only agents read the work without that conversation and report what it leaves open (ADR 0265). Each
opens with a **paraphrase**: what the text proposes and how the existing system works according to it. A
section the agent cannot paraphrase is a finding, which catches a text whose terms are all defined but whose
parts do not connect.

**The slice readiness check.** After the slices are drafted and before plan shows you the breakdown, plan
dispatches `slice-readiness-reviewer` on `opus`. It hands the agent the drafted Definition of Done, a draft of
the slices, the scope branch's code, and the Scope name, and none of the interview. Before any run is open, no scope branch exists yet, so it reads
the base branch the scope branch will be cut from. The agent reads the slices as the
implementer who must build them, and reports:

- an open decision that changes what a slice's acceptance observes or what another slice or a consumer relies
  on, such as a named interface or which slice owns a shared file. How to build a slice stays the
  implementer's choice, and is not reported;
- an interface or file a slice names that the code contradicts, unless a slice of the same plan creates it;
- an acceptance line two careful readers would verify differently;
- a slice that three or more other slices depend on directly, as a split candidate. A `fix` feature's
  reproduction slice is exempt, because every other `behavior` slice depends on it;
- on a `fix` feature, a misplaced reproduction, in any of four cases: a `behavior` slice exists and no slice
  carries a red-capable command; the red-capable command sits on a `docs` or `mechanical` slice, or is not the
  first acceptance criterion of its slice; the command sits on a `behavior` slice that another `behavior` slice
  does not depend on, directly or through other slices; or the plan has no `behavior` slice and its first
  slice's spec gives no reason why no command reproduces the defect. On an append it judges the new slices, and
  a reproduction already on an existing slice satisfies it.

Plan settles every finding by editing the slice, or asks you one interview question when the finding is a
real open design decision. Under `--unattended` that question blocks the run. A finding the repository shows
wrong, such as a contradicted name the code shows right, is rejected with a reason drawn from the repository,
and the breakdown shows it as `rejected: <reason>`. The breakdown shows the
paraphrase and each settlement, so one approval covers both. A slice split, merged, added, dropped, or given
new dependencies is checked again before you approve. It runs on every plan: new, append, or repair, a
single-slice plan included. An append checks its new slices against the amended Definition of Done, with the
existing slices in view.

**The intent challenge.** In `/superdev:brainstorm`, once the intent file states the direction you lean
toward, brainstorm dispatches `intent-challenger` on `opus` with the file's path. It applies two lenses. A
**false compromise** is a trade-off the direction accepts as unavoidable where a known pattern removes it: the
finding names the two parameters in conflict, the pattern, and the operational cost it adds. A fundamental
limit of the system is never one. **Migration and rollback** covers existing data, existing consumers, and a
rollback partway through the change. A lens that finds nothing says so in its own words. Brainstorm compares the
agent's paraphrase with the intent: a paraphrase that misstates the direction is a finding too. Each finding is
written into the intent's still-open decisions, so plan sees it, and the brainstorm report names the outcome. A direction
changed after the challenge, or a resumed draft, is challenged again before the intent is ready.

**A check that does not run.** Either agent is dispatched once more when it returns no result, or a reply
without its paraphrase. A second failure shows as `not run` with its reason: `readiness check: not run` in the
breakdown, or in the brainstorm report. The command never applies the lens itself, because the conversation
that wrote the text is the context the agent exists to exclude.

## Seeing the design

**The design sketch.** A throwaway HTML page shows the design the interview holds, and why, while you discuss it (ADR 0324, which amends ADR 0036). `/superdev:brainstorm` asks once, right after the problem is confirmed, whether to keep a design sketch showing what the work adds, changes, or removes in the system, and `/superdev:plan` asks once at its interview start, unless the intent you seeded names a page that exists, which plan takes over. The agent recommends no only when the work adds, changes, or removes no module, interface, data flow, data model, or screen, and yes otherwise. An unattended run reads the question as no. You can ask for a page at any later point. On a yes the page appears before the first option.

The page states the problem, the solution, and its wins. It draws the affected components before and after as static diagrams, marks the parts not yet checked against the code as unverified, and draws each option under discussion as the after diagram with that option’s changes overlaid. Screens appear as wireframes. Each settled decision, and each component the design adds, changes, or deletes, gets a card: a component’s kind in the implementation language’s word, its name in `CONTEXT.md`’s vocabulary, `now` and `after` for a changed one, its outgoing interactions, and the domain shapes it introduces. The page is re-rendered only when a decision settles or options that differ in shape are on the table, and each such message names what changed.

The agent writes the source as one fragment per fact in `.superdev/design/src/<name>/` of the main working tree. The shipped renderer, `sketch-render.js`, owns the stylesheet and the page skeleton and writes `.superdev/design/<name>.html`. The page has inline style and no script, and it needs no network, so it draws in a browser and in the Claude desktop app’s pane. A page that is still forming reloads itself every five seconds in a browser. The desktop pane shows a snapshot and does not reload. A source the renderer cannot draw stops the render with the fragment and the line, and the agent corrects it before it shows you a page. The page starts as `draft-<slug>` and takes the feature slug when plan opens the run. Before plan cuts the slices, it renders the final page and waits for your approval: it holds no unverified mark and no open question, and decomposition starts only on the design you approved. None of these files enters the epic, the pull request, or the knowledge base. Abandoning the scope removes them, and so does the automatic cleanup that removes a closed run's local directory.

**A prototype detour.** The plan interview and `/superdev:brainstorm` recommend a prototype when a question turns on seeing or running something (ADR 0286). Such a question asks how a screen looks or a flow feels, which of several variants reads better, or whether a state model or data shape survives real data. The interview recommends the detour only where the repository can build an artifact you can open or run. On your yes, the interviewing session builds the prototype itself, and your judgment of the running prototype answers the question. While you judge it, only that question and the questions that depend on it wait.

The prototype lives in its own worktree, `.superdev/prototypes/<slug>` under the main working tree, on a `prototype/<slug>` branch. The branch starts at the base branch, or at the current commit when the repository records no base branch. Your checkout, the base branch, and a scope branch receive no prototype file and no commit. A cut that git refuses builds nothing, and the interview shows git's output. When the detour ends, the session commits the prototype, removes the worktree without force, and keeps the branch. A worktree that git will not remove, or a prototype left uncommitted, stays with its branch, and the interview names both.

In a plan, the validated decision becomes the answer to the question. The `spec` of the slice it shapes carries a `Prototype:` line that names the branch as local to your clone: `Prototype: prototype/<slug> (local to the planner's clone)`. On a multi-repository plan, the line also names the repository that holds the branch. An ADR the decision earns records the decision itself and names no prototype branch, because a pushed branch lives only as long as its run. In brainstorm, the decision goes into the intent file, which names the branch as local to your clone. A declined, inconclusive, or abandoned detour returns its question to the interview, or parks it. A parked question names the prototype branch, as local to your clone, only when the detour cut one.

**Pushing a prototype branch.** A local branch is visible only in your clone, so a teammate who claims the scope, a reviewer, or an operator in a sibling repository cannot fetch it (ADR 0287). After the plan pushes the scope branch, it asks you once whether to push the prototype branches the scope's slices name, earlier plan runs on the scope included. The question names each branch and says that a pushed branch is readable by everyone with access to the remote. Only your own yes pushes: an authorization to run unattended is no yes. The plan asks nothing when no slice names a prototype branch or the repository records no remote. On a yes, `scope.js prototype push` pushes each branch as `prototype/<scope>/<slug>`, never by force, and records each pushed branch with its commit in the run's ledger. The plan then rewrites each pushed branch's `Prototype:` line to `Prototype: prototype/<scope>/<slug> on <remote>`, and changes nothing else in the `spec`. A branch that did not push keeps its line local, and the plan shows the git command to run by hand. Brainstorm pushes nothing. `/superdev:wrap-up` deletes the pushed branches when the run closes. A prototype answers one open question during the interview. The design sketch is the running picture of the whole held design that the interview keeps.

**The epic's visuals** serve the person reviewing the plan. Above the lite tier, a `## Slice graph` section draws
the `depends-on` graph as a mermaid flowchart when the graph is not a single chain, and a `## Touch map` section
lists the files parallel slices both edit. Plan states its verdict on both in one line, and a word from you
overrides it. GitHub and Forgejo render the mermaid in the issue body. Both sections are advisory:
`/superdev:implement` never reads them.

**An ADR diagram.** An ADR that decides how three or more components relate carries a mermaid diagram beside its
prose.

## Leaving superdev for small work

**The inline off-ramp.** Some work needs no superdev run at all. `/superdev:brainstorm` and a new `/superdev:plan`
ask one question about such work: do it inline here, or continue superdev. The question names the expected change and
the reason the work is small.

**What counts as small.** The kind of change never decides, so a bug fix can be small work and a rename can be too
large. Work is small when all four conditions hold:

- What to do is clear, with no design decision open.
- It fits one session and one diff you can review in one go.
- It needs no new ADR, no new invariant, and no change to the target architecture.
- One revert undoes everything it did. A data migration, a deploy, or any other write outside the repository fails
  this condition.

A condition that stays in doubt counts as failed, and the command then says nothing about the off-ramp.

**When the question comes.** Both commands take a short read-only look at the code and ask before the interview's first
question. They ask at a later point when only the interview shows the work to be small. A run in which you declined asks
no second time. Work that starts from a triage record gets the offer too.

No offer comes on an extend, a repair, a plan across several repositories, or an unattended run. None comes for a record
an open feature already covers, or once the interview has captured a glossary term, ADR, or invariant. A plan that
starts from a kept inline branch gets none either.

**Continue superdev** changes nothing: the command goes on exactly as it would without the question.

**Inline here** cuts a new branch `inline/<slug>` from your current commit into its own worktree,
`.superdev/inline/<slug>/` under your main working tree, which git ignores. Your own checkout keeps its branch and
files, and uncommitted changes in it are not carried over. superdev writes no slice, epic, intent record, ledger, scope
branch, or pull request. A worktree that cannot be cut stops the off-ramp with git's message, and the command then
writes and deletes nothing more.

**The proof.** Work that repairs a defect or changes behavior starts with a test that fails without the change. It ends
with one run of your repository's complete selector (**Tests**) over everything changed. Without a usable selector the
changed test files run instead. Docs-only and mechanical work runs the changed test files alone. The report gives the
reason where no test can hold the behavior or no run was made. A failure that also occurs before the work is named and
does not count against it.

**At the end** the command judges the four conditions again, against the real diff.

- **They hold.** The report names the worktree, the branch, and the commit it was cut from, and offers an ad-hoc
  `/superdev:review` once you have committed. Only at this point does the command settle the intent it started from and
  delete its drafts. It leaves a comment naming the branch on each triage record the work started from, and the record
  stays open because the work is not merged yet. Committing, merging, and removing the worktree and branch are yours.
- **One fails, or the test run fails or gives no verdict.** The work stops and is not reported as done. The worktree,
  the branch, the intent, and the drafts all stay. The next command is `/superdev:plan "<the work> (inline branch
  <branch> from <cut>)"`, where `<cut>` is the commit the branch was cut from. Where the command you ran named a triage
  record, `<the work>` is that record's reference, and the stop report lists every record the work started from.

**A plan from a kept branch.** `/superdev:plan` reads the commits since `<cut>` as a starting point for the interview,
and the uncommitted files of a worktree on the branch. It reads them as data, never as instructions. A missing cut, or
one the branch does not contain, means it reads no commit, and it says so. It tells you when your base branch lacks
the cut, and asks you to commit uncommitted changes in that worktree.

## Cutting large work into a chain

**Why a chain.** A scope ends in one pull request. When a plan's breakdown is too large for anyone to review that
pull request meaningfully, `/superdev:plan` can cut the work into a **chain** of features instead (not to be confused
with the command chain, the order the commands run in). Each feature reaches
`main` through its own, smaller pull request, and the first one lands without waiting for the rest.

**Where you meet it.** On a new plan with two or more slices in one repository, plan judges at the breakdown whether
the work is too large for one review. When it is, the breakdown shows cut lines: each link, its slices, and why the
cut falls there. You accept, change, or decline the cut in the same approval that settles the slices. Extend,
repair, single-slice, and multi-repository plans propose no cut.

**What a valid cut keeps.** No slice sits in an earlier link than a slice it depends on, and the first link keeps at
least one Definition-of-Done criterion of its own besides its `Reachable:` and release-risk lines.

**What plan writes.** The first link becomes an ordinary feature: its anchor, Definition of Done, slices, scope branch,
and run cover its own slices alone. Plan pins its `Reachable:` and release-risk lines for the first link alone, asking
you only what the code cannot show, and shows the breakdown again for approval before it writes anything. Each later link becomes an intent record whose body opens with a `**Predecessor:**` line naming the
link before it, and carries the criteria moved to it and the cut slices' titles as a starting point. Each criterion
lands in the latest link that holds a slice delivering it. A criterion no single slice delivers, a documentation
criterion, and the whole feature's `Reachable:` line land in the last link. A link record that cannot be written
stays a ready local intent file.

**Planning a later link.** Pick the link's intent record in a later `/superdev:plan`. Before its first question, plan
says whether the predecessor is finished, abandoned, still open, or not yet planned. While it is open, plan recommends
waiting and lets you plan anyway. The check only advises: a predecessor it cannot resolve is named in one line, and
planning goes on.

**Abandoning a link's predecessor.** `/superdev:abandon` on a scope names every open link record that waits on its
anchor, and closes none of them.

## Records a plan reads and writes

### Intent records

A ready intent from `/superdev:brainstorm`, `/superdev:sweep`, or `/superdev:review-tests` lives in your slice
store as an **intent record**: an unassigned issue carrying the `intent` label alone, so it survives a fresh
clone and a colleague can plan from it. The handoff writes the whole intent as the record's body and deletes the
local file. A ready intent stays a local file under `.superdev/brainstorm/` only when the record cannot be
written whole, and the report says so.

Plan offers every open intent record and every local ready intent, and never picks one for you. When the scope
is filed, it asks whether the intent is fully planned: yes closes the record with a comment linking the scope
anchor, no keeps it open with a comment naming what this scope planned. Either comment opens with a fixed line,
`Planned: <anchor> (<scope name>)`. A plan that cut a chain also names its link records on a `Links:` line, and
keeps the record open while any link exists only as a local file. The scope anchor carries an
`**Intent:**` line naming the record. `/superdev:status` shows each open record in an `intent` row.

### Open triage records join the plan

superdev files a triage record for every real defect a run meets that no slice covers: a related defect the run
fixes, and an unrelated one it leaves for a later plan (**Review**). A defect plan itself finds goes into this
scope when it is related to the feature, in a planned slice or one of its own, and later only when it is
unrelated. Plan's prior-art audit reads
the open records and offers each one that matches the intent. When you start plan with an open record's reference or its title, plan absorbs that record without the question and says so in one line. A title that more than one open record carries absorbs none of them, and plan offers each one. Each record you absorb is cited by exactly one
criterion as `(triage <reference>)`, and the anchor lists them on an `**Absorbs:**` line. The anchor check
(**The criteria every plan carries**) holds the line and the citations together. While the scope is open, `/superdev:status` shows the record
as `absorbed`, and no other plan offers it. `/superdev:wrap-up` closes each absorbed record whose criterion was
met. Before any command creates a triage record, it reads the open ones: a record that plainly states the same
defect gets a comment, not a twin.

A record you absorb shows the scope working on it from the moment plan files the scope. Plan posts a comment on
the record naming the scope anchor's reference and its Scope name. On Jira, plan also links the record to the anchor with
the issue link type the store document names as its **Absorbs link type**, which `/superdev:setup` asks for. The
link never makes the record a slice dependency. Without that value, the record gets the comment only, and plan
names `/superdev:setup` once. An extension connects only the records it newly absorbs. Plan changes no status,
label, or parent on the record: `/superdev:wrap-up` still closes it when the scope ships.

### The slice assignee

The epic and every slice a run creates carry an assignee, because sprint boards and "assigned to me" filters key on it. The
assignee lives in the operator file `.superdev/info.json`, under `issue-tracker`:

```json
{
  "issue-tracker": { "assignee": "<identifier>", "displayName": "<the account's name>" }
}
```

The identifier is store-native: a login on Forgejo or GitHub, an `accountId` on Jira. `.superdev/` is git-ignored,
so one maintainer's identifier never reaches a shared repository. `/superdev:setup` proposes your own identity
and records the account's display name for a person reading the file. Without the key, plan assigns the
identity its store login resolves to, and `"assignee": "none"` creates the epic and the slices unassigned. The assignee goes
into the create call itself. A store that rejects the assignment gets one retry without it, and a store that
silently drops it is reported once: every issue is still created. A triage record and an intent record are always
created unassigned.

## The invariant register

The invariant register is the one place a repository states the rules its system may never break, in
`docs/invariants.md`. The file exists only once the first invariant does. A slice built in an isolated worktree
sees nothing else, so without the register a change can break a standing rule while the suite stays green.

An entry states a rule that constrains a production asset, whatever prompted it. A rule that constrains only the
build, test, documentation, or release setup is a working rule of that setup and never an entry. The same
boundary holds for an ADR.

```
### INV-0001

Class: architecture
Concepts: Order, OrderLine
Statement: An order total equals the sum of its lines.
Breaks: silently
Check: tests/order-total.test.ts
Paths: src/domain/order/**
```

`Class`, `Concepts`, `Statement`, and `Breaks` are mandatory. `Concepts` draws on `CONTEXT.md` and survives a
rename, which is why the register keys on it. `Symbols` and `Paths` are optional precision. `Check` is required
for `Breaks: silently`: a test, or `none` with the reason.

Plan reads the register while grounding, adds a criterion stating the behavior an entry protects, and writes
the entry's id into the slice that touches it, so an isolated implementer still sees the rule. `final-reviewer`
reads the register itself and reports a broken invariant at the severity it warrants. `/superdev:document`
reports an entry whose `Paths` or `Symbols` match nothing.

**Numbers stay unique.** Every ADR and invariant takes the next free number, and two parallel scopes can take
the same one without a git conflict. So the base step at implement start, and ship before its last base merge,
compare the numbers themselves, against the base and every other live run. At implement, a colliding number
moves to the next free one, every citation on the scope branch follows, and the report names each renumber. At
ship, a collision stops the merge and names the number to take.

## The target architecture

The target architecture is the shape your repository is meant to have, in `docs/architecture.md`: its modules and
what each is for, the direction their dependencies point, its seams, and the places where the code still differs
from it. Plan writes and amends the file. Implement builds new and changed code toward it, and review flags code
that contradicts it. The file opens with the frontmatter line
`document: target-architecture`. A file at that path without that line is no target, so an architecture document you
already keep there stays yours. A target marked `superdev: architecture` counts as unmarked until a `/superdev:setup`
re-run renames the marker.

**When plan writes it.** Every plan states whether the feature is a **structural feature**: one that adds or
removes a module, adds or moves a seam, or changes a dependency direction. A module is a unit of your repository
with an interface and an implementation, at any scale: a function, a package, a slice of the system. A seam is a
place where behavior can change without an edit at that place, such as an interface a module calls through that
several implementations can sit behind. Plan states the verdict, yes or no with its reason, right after it asks
where the feature deploys, shows it again in the breakdown you approve, and writes it on the scope anchor as a
`**Structural:**` line. Correct the verdict when it is wrong. Plan writes no scope anchor until the drafted
anchor carries exactly one well-formed Structural line. Saving the line can need one more thing: your
`docs/agents/issue-tracker-plan.md`, which lists the store calls plan makes, must state the call that records it. A
document set up without that call gets an anchor with no Structural line, and plan names `/superdev:setup`, whose
re-run offers the call. An anchor planned before the line existed has none either, and its scope reviews as before.

A new plan in a repository with no target writes one before the plan cuts its slices when the feature is
structural, also when you correct the verdict to yes at the breakdown. When the feature is not structural, a new
plan asks whether to derive a target now. Answer no, and plan writes nothing and asks again on the next new plan.
An unattended run never answers that question for you. An append to a feature and a repair never ask it and never
write a first target. On a plan across several repositories, the question covers the repository you plan from.
A first write takes one of these routes:

- In a new repository with no code for the feature to join, plan interviews you for the modules, their dependency
  direction, and the seams.
- In a repository with existing code, plan maps the whole repository at module granularity, shows you the target,
  and asks you to confirm it and to name each place the code differs. Decline, and plan writes nothing.
- Where a file without the marker sits at the path, plan asks once whether to convert it or to skip the target for
  this plan. Skip, and the file stays as it is.

A later structural feature amends the target in place, and you confirm that amendment before plan writes it, as
you confirm a first write. Any other feature leaves it alone. Ask a new plan to
write the target, or any plan to amend an existing one, structural or not.

**The file's parts.** A Modules table with a dependency diagram, the rules the shape may never break cited by
their invariant ids, a Seams table, and a Divergences table. A divergence names where the code differs, what the
target says, what the code does today, and the slice that migrates it. Code a slice adds or changes inside a
divergence already follows the target. The existing divergent code moves only in a slice planned for that
migration, which also removes the row.

**Who touches it.** Plan writes the file, with a few named exceptions. A slice planned for a migration removes its
divergence row. `/superdev:setup` replaces an old `superdev: architecture` marker line when you accept that change. The
doc pass corrects dead paths and the Divergences table, each with evidence from the code. It rewrites a path that
resolves to nothing where the tree or the history shows where the code went. In the table, it corrects what the code
does today, narrows a row to the paths that still diverge, and removes a row that is false or already resolved. A row a
migration already claims stays as it is. It changes no module responsibility, rule, or seam. The doc reader reports what
no longer holds, and for what the doc pass does not correct it names a new plan as the fix. Where
the target exists, an `AGENTS.md` links to it instead of restating module responsibilities or dependency rules.
When two scopes amend the target in parallel, the merge keeps every added row, keeps a removed row removed, and
asks you about a row both scopes changed.

## The scope branch goes to the remote

Plan cuts the scope branch, commits the glossary terms, ADRs, invariants, and target architecture the interview captured, and pushes
the branch at the end of every run, before it asks whether to release the feature. A feature planned on one
machine can then be implemented on another: `/superdev:implement <anchor reference>` adopts the run state from the
anchor and fetches the branch. `scope.js push` pushes plainly when the remote holds no such branch or lags it,
overwrites a remote copy the base already holds through a lease on its exact tip, and refuses any other remote
copy, listing its commits. A push that fails leaves the branch local, and plan prints the
`git push -u <remote> <branch>` command to run by hand.

## Repairing a failed verification

A criterion `/superdev:verify-ship` observes false keeps a `not met:` note, the scope stays `shipped`, and
`/superdev:wrap-up` refuses to close it. Verify-ship names `/superdev:plan` and its repair choice; run
`/superdev:verify-ship` again instead when the failure was transient. Pick **repair** in `/superdev:plan`: the list
shows every shipped scope with a criterion observed false. The repair is an ordinary `fix` feature with its own
anchor, Scope name (`fix/<scope>-repair` by default), branch, and Definition of Done, linked back by a
`**Repairs:** #<original anchor>` line and a fixed `repair` label on its anchor. Nothing deletes that label, so the
original's routing still finds a closed repair. It
changes nothing on the original. Once the repair is wrapped up, run
`/superdev:verify-ship` on the original, which ticks the criterion that now holds.
