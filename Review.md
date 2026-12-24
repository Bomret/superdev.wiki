superdev reviews its own work twice on a large plan: each slice before it merges, and the integrated scope
before the pull request. A review that finds something fixes it in a bounded loop. This page covers what gets
reviewed, how a reviewer reaches its verdict, how findings get fixed, the models behind each dispatch, and where
a finding goes that the loop does not fix.

## What gets reviewed

### Each slice

On a plan of more than three `behavior` slices, the full tier, `slice-reviewer` checks each `behavior` slice before it
merges. `mechanical` and `docs` slices get none, and a plan of three `behavior` slices or fewer has no per-slice review.
The first review's subject is the diff between the slice branch and the scope branch. A re-review's subject is
the fix cycle's range.

### The integrated scope

`/superdev:review` on a live scope checks the integrated scope branch against the run's Definition of Done.

- **Entry.** It runs no test and starts no full-suite run at entry: `/superdev:ship` takes the full-suite evidence, from the named CI checks or a local run (**Tests**). A fix cycle makes one full run only for red evidence that names no failed test file (**Red evidence closes on the cycle's own runs**). The entry reads red evidence instead: a red suite record at the tip or an ancestor of it, naming its commit and failing test files, and, where `docs/agents/verification.md` names CI checks and a pull request is open, a failed named check on that pull request's head, with its link and the commit it ran on. Review raises that check only where the head is the tip or an ancestor of it, and a later passing run that covers it closes it. Before the first reviewer starts, the review asks you whether to set a red suite record aside (**Tests**, **A suite result you decide to accept**). Each other red, and a suite record you do not set aside, is a Critical finding in the fix list, even when the reviewer finds nothing else. A CI read that fails prints one unreadable line, and the review continues.
- **The base.** At every stage before `shipped`, `submitted` included, it first merges the remote base tip into the scope branch when the branch lacks it, so the review judges the code that will land. A merge that resolved a conflict gets a `final-reviewer` re-review of its conflict resolution plus its reach, never of the whole range, and neither the merge nor that re-review counts toward the fix cap. Review pushes nothing: at `submitted` the merged tip stays local until `/superdev:ship` pushes it (**The command chain**). At `shipped` and `closed` it merges nothing.
- **The reviewer.** It dispatches `final-reviewer` with the anchor's title and the path to `dod.md`. The
  reviewer derives acceptance criteria from the title before it reads the plan's (**Planning a feature**),
  returns a verdict for every criterion (holds, broken, ceiling, accepted, or doc pass), and reviews the code
  adversarially for correctness, consistency, whole-scope brevity, security, and performance, through the
  review checklist's named lenses.
- **The over-engineering pass.** `simplicity-reviewer` runs on the entry review, except on a full-tier scope
  whose every slice is `behavior`. The controller warrants a cut it recommends only when the cut honors the
  rules your repository documents for itself (its `AGENTS.md` or `CLAUDE.md` files, its `docs/agents/`
  configuration, and its invariant register), and names each cut it declines with the rule it would break.
  Each warranted cut joins the findings as a Minor (ADR 0228). A re-review gets no over-engineering pass. On a
  delta review the pass reads only the delta, and a repeat review that finds the scope unchanged runs none.
- **A repeat review.** A clean review records the scope tip its final verdict judged, beside a digest of the
  Definition of Done's criteria. When you run `/superdev:review` on the scope again, after red CI, a base merge,
  or more commits, it reads only what changed since that tip: the new commits, each base merge as its conflict
  resolution, and the code and prose those changes reach. Every criterion they do not touch keeps its recorded
  verdict. A scope whose tip has not moved, with no red evidence and no related defect standing, dispatches no reviewer
  at all, and an open criterion still holds the stage. The review reads the whole range again, and names why, when no tip is recorded, the recorded commit was
  rewritten or is gone, the criteria changed, the old base cannot be traced, or the installed git is older than
  2.36 and cannot show a merge's conflict resolution. A review that leaves any finding standing, other than a
  deferred one, clears the record, so the next one reads the whole range.

### A subject you name

`/superdev:review` also reviews a commit range, a branch, a path, or the working tree with no run behind it.
Such an ad-hoc review writes no run state.

`/superdev:review` with no argument and `/superdev:review .` at the repository root read the same subject.
Review takes the first step that finds one:

1. **Uncommitted changes** in the working tree. When a scope run waits for review, it names that run in one line.
2. **The branch against base**, when the current branch has commits ahead of it.
3. **A scope run** waiting for review (stage `merged` or `documented-unreviewed`), reviewed against its
   Definition of Done. With several, it asks which one.
4. **The whole repository as it stands**, read-only, after listing every scope run with its stage.

`.` from a subdirectory reviews that directory. An argument review cannot resolve, a path outside the checkout,
and a ref that names a file stop with the argument named. A branch or range accepts git's revision syntax, such
as `HEAD~3` or `main..`, and one holding whitespace, a shell character, or a leading `-` is refused. A path whose
diff is empty falls back to the files under it as they stand. Under `/superdev:sweep`, review skips step 3.

## How a reviewer reaches its verdict

**The slice reviewer decides blind.** A reviewer that reads the implementer's account of the work first is more
likely to agree with it, so the review settles its verdict before it opens that account (ADR 0114). The
dispatch hands it the slice's specification, its acceptance criteria, the subject to review, and the path of
the slice's progress log, and no text from any implementer's report.

In the blind pass, the correctness lens checks that the slice does what the specification asked, meets every
criterion, adds nothing extra, opens no injection vector, and leaks no secret. The verification lens runs no
test. It reads the slice's recorded runs in the run trace, which no agent wrote, and judges whether they cover
the changed code (**Tests**). It also reads the produced artifact against intent.

**The implementer checks its own work first.** On the full tier, an implementer that builds or fixes a slice
writes a self-check to the progress log before it reports. It walks each acceptance criterion, each edge case
the specification names, and each invariant the specification cites. It marks an item covered only where it
quotes what the item demands beside what the work does. A file name, a test name, or a commit alone does not
count. Where the specification cites a reference, such as a mockup or a design-system component, the quote
comes from that reference. An item that names a set, such as every page, is checked member by member. An item
that no tool in your repository can observe is marked `not observable` and reported as a concern, and the
slice reviewer judges it like any other claim. The reviewer reads the self-check only after its blind pass
(ADR 0205, ADR 0231).

**The log can only make it stricter.** After the blind pass, the reviewer opens the progress log. Reading it
can add a finding or raise a finding's severity, never withdraw or downgrade one. A deviation the log explains
stays a finding, and a log that reports a green suite settles nothing the reviewer has not verified. What the
reading adds goes into a separate `### After reading the progress log` section, and the verdict line comes
last.

**A re-review closes a finding from the diff.** It judges an earlier finding closed only from the diff and the
recorded runs, never from a log line that says it is fixed. A defect the first review missed surfaces at the
scope review, whose entry reads the whole scope branch unless a repeat review reads only the delta.

**Dependency verification.** An implementer that adds a direct dependency to a package manifest records it in
the progress log, with the URL of the official documentation or registry page it checked. A new dependency
with no log line naming that exact package and a URL is a Critical finding. A lockfile-only change, a version
change, and an addition outside a manifest are no new dependencies.

The controller owns the progress log: it seeds it, passes its path to every agent of the slice, and appends
each outcome. The order is enforced by prose alone, and superdev measures no prompt change against a baseline
(ADR 0129), so nothing shows that the blind pass helps. When the permission classifier denies the reviewer's
dispatch, the controller reviews the slice inline, which is not blind but keeps the dependency check and the
one-way rule.

**A check that claims more than it exercises.** A test or a drift check can pass and still prove less than its
name, its assertion message, or the criterion it is cited for. A check named "rejects every malformed header"
that feeds one header missing its colon is the case. The slice reviewer and the scope reviewer both apply this
smell from the review checklist: they reconstruct the input the check feeds and the property it asserts, state
both, and compare them with the claim. A check that passes whatever the code does is a tautological test
instead, and a finding names one of the two. Neither applies to a check that two sources agree, or to a pin on
text that only a person or a model reads. The test audit does not apply this smell.

**Prompt prose in a governed repository.** In a repository whose glossary defines **Prompt concept**, both
reviewers apply two more lenses to the prompt prose a change adds or edits. A review of standing code judges the whole governed prose instead. The overlap lens finds two
sentences that give one instruction under one condition. The form lens judges each sentence by the sections of
the controlled writing standard that hold for a model reader. Those sections cover words, verbs, sentences,
definitions, procedures, headings, lists, and punctuation, and they exclude the word limits. Every form finding
is Minor, and a scope re-review left with only Minor overlap and form findings ends the fix loop.

**What the reviewer left unread.** A reviewer handed a large change can run out of room before it has read
all of it, and a report written from part of a change reads as complete. So the whole-scope reviewer ends every
report with one `Unread:` line: `none`, or each changed file it did not read in full. `/superdev:review`
relays that line at the end of every report, adding the untracked files a sweep's code leg leaves outside its
range. A report that carries no line reads `not reported`, and a review that dispatched no reviewer reads
`not run` with its reason. Neither is ever shown as `none`. On a scope review the line names the range it
covers, so a re-review that read only the last fix's commits never reads as covering the whole scope. An
unread file is no finding: the line changes no verdict and stops no run.

**Severities.** Findings are sorted into Critical, Important, and Minor. A criterion the scope reviewer calls
broken is a Critical finding, and the controller unticks it with a note before anything is fixed.

## How findings get fixed

### On the scope

A scope review reports first, then fixes every finding it lists without asking whether to: Critical,
Important, and Minor findings, warranted cuts, red evidence, and every related defect the run recorded
(**Defects related to the scope**, below). A Minor-only verdict continues the previous fix
implementer, a warm cycle, under the same 3-cycle cap. Every cycle's re-review, whatever the findings' severity,
continues the same `final-reviewer` and reads the cycle's commits plus their **reach**: each file that cites a
changed file, section heading, concept label, or symbol, read at the enclosing concept. It re-judges the criteria
those touch, and every other criterion keeps its verdict. A fresh reviewer reads the whole range only when that
resume fails. This trades a second fresh read of the whole scope for speed: a defect only that read would
find reaches ship or the pull request instead (ADR 0273). Apart from the suite question at entry (**Tests**), an attended
review asks one question, before its first fix dispatch, once per broken Definition-of-Done criterion: fix it, or accept it as unmet with your reason. An accepted criterion
carries an `accepted:` note with that reason and leaves the fix list. You can also confirm that the criterion holds, with
your own observation. It then carries a `met:` note and leaves the fix list too. An unattended review never
offers to accept a criterion. A review whose only standing findings are deferred has nothing to fix and asks
no such question. To keep a finding unfixed, stop the run.

Each cycle dispatches one implementer with the complete list. A finding that names failing behavior gets a RED
test that reproduces it first, and a finding whose cause is not yet established runs the diagnosis loop first.
A finding that names none, such as naming, takes no RED test and is verified by reading. A cycle runs test
files: the one each increment works on, then the test files the cycle changed. The one full run is for red
evidence that names no failed test file.

Every fix dispatch asks the implementer to find each **sibling surface**: another place in its checkout that
states the rule the fix changes, such as a reference, a glossary entry, a comment, or a test. It brings each
into agreement and reports what it checked and changed. The `AGENTS.md` files and the knowledge base are
reported unedited, because the doc pass owns them. The controller greps for the rule's key phrase in its old and
new wording, and sends back a report that missed a hit.

**Red evidence closes on the cycle's own runs.** A cycle that fixes red evidence proves it with a passing run of
each failed test file at the cycle's tip. Red evidence that names no failed test file, a failed named CI check
included, takes one passing run of the full command there. The report says ship takes the full-suite evidence
again. A clean verdict starts no full-suite run.

**The cap is three cycles.** A clean verdict ends the loop, and a finding still standing becomes a follow-up,
never a fourth cycle, attended or unattended: every cap a runner can suspend by judging the rest cheap is no
cap. At the cap, a remainder of only Minor findings advances the stage, each named in the report. A remaining
Critical or Important finding, broken criterion, red evidence, or related defect stops
the run with an unresolved defect (below). Its last message prints `Blocked:` with `/superdev:review <scope-slug>`, the command
that resumes it.

On a clean verdict, the controller ticks the criteria the fix reported met, clears any standing unresolved
defect, writes the stage, records the reviewed tip, and starts `/superdev:document`. On a scope at
`submitted` it starts `/superdev:ship` instead where your consent stands, and prints it where it does not (**The
command chain** → *The repair loop*). A `docs` criterion that the fixes unticked sends it to document first.

### On each slice

On the full tier, each `behavior` slice gets the same loop before it merges, with the same one-dispatch,
complete-list, and RED-test rules and the same cap of three. The over-engineering pass runs beside the slice's
first review. This loop never asks. At the cap, a remaining Critical or Important finding marks the slice
`blocked`.

**A slice merges once only Minor findings remain.** Its Minors go to the run's Minor queue, so a slice does not
wait on small fixes before the slices that depend on it can start. After the last slice merges, one sweep fixes
every queued Minor and one review checks it, within 3 cycles. A Minor still open after that is named in the
run's report. `/superdev:status` shows the queued Minors of a run that has not swept yet.

**Small fix rounds continue where they left off.** A fix round that carries only Minor findings, in the sweep
or in `/superdev:review`, continues the same fixer instead of starting a new one. In `/superdev:review` it also
continues the same reviewer, which then reads only what that round changed.

### On an ad-hoc review

A small fix should not cost a whole scope. When every condition holds, an ad-hoc review asks one question:
fix every finding inline, or leave them.

- The review runs attended, without `--chained`, `--unattended`, or `--conducted`.
- The run of the changed test files did not fail.
- At least one finding stands, a warranted cut included.
- The fix of each Critical and each Important finding is small work by the four conditions of **Planning a feature** →
  *Leaving superdev for small work*. One that fails a condition means no offer, and the review names `/superdev:plan`.
- The subject ends at a commit. Uncommitted changes get no offer.
- No `review-fix/` branch exists yet for the reviewed commit.
- The session can write under the main working tree (**Scope runs** → *A session that cannot write under the main
  working tree*).

A yes never touches your checkout. The review cuts a branch `review-fix/<short SHA>` from the reviewed commit
into a fix worktree under the main working tree's `.superdev/review-fixes/`, runs the prepare command there, and
dispatches one implementer to fix the whole list. A finding that names failing behavior gets a failing test first. One
run then covers the fix. It is your repository's complete selector where a fix repairs a defect or changes behavior and
the selector is usable. Otherwise the changed test files run. A repository with no test command records that no test
ran. The review judges the four conditions again on the fix's diff, and its own `final-reviewer` re-reviews only
the fix's commits. That is the only cycle.

A failed run or a broken condition skips the re-review, and the fix is not reported as done. A failure that the
reviewed commit already had is named and does not count.

The report names the branch, its commits, the test result, and what the re-review still lists, and how to bring
a completed fix in: `git merge -m "<message>" review-fix/<short SHA>` with your own message, or a cherry-pick. The review
merges, pushes, and opens nothing.
It removes a clean fix worktree, keeps a dirty one and names it, and keeps the branch. A fix that stops before it commits
anything leaves no branch behind, unless its worktree is dirty. Whatever the fix leaves open goes to
`/superdev:plan`, which takes the kept branch as its starting point.

## The models behind each dispatch

Every superdev agent carries a default model. A dispatcher, the controller or a parent agent, passes a model it
judges right for the work, or omits `model` to run that default. No hook refuses a dispatch for omitting one.
`CLAUDE_CODE_SUBAGENT_MODEL_FORCE` overrides every choice, the agent's default included.

## Where the rest goes

The fix loop changes *how* the code meets the Definition of Done, never *what* it does.

### Findings beyond the Definition of Done

A finding that states an **enhancement**, a capability no rule of your repository, the intent, or the feature's
contract demands, leaves the loop as a **deferred finding**, whatever its severity. It blocks nothing: a verdict
whose only remaining findings are deferred counts as clean, unless a related defect stands.

A finding that states a **defect** never defers, whatever its remedy adds (ADR 0325). A defect breaks a rule
already stated: a wrong result, a crash, a broken guard, a stale contract. A finding the reviewer cannot place
counts as a defect. A criterion the reviewer derives that the code fails is a defect too, and the loop fixes it.
A deferred bullet from an earlier review that states a defect re-enters the fix loop at the next review.

A **guard-rail remedy** stays in the loop (ADR 0097, ADR 0153): a case in an existing test suite, a case or row
for an existing drift check, or a prose fix that makes shipped text agree with a rule the repository already
states. A remedy that builds a new scanner, hook, or script verb, or changes what a plugin user can observe, is
still deferred. A criterion the reviewer derives that the Definition of Done lacks and the code already meets is
fixed with the guard-rail remedy that proves it, and writes no new criterion.

The review files a **triage record** for each deferred finding in your slice store the moment it defers: an
issue carrying the `triage` label on Forgejo, Codeberg, GitHub, and Jira. The label name is configuration in
`docs/agents/issue-tracker.md`. A triage record carries no feature label and no `ready` label, so
`/superdev:implement` never selects it. It stays a note for a human until someone plans it: start
`/superdev:plan` with the record's reference or its title. The record names the finding, why no criterion covered
it, the date, the scope branch, and the scope anchor, in plain words (**The command chain** → *Text in your slice
store and pull requests*).

The run's ledger also carries a `**Deferred:**` bullet with the record's reference, and `/superdev:submit-pr`
copies it into the pull-request body under `## Deferred to a plan`. The triage record is the copy that outlives
the run. Creating it is best-effort: a failed write is reported once, and the ledger bullet still stands.

A later review in the same run may find a guard-rail remedy for a deferred finding after all. Once a fix cycle
lands it and a re-review no longer lists the finding, the run removes the ledger bullet, closes the triage
record with a comment naming the fixing commit, and rebuilds the pull request's `## Deferred to a plan` section
when the pull request is already open. You can resolve a bullet yourself: pipe its exact text, as
`scope.js get deferred` prints it, to `scope.js deferred resolve -`.

### Defects related to the scope

A run meets defects no slice covers: in an implementer's report, a reviewer's, a doc pass, a merge, or the
plan's own code reading. The **relation test** decides where each one goes. A defect is a **related defect** when any of these holds:

1. it sits in code the scope's diff changes;
2. it sits on a path the feature's changed code calls or is called by;
3. it is another instance of a defect or failure-mode class the scope fixes or a Definition-of-Done criterion
   names, in a parallel place;
4. it breaks the contract the feature delivers in a parallel implementation of that contract.

A relation nobody can settle counts as related. A related defect is fixed in this run, never shipped beside the
feature. The controller captures it the moment it meets it: a triage record in your slice store, and a
`**Related:**` bullet in the ledger that names the defect, the clause it meets, and the record.

```markdown
**Stage:** merged
**Related:**
- the Forgejo seed's second listing stops at a short page as the first did — clause 3 — triage record #884 (2026-12-10)
```

While a bullet stands, the run records no review, documentation, or submission stage, and `/superdev:submit-pr`
and `/superdev:ship` refuse, each naming `/superdev:review`. A doc pass that meets one sends the run back to the
scope review, through the one review restart it shares with a broken criterion. `/superdev:plan` places a related
defect it finds in a planned slice or a slice of its own in this scope. `/superdev:status` shows each standing
bullet.

The scope review lists every standing related defect at Important or above, never Minor, and no clean verdict
passes while one stands. Once a re-review confirms the fix, the review removes the bullet and closes its triage
record, or comments on it when an open scope anchor absorbs it. One still standing at the 3-cycle cap becomes an
unresolved defect worded `related defect standing at the cap: <the bullet>`, and the next review lists it again.

On a plan that spans several repositories, a related defect whose fix belongs in a sibling repository goes to that
repository's live run, or stands here as an unresolved defect when no run is live there.

### Defects unrelated to the scope

An **observation** is a real defect a run meets that no slice covers and that the relation test finds unrelated
to the scope, such as a flaky test in untouched code. Gating a merge on it would be wrong, so no review takes it.
The controller writes a triage record the moment it meets one, never at a handoff, so a run that blocks or is
abandoned has already recorded it. The record is the only artifact, it carries no severity and
holds no stage, and capture reads before it writes, so one defect met many times is one record. A failing test
in red evidence is no observation: it is a Critical finding and joins the fix list, unless you set that suite result aside.

The scope reviewer reports an unrelated defect it meets under its own `Observations` heading, outside the severity
ladder, and it weighs nothing against the verdict.

### Defects left standing

A run records two kinds of trouble. `**Degraded:**` says how much of the chain actually ran: a denied dispatch,
or a pass that could not reach what it needed. `**Unresolved:**` says whether the branch is sound: a defect the
run found in your code and left standing.

A command writes an unresolved entry where the run gives up, never where the defect first appears. These are the
cases:

- The review's fix loop reaches its cap with a blocking finding, attended, unattended, or conducted. A related defect
  still standing there becomes such an entry too.
- The anchor's Definition of Done check refuses before the scope is shipped.
- The documentation pass unticks a criterion its own change broke, or leaves a `docs` criterion unmet.
- A review fix cycle lands commits after the documentation pass of a `documented` or `submitted` scope. Each `docs`
  criterion it unticks gets an entry.
- A related defect belongs to a sibling repository that has no live run (**Defects related to the scope**).

A defect found and then fixed leaves no trace. `/superdev:status` shows the entry as an `unresolved:` line.

```markdown
**Stage:** reviewed
**Unresolved:**
- scope suite red at the 3-strike cap — two fixture assertions in the payment path (2026-08-14)
```

`/superdev:submit-pr` names every standing entry. Attended, it asks once whether to open the pull request with it
standing; unattended, it refuses. `/superdev:ship` asks the same once before it merges. The pull-request body
carries the entries under their own heading, apart from `## Degraded passes`.

A run that comes back, fixes the defect, and gets a clean verdict clears every entry at once,
because that review re-verifies the whole scope. A related defect the cap left standing clears only once a
re-review has confirmed its fix. A blocked slice is no unresolved defect: its `blocked` status in the
ledger's slice table is its record.

### Drift no review reaches

Some drift reaches no review: a fact restated in prose goes stale when its source changes, and a claim about the
Claude Code platform has no source in the repository. The documentation convention states a fact once, in its
owning place, and other documents link there. `/superdev:document audit` reads the whole doc tree cold, and
`doc-reader` verifies a load-bearing platform claim against official sources, tagging one it cannot verify
`unverified:`. In the superdev repository itself, the maintainer-only `drift-check` runs under
`node scripts/run-tests.js`: it checks mechanical facts, such as a link that resolves or an ADR number that is
unique, and fails on forbidden forms in shipped prose, never on how a clause is worded (ADR 0153).






