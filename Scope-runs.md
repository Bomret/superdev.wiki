
A **scope run** is one feature on its way from plan to wrap-up. It lives on one scope branch, works in
checkouts of its own, and keeps its state in a run root in the repository's main working tree. This page covers the branch
and its worktrees, how a run starts on the current base, and the run lock. It also covers who holds a feature, waiting
on an outside issue, one feature across repositories, and the run state the anchor mirrors. Further sections cover write
access, the guards, the run trace, run root removal, and abandoning a run.

## The scope branch and its worktrees

Each feature gets one **scope branch**, named after its **Scope name**, such as `feat/kb-topic-pages`: the value of
the `**Scope:**` line on its scope anchor.
`/superdev:plan` cuts it and pushes it. The run works in a **scopetree**, a separate checkout of that branch
at `.superdev/scopes/<scope>/scopetree/`, so your own checkout is never switched and a second session can
work in the same repository. On a plan of more than three `behavior` slices, the full tier, each slice also gets its
own **slicetree** under `.superdev/scopes/<scope>/slicetrees/`, and the controller merges each finished
slice into the scope branch. `mechanical` and `docs` slices do not count toward the tier.

**Run kind.** Every run is `fresh` or `resumed`, decided once at its start:

- **`fresh`**: no ledger existed. The run cuts the branch from the base branch. When a branch of that name
  already exists, as a squash-merging host leaves it after its pull request merged, the run tests whether the
  base already holds the branch's content. Contained: it reuses the branch, re-pointed to the base, which
  loses nothing. Not contained: it prints the commits only that branch holds, asks, and prints the remedy
  `git branch -m <branch> <branch>-<date>`. An unattended run blocks instead.
- **`resumed`**: a live ledger exists, the normal case after `/superdev:plan`. The branch holds unmerged work
  by design, so nothing is cut and no containment test runs. The run reads the branch name from its ledger,
  fetches the branch when the checkout lacks it, and recreates the scopetree when it is gone.

**Every worktree is prepared.** Before its first test run, each scopetree and slicetree runs the repository's
prepare command, when `docs/agents/verification.md` names one, such as a dependency install. A failing
preparation stops the run.

**A release tool runs in a separate clone.** A release tool computes or publishes a version, and it fetches or pushes
release branches or tags. semantic-release is one. Worktrees of one repository share their branches, so even a dry run
in a scopetree can move the base branch under your own checkout. That checkout then shows a shipped commit as reversed.
An agent that needs such a check runs it in a separate clone and removes the clone afterwards. Without a clone, it
reports the check as not run. Publishing a release stays yours. A deploy target's recorded command is separate, and
`/superdev:ship` alone runs it.

## Implement starts on the current remote base

Time can pass between `/superdev:plan` and `/superdev:implement`. Another scope can ship, or the code host can
merge pull requests your clone never fetched. So every `/superdev:implement` run, a resumed one included, brings
the remote base into the scope branch before its first slice:

1. It checks that the scopetree holds no uncommitted change and no unfinished merge, and stops otherwise. On a
   plan of three `behavior` slices or fewer, a slice in progress explains the change, so the run skips the base step and
   resumes the slice.
2. It fetches the base branch from the remote `docs/agents/code-management.md` names, with no password prompt
   and a time limit.
3. It fast-forwards your local base branch to the fetched commit, only when no worktree has it checked out.
   This moves a branch pointer and no files.
4. It merges the fetched commit into the scope branch, in the scopetree, and records the fetched commit in the
   ledger.

The run runs no test suite here. The full-suite evidence `/superdev:ship` takes for the head it merges tests the merged base with every slice, and shows a test the base broke ([Tests](https://github.com/Bomret/superdev/wiki/Tests)). A slice that meets such a failure names it and
does not fix it.

**Why the run records the fetched commit.** Review, the doc pass, and run handoff look at this scope's own
commits only, starting from the scope's range base. Your local base branch often stays behind the fetched commit,
because git does not fast-forward a branch a worktree has checked out, and the merged remote commits would then
show as the scope's own work. The range base is the newer of the merge base and the recorded commit.

**Conflicts.** `/superdev:plan`'s glossary, ADR, and invariant changes meet other scopes' edits of the same files.
Most conflicts are additions on both sides, and the run keeps both. An ADR or invariant number this scope added
that the base also took moves to the next free number, and the run updates every reference and reports it. When
the two sides made incompatible decisions, the run aborts the merge, leaves the scopetree clean, and asks you to
resolve it.

**Offline.** No remote, a failed fetch, or a remote without the base branch: the run continues on your local base
branch and records a degraded pass once, which the pull-request body lists.

## The run lock

A scope run marks itself live through `<run-root>/run.lock`. A lock that names no holder counts as live while it is under
an hour old. Its run is then busy. An older lock means the run stopped or crashed, and another session may take it over. Each chain
command refreshes the lock at its own step, and every record `scope.js` writes to the run trace refreshes it too, so a
run that keeps writing records stays live. The refresh creates no lock and changes only its timestamp.

- **`/superdev:status`** shows a busy run in its `running` row and never recommends it. A lock with no holder
  counts there only while the run also has a standing step, one that a command started and has not completed.
- **`/superdev:plan`** stops with `locked` on a busy run another plan session holds. On a run already at
  `planned`, it stops only while a step stands.
- **`/superdev:implement`** asks before it joins a busy run past the `planned` stage.

A lock with no holder whose run writes no trace record for over an hour reads as crashed while it works. A session end
leaves every lock with no holder fresh until an hour after its last refresh. Until then, `/superdev:implement` in a new
session asks before it joins the run. A lock with a holder reads dead as soon as its session ends.

**A lock that names its holder.** `/superdev:brainstorm` and `/superdev:plan` write a **pre-run lock**,
`.superdev/locks/<session>.lock` in your main checkout, from their start to every exit. `/superdev:plan` copies its
holder into `run.lock` when its first capture opens the run. Every chain step that starts through `scope.js step set` names its own session as the holder too, so a long review or doc
pass with no test run stays live while its session is listed. A step's end, a block, or a stage write drops the holder.
A lock with a holder carries the holder's session id,
command, step, and record on lines after its first line, and it is live exactly while `claude agents --json` lists that
session, an idle session waiting on you included, and however old the lock is. Once the session is no longer listed,
the lock reads dead, however young. A listing that fails, cannot be read, or lists no session at all leaves the lock to its timestamp, and a
lock that names no holder reads by its timestamp as above. A plan stopped by a step end or a block gives up its
holder, so it reads by its timestamp too. A lock held by your own session never stops `/superdev:plan` with `locked`.
A session that ends without removing its pre-run lock leaves a file that `/superdev:status` ignores and the next
`/superdev:plan` or `/superdev:brainstorm` removes.

## Who holds a feature

A feature's scope anchor carries its **claim**: the assignees on the anchor name who implements it. The claim
stops two people from building one feature twice.

- **`/superdev:implement`** reads the claim before it creates, adopts, or starts a planned run. On an anchor
  claimed by someone else it stops before it creates anything, names the assignees, and asks whether to take the
  feature over. Under `--unattended` it blocks instead. On an unassigned anchor, or on your yes, it reads the anchor's
  assignees again just before it writes the run's ledger. Someone you have not judged there brings the same question
  back, or the same block. Otherwise it assigns, once the run's ledger stands, the anchor and every open slice beneath
  it to you alone, and names anyone it replaced. An anchor already assigned
  to you is left as it is, and a run of yours past planning reads no claim at all.
- **`/superdev:status`** shows an anchor claimed by someone else in its `claimed` row and never recommends it.

You are the account `.superdev/info.json` names under `issue-tracker.assignee`, or the slice store login's own
account when none is named. `"assignee": "none"` stops superdev from assigning issues, never from checking a
claim: the claim checks then resolve you through the slice store's own call for the logged-in account. A login matches whatever its letter case. Claiming is best-effort: a store that refuses or silently drops
the assignment gets one report, and the run continues. A store document without a `## Claim` section skips the
check, says so once, and names the `/superdev:setup` re-run that adds it. The second read narrows the window in
which two people starting one unassigned feature both claim it, but it cannot close it: no slice store offers a
conditional assignment.

## Waiting on an outside issue

A slice store's native blocker relation can name any issue. When it names an issue outside the feature, such as a
bug to fix first or another feature's issue, superdev calls it an **outside blocker** and waits on it. Add the
relation on the host when work must wait. `/superdev:plan` does not write it.

- **On a slice.** The slice does not start until the outside blocker is satisfied. `/superdev:implement` reads it
  again each time it weighs the slice. When every remaining slice waits, the run stops and names each outside
  blocker by its repository and number, with why it waits.
- **On the scope anchor.** The whole feature waits, beside the anchor's `**Blocked by feature:**` line. On every
  start, before it creates a run root or a branch, `/superdev:implement` names each wait on the anchor and asks
  whether to implement the feature anyway. Your yes starts the run, and each slice still waits on its own outside
  blockers. Under `--unattended` it blocks instead. `/superdev:conduct` asks the same question once for a shared
  anchor, before it starts any repository. `/superdev:status` shows the anchor as `waiting`, or as `blocked` when
  the blocker cannot be read. `/superdev:afk` leaves it out of its set unless the blocker is another anchor in that
  set. Two anchors that block each other natively form a cycle, and `/superdev:afk` leaves both out. On a single-slice
  feature the lone slice is the anchor, so its outside blockers count as anchor waits.
- **When it is satisfied.** The issue is closed for a reason other than abandonment, or the store reports it
  deleted. A pull request named as the blocker satisfies the wait only once it merges. An issue closed as abandoned
  keeps the wait, and so does a blocker superdev cannot read, such as one in a repository your login cannot see.
  To go ahead anyway, remove the relation on the host.

The feature's own anchor named on one of its slices, and one of its slices named on its anchor, never hold work:
superdev ignores each and says so. A store document an earlier `/superdev:setup` wrote keeps ignoring outside
blockers until you run `/superdev:setup` again, which offers the new rule.

## One feature across repositories

A Jira project several repositories share marks each issue with its repository's **Repository component**. One
epic can then carry slices for several repositories: a **shared anchor**. Each repository runs its own scope
against it, from its own checkout, and owns only its own slices and the Definition-of-Done lines they deliver.

- **Planning.** `/superdev:plan` plans every repository whose checkout you name on this machine, each slice under
  its repository's component, and refuses a sibling it cannot use, naming why. A repository elsewhere joins later
  through `/superdev:plan`'s extend, run in that repository: it finds the epic, adds its component, and appends
  its own slices and lines.
- **The Definition of Done.** A line tagged with slices belongs to the repository whose slices it names. A
  `scope` or `docs` line names its repository: `scope (Billing API)`, `docs (Web)`. Each repository carries its
  own `Reachable:` and `Release risk:` lines. A criterion that covers several repositories takes one of
  two forms (ADR 0344). Where each repository can verify its part from its own checkout alone, such as "every suite is
  green", `/superdev:plan` writes one line for each repository the criterion applies to. A repository with no slice
  under the epic gets no line. A sibling repository gets its line only while every slice it holds under the epic is
  still `todo`. Only a run started later is sure to read the new line. Slices the plan drafts count as
  `todo`. The plan names each repository left without a line, so you know it is uncovered.
  A criterion that holds only when the repositories work
  together, such as an end-to-end check, belongs to its **integrating repository**: the one whose slice waits on the
  criterion's slices in every other repository. That criterion stays whole and carries only that repository's slices, so its run
  verifies that the pieces work together. A criterion that mixes both kinds is split into both.
  That wait can be direct or run through a chain. Each link is a blocker within one repository or a **gate**. A gate is
  a blocker on another repository that `/superdev:plan` marks with a kind on the waiting slice. A `base` gate clears once
  the other repository's pull request merged. A `release` gate clears once that repository's deploy target reports a new
  version. `/superdev:conduct` records each cleared gate, and the slice waits until then.
  `/superdev:plan` works the owner out and retags the line, and asks you
  to mark a gate or name the owner only where no single repository waits on all the others. It writes nothing to
  the slice store while any line's owner is unclear, on a new plan, an extend, and a repair alike. `/superdev:implement` keeps only its own lines in the run's
  `dod.md`, and stops on a line whose owner it cannot tell, naming the line and how to fix it on the epic. A line
  tagged with slices of several repositories is fixed by a split or by an integrating repository's tag, as above.
  Ticks never touch another repository's line.
- **Extending the plan.** An extend applies the split test to its new lines. It also applies it to lines whose owner it
  cannot tell and to its own repository's lines, as long as they carry no verdict yet. It splits only a line that passes
  the test, so a joint criterion stays whole. It leaves another repository's existing line with a clear owner as it
  stands, because a live run there may hold a copy of it. The plan names each such open line that needs a split, so you
  can change it yourself.
- **Waiting on a sibling.** A slice may wait on another repository's slice under the same epic. It starts once
  that slice is closed. Where a gate marks the wait, the slice starts once the gate clears instead.
  A run whose every remaining slice waits stops and names each open sibling slice, and each
  outside blocker it waits on (*Waiting on an outside issue* above).
- **Closing.** `/superdev:wrap-up` closes its own repository's slices. It closes the epic only once every slice in
  every repository is closed and every line is settled. Until then it leaves the epic open and names what
  remains, and `/superdev:status` shows the run as waiting on those repositories, or ready for wrap-up.
- **Paths.** A run works in its scopetree, so a relative path to a sibling checkout does not reach it. Name a
  sibling checkout by its absolute path.

A repository with no Repository component sees none of this. Its Definition of Done, tags, and close stay as they
are.

## Run state on the scope anchor

A run keeps its state in a **ledger**, `ledger.md` in the git-ignored run root `.superdev/scopes/<scope>/`. The
scope anchor, the issue that roots the feature, carries a published **snapshot** of that ledger in a `## Run state`
section: the stage, the scope branch, every slice's status, and any degraded pass, unresolved defect, or deferred
finding.

A command that wrote to the ledger publishes the section once, as its last act. The section can thus lag the
ledger while the command runs. `/superdev:implement` publishes twice: right after it sets the stage to `implementing`,
and as its last act. `/superdev:plan` publishes only when it pushed a prototype branch. The section is machine-owned:
keep your own notes outside it.

**The ledger stays in charge.** Every decision reads the local ledger. A publish that fails leaves the run running,
and nothing retries or blocks. A write sends the new body only when every step succeeded and the body is not empty,
so a failed write never blanks the issue description. A run offline stays a run, and the section then stays behind the
ledger until a later publish succeeds.

**Resuming on another machine.** Clone the repository and run `/superdev:implement <anchor reference>`. The run finds no
local ledger and a `## Run state` section whose stage is neither `shipped` nor `closed`, rebuilds the run root from
it, fetches the run-state ref `refs/superdev/<scope>` with the trace and reports, fetches the scope branch, and
re-enters the chain at the snapshot's stage. Slice statuses are reconciled against the branch's history, so a slice
that merged after the last publish is not built twice.

Each slice-store backend states its snapshot in its own `## Run state` section, and its body write in its **Edit an
issue's body** rule, both written by `/superdev:setup`. Jira carries no snapshot, because its description field
cannot hold the section's markup. The Definition-of-Done checklist is ticked on every backend
([Definition of Done and verification](https://github.com/Bomret/superdev/wiki/Definition-of-Done-and-verification)).

## A session that cannot write under the main working tree

Every run root, scopetree, slicetree, design sketch, and staged knowledge-base page lives under the repository's main
working tree. A Claude desktop session isolated in its own git worktree cannot edit files there. So a command makes one
write probe: it writes a small file directly under `.superdev/` and removes it again. A
passed probe leaves no file behind. `/superdev:implement`, `/superdev:plan`, `/superdev:brainstorm`,
`/superdev:document`, and `/superdev:review` probe this way:

- **A scope review** probes at its start.
- **An ad-hoc review** probes before its inline-fix question.
- **`/superdev:document`** probes at its start, on a live run or when the knowledge base is a remote backend. The
  documentation pass that `/superdev:sweep` starts makes no probe.
- **`/superdev:brainstorm`** probes when it picks a branch that writes there: a design sketch, a prototype, or the inline
  off-ramp.
- **`/superdev:implement` and `/superdev:plan`** probe at their start.

A refused probe stops the command before it claims an anchor or comments on the slice store. Some bookkeeping comes
before the probe. `/superdev:plan` and `/superdev:brainstorm` each write a pre-run lock first, and remove it when
the command ends. The lock write also adds a `.superdev/` line to your `.gitignore` where that line is absent. For a
scope review or a live `/superdev:document` run, the run root already holds a baseline file for the after-step check.
The stop quotes the refusal and names the command to run from a session whose working directory is the main working tree.

A command that probes for one branch only drops that branch instead. An ad-hoc review then delivers its whole report
and offers no inline fix. A brainstorm drops the sketch, prototype, or off-ramp with one line, and goes on.

## What the guards check

superdev holds few rules with hooks, because a prompt alone cannot hold them. No hook reads a Bash command into
words (ADR 0334).

- **The merge is one act.** A scope's pull request reaches the base branch only through `scope.js merge`. In the same
  call it checks the consent recorded for the scope: your typed `/superdev:ship`, your yes to the ship question, your
  approval in your own words, carried consent, or afk consent. Without one it refuses and merges nothing. It then runs the merge script your repository's
  `docs/agents/code-management.md` carries in its `## Merge` section, so your merge strategy stays in your document. The
  verb reads that script from the remote's default branch, so a repository that adds the section must land it there
  first. **Carried consent** is a consent you gave before, which still stands because the ship step that started on it
  ended blocked. **Afk consent** comes from typing `/superdev:afk`, which consents to merging the features it lists.
- **The consent hook.** A hook on your answers to `AskUserQuestion` and on the commands you type hands them, as Claude
  Code gave them, to `scope.js consent record`. The verb writes the consent record under the run lock, and only for an
  answer or command the session's transcript shows. The hook writes nothing itself and lets every call through, even
  when it fails.
- **An approval in your own words.** The main loop hands your whole message to `scope.js consent quote`. The verb records
  it only where the session's transcript shows that you typed it, and stores no text of the message in the run's
  trace. One message gives one consent, and a yes the hook recorded counts as that one. `scope.js consent withdraw`
  ends every consent of the run except afk consent (ADR 0345).
- **The after-step check.** The main loop runs `scope.js check baseline` before it dispatches a step agent and `scope.js
  check after` when the agent returns. The check compares your main checkout's HEAD and status, its git configuration and
  hooks, its refs, and its worktree list, and ignores what a live run's own work explains. Each difference becomes one
  `**Degraded:**` bullet the pull request carries, and the chain goes on. A tag added since the baseline is no
  difference. A baseline that is missing, or a git call that fails, reads `not checked`, never clean.
  The check sees a change during the dispatch and cannot tell who made it, so each bullet reads as observed during
  the dispatch. It names every other live Claude Code session whose working directory lies in a worktree of the
  repository at the baseline or at the check, or whose listing row has no working directory, by its name or its id, with that directory or "an unknown directory". Where none was live, the
  bullet says so. Where the session list could not be read at either moment, the bullet names that moment and why.
  The run state publishes each bullet, so the bullet words some values
  ([The command chain](https://github.com/Bomret/superdev/wiki/The-command-chain#text-in-your-slice-store-pull-requests-and-repository)).
  A session name that holds `superdev` reads `another session`. A worktree or a session directory under `.superdev/`
  is described as part of the local run records, a worktree with its branch or its detached HEAD where the check has
  it. The line the check prints in your terminal gives the exact path and session name.
- **Outside edits of a run's ledger, trace, or Definition-of-Done checklist.** No hook refuses them. `scope.js` keeps a digest of `ledger.md`,
  `trace.jsonl`, and `dod.md`, and a verb that writes to the run compares the three first. A file that differs prints one warning on
  stderr, and the verb goes on. A `dod.md` that exists but cannot be read refuses the verb. A write of `dod.md` by `scope.js` itself reseals it and warns of nothing. A trace edited this way counts the run's one doc-pass restart as spent, so deleting
  the claim record grants no second restart.

An agent that calls the code host's merge directly, outside `scope.js merge`, is not stopped, and the after-step check
sees no local ref move for a host-side merge. Branch protection on the code host is the backstop for a merge.

## The run trace

superdev records what a run's `scope.js` calls observed in `<run-root>/trace.jsonl`. Only `scope.js` writes it, never
an agent and never a hook, so a reviewer can trust it as evidence of what ran and in which order, where the progress
log is only the agents' own account.

One JSON object per line. The kinds are:

- **`run` and `start`** from `scope.js test` (`full`, `timing`, `path`, or `selector`). A `run` record holds the
  command, its outcome (`pass`, `fail`, or `unknown`), and the commit it ran at. A `start` record only marks that a run
  began, and holds no command, outcome, or commit. The run judges the tree by its state at its start and its end.
- **`step`** from the step verbs: the chain command a scope has started, blocked, or cleared. The stage names the
  last completed step, so a scope under review reads stage `merged`, step `review`.
- **`docs-restart`** from the doc pass's one review restart claim.
- **`consent`** from the consent hook and the `scope.js` consent and merge verbs: the ship question asked, the answer,
  typed command, or approval in your own words that grants merge consent, a withdrawal, and the start of a merge.
  `scope.js merge` reads it.

File edits, subagent dispatches, and ledger writes other than a step are no trace record. The slice review reads the
trace through the read-only `scope.js trace`, which takes `--slice`, `--kind`, and `--last` and prints the matching
records exactly as recorded. The scope review reads the recorded runs the same way, and a green full-suite record is
reused only where the latest full run at its commit passed on a clean tree. The trace records no review verdict.

Each run has its own trace: a new run under a Scope name whose earlier run is closed moves the old trace aside to
`trace-closed-<stamp>.jsonl`. A trace an older release wrote to `trace.log` is ignored. Run `/superdev:status <scope>
--trace` to print a run's trace as a timeline, with `--slice <id>` for one slice.

## When a run root is removed

The run root holds the ledger, `dod.md`, the trace, and the reports, the post-mortem trail of the run. A `Stop` hook,
`scope-prune`, deletes it only when every condition holds:

- The branch checked out in your main working tree **already holds the scope branch's content**, or the scope branch is
  **gone**.
- The run root has sat untouched for **7 days or more**.
- The ledger's stage reads **`closed`**, which `/superdev:wrap-up` writes. A `shipped` run is never removed.
- No scopetree or slicetree remains under it.

A squash merge makes no commit of the branch an ancestor of the base, so `git branch --merged` never lists a
squash-merged branch. So `scope-prune` compares content. Here the base is the branch your main working tree has checked
out. It holds the scope branch's content when merging that branch would change nothing. When that merge conflicts, the
hook searches the base's history for the branch's changes. A git older than 2.38 cannot compare content, so there
`git branch --merged` decides.

A gone branch counts as merged. Absence is read only from refs the repository already holds, local and remote-tracking
together, so an unfetched repository never prunes on stale information. Before it removes the run root, the hook deletes
the branch the ledger names: the local ref and each remote-tracking ref. It deletes nothing on the code host. When a
delete fails, for example on a checked-out branch, the run root stays.

When the branch is not contained, `scope-prune` writes a `not-contained` file into the run root. The file names the
base commit and the branch commit that the check tested. While both commits stay the same, a later `Stop` skips the
check, so a finished turn does not repeat it. A moved base or a moved branch runs the check again. The file does not
count toward the seven days, and a gone branch still removes the run root.

`/superdev:abandon` removes a run root earlier than this hook does ([Abandoning a run](https://github.com/Bomret/superdev/wiki/Scope-runs#abandoning-a-run)).

In the run-progress report of `/superdev:status`, a `shipped` scope has a row with its stage and no slice counts. A
`closed` scope has no row there. For both scopes, the report still lists records such as degraded passes, deferred findings, and
staged pages. To keep a run root past the seven days, copy
it elsewhere first.

## Abandoning a run

`/superdev:abandon <target>` drops work you no longer want before it ships. The target is a local intent file, an intent record, or a run from `planned` through `submitted`. It starts only when you type it and needs an attended session. A `shipped` or `closed` run, and a run whose pull request merged, goes to `/superdev:wrap-up` instead.

- **The inventory.** The command resolves the target and prints everything it owns locally: the worktrees, the slice and scope branches, the run-state ref, drafts, staged pages, and the run root. Each item that would lose work carries a mark, such as uncommitted changes or commits no other branch holds. A read that fails or times out is marked unknown and never reads as safe.
- **One question.** You confirm the whole inventory once. A branch deletes whether or not the base contains it, so that question is the only guard.
- **The teardown.** For an intent record, the command closes that record as abandoned. For a local intent file, it deletes the file. For a run, it closes the pull request unmerged, then closes this repository's open slices and the scope anchor as abandoned. Each intent record the run was planned from gets a comment, and so does each record the plan absorbed. The command closes neither kind for a run. On a shared anchor, which several repositories' runs use, it closes no anchor: it notes each of this repository's own Definition-of-Done lines as abandoned and leaves the anchor open. It then deletes the items in the inventory. A remote branch that moved since the inventory keeps its commits. A rerun finishes what an earlier run left, because the run root stays while any item remains. A feature whose `Blocked by feature` line names the abandoned anchor stays waiting: the inventory lists it, and it waits until you edit that line.
- **A run in use.** A live run lock makes the command stop: a lock with no holder younger than an hour, or a lock whose holder session is listed by `claude agents --json`, however old (*The run lock* names the rule). A lock held by your own session never stops it, and a lock whose holder is gone no longer does.

Run it from your main checkout, because the teardown removes the run's worktrees.

