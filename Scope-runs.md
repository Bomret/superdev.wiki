A **scope run** is one feature on its way from plan to wrap-up. It lives on one scope branch, works in
checkouts of its own, and keeps its state in a run root beside your checkout. This page covers the branch
and its worktrees, how a run starts on the current base, the run lock, who holds a feature, one feature across
repositories, the run state the anchor mirrors, the guards, the run trace, and when a run root is removed.

## The scope branch and its worktrees

Each feature gets one **scope branch**, named after its feature label, such as `feat/kb-topic-pages`.
`/superdev:plan` cuts it and pushes it. The run works in a **scopetree**, a separate checkout of that branch
at `.superdev/scopes/<scope>/scopetree/`, so your own checkout is never switched and a second session can
work in the same repository. On a plan of more than three slices, the full tier, each slice also gets its
own **slicetree** under `.superdev/scopes/<scope>/slicetrees/`, and the controller merges each finished
slice into the scope branch.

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

## Implement starts on the current remote base

Time can pass between `/superdev:plan` and `/superdev:implement`. Another scope can ship, or the code host can
merge pull requests your clone never fetched. So every `/superdev:implement` run, a resumed one included, brings
the remote base into the scope branch before its first slice:

1. It checks that the scopetree holds no uncommitted change and no unfinished merge, and stops otherwise. On a
   plan of three slices or fewer, a slice in progress explains the change, so the run skips the base step and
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

A scope run marks itself live through `<run-root>/run.lock`. A lock that names no holder under an hour old means a
session is working on the run. An older lock means the run stopped or crashed, and another session may take it over. Each chain
command refreshes the lock at its own step, and every line written to the run trace refreshes it too, so a run
that keeps working stays live however long it runs. The refresh creates no lock and changes only its timestamp.

- **`/superdev:status`** shows a busy run in its `running` row and never recommends it.
- **`/superdev:plan`** stops with `locked` on a busy run another plan session holds.
- **`/superdev:implement`** asks before it joins a busy run past the `planned` stage.

A run that writes no trace line for over an hour reads as crashed while it works. For a lock with no holder, a session
end leaves the lock fresh for an hour, so `/superdev:implement` in a new session asks before it joins the run until that
hour has passed. A lock with a holder reads dead as soon as its session ends.

**A lock that names its holder.** `/superdev:brainstorm` and `/superdev:plan` write a **pre-run lock**,
`.superdev/locks/<session>.lock` in your main checkout, from their start to every exit. `/superdev:plan` copies its
holder into `run.lock` when its first capture opens the run. A lock with a holder carries the holder's session id,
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
  own `Reachable:` and `Release risk:` lines. A criterion that spans repositories, such as an end-to-end check,
  belongs to its **integrating repository**: the one whose slice waits, over its own repository's blockers and
  gates, on the criterion's slices in every other repository. The criterion stays whole and carries only that repository's slices, so its run
  verifies that the pieces work together. `/superdev:plan` works the owner out and retags the line, and asks you
  to mark a gate or name the owner only where no single repository waits on all the others. It writes nothing to
  the slice store while any line's owner is unclear, on a new plan, an extend, and a repair alike. `/superdev:implement` keeps only its own lines in the run's
  `dod.md`, and stops on a line whose owner it cannot tell, naming the line and how to fix it on the epic.
  Ticks never touch another repository's line.
- **Waiting on a sibling.** A slice may wait on another repository's slice under the same epic. It starts once
  that slice is closed. A run whose every remaining slice waits stops and names each open sibling slice.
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
finding. The section is rewritten after each ledger write it shows, so it is never more than one write behind. It is
machine-owned: keep your own notes outside it.

**The ledger stays in charge.** Every decision reads the local ledger. A publish that fails leaves the run running,
and nothing retries or blocks. A write sends the new body only when every step succeeded and the body is not empty,
so a failed write never blanks the issue description. A run offline stays a run, and the snapshot can lag by one
stage.

**Resuming on another machine.** Clone the repository and run `/superdev:implement <feature-label>`. The run finds no
local ledger and a `## Run state` section whose stage is neither `shipped` nor `closed`, rebuilds the run root from
it, fetches the run-state ref `refs/superdev/<scope>` with the trace and reports, fetches the scope branch, and
re-enters the chain at the snapshot's stage. Slice statuses are reconciled against the branch's history, so a slice
that merged after the last publish is not built twice.

Each slice-store backend states its snapshot in its own `## Run state` section, and its body write in its **Edit an
issue's body** rule, both written by `/superdev:setup`. Jira carries no snapshot, because its description field
cannot hold the section's markup. The Definition-of-Done checklist is ticked on every backend
([Definition of Done and verification](https://github.com/Bomret/superdev/wiki/Definition-of-Done-and-verification)).

## What the guards check

superdev holds a few rules with hooks, because a prompt alone cannot hold them. No hook reads a Bash command into
words (ADR 0227).

- **merge-guard.** A subagent cannot integrate. It denies a subagent's Bash line that holds `git`, `gh`, `tea`, or
  `scope.js` followed later by `push`, `merge`, `rebase`, or `pull` as a word, or `m` after `tea`. A word joined by a
  hyphen is no verb, so `dod-merge` passes. The controller's calls pass. A denial names the rule and the heredoc
  form a commit message passes in. A denial also names the case where a verb word is a segment of a path or ref,
  such as `git add src/push/notify.ts`. The rewrite names the file through a parent directory whose path holds no
  verb segment, or leaves the command to the controller. Some ordinary commands are denied too, such as a `grep` for `"git push"`: a
  subagent rewrites them, and the controller runs what is needed.
- **tree-guard.** A dispatched implementer cannot write with Edit, Write, or NotebookEdit into a checkout of a
  repository that holds a run, outside that repository's `.superdev/`, nor into its git directory, a linked
  worktree's or a submodule's included. The guard judges where the bytes would land, so a relative path, a `..`
  segment, a symbolic link, and a different letter case all count as the place they lead to. A write into a
  slicetree, into the run's own files, into a repository with no run, or by any agent other than an implementer
  passes. The guard knows the implementer by its agent type: `implementer` after a `superdev:`, `superdev_`, or
  `superdev-` prefix, because Claude Code reports a plugin agent's type with its plugin's prefix. An agent of your
  own named `implementer`, and another plugin's `implementer`, pass. A call the guard cannot judge passes too.
- **spawn-guard.** A dispatched superdev agent may spawn child agents of its own. The guard refuses a spawn of
  any type but `Explore`, `Plan`, or the agent's own type written with its `superdev:` prefix, such as
  `superdev:implementer`, and any spawn that sets `isolation`, because a child works in its parent's checkout. The
  agent's own name written bare can name an agent of yours, so the guard refuses it. The agent does the work itself or reports it blocked. The controller's calls and
  another plugin's agents pass. A child's own dispatch, resume, or stop writes no line to the run trace, so it opens
  and closes no slice window.
- **The shell-write note.** A Bash call in a run's scopetree or slicetree that leaves a file changed, and no
  Edit, Write, or NotebookEdit made the change, draws a note right after the call. The note names each such file,
  quoted, at most ten and then a count of the rest, and says that file edits go through Edit and Write, that a git
  command, a formatter, or a generator is fine, and that a call which wrote none of them can ignore the note. The
  hook compares the tree with the snapshot it kept after the previous Bash call there, so the first call in a tree only
  sets the baseline. A call that moved HEAD, such as a commit or a checkout, and a call that only stages or unstages
  draw no note. It denies nothing, reads no command word, and gives no note when it cannot read the tree in time.
  The hook reads at most 32 MiB of one file and 256 MiB of file content per call. A file past either limit, or a
  file it cannot read, is never named for a change to its content, and is named once a Bash call deletes it
  (ADR 0298).
  A file whose name is not valid UTF-8, which some Linux file systems allow, is never named: not when its content
  changes, not when it is renamed, and not when it is deleted. Every other file in that tree is still named
  (INV-0214).
  It keeps each tree's snapshot in the run root's `tree-snapshots/`, which the run state never carries
  (ADR 0297).
- **Outside edits of a run's ledger or trace.** No hook refuses them. `scope.js` keeps a digest of `ledger.md` and
  `trace.log`, and a verb that writes to the run compares both first. A file that differs prints one warning on
  stderr, appends a `tamper` line to the trace, and the verb goes on.
- **Untraced writes and full-suite runs.** A path a slice's commits change with no `edit` line in the trace is an
  untraced write, which `scope.js untraced` lists and the review grades. An implementer's full-suite run is a review
  finding.

The guards cover what a model normally writes. A command built at run time, such as `G=git; $G push`, passes, and a
shell write such as `sed -i` reaches no file-tool guard: the shell-write note names it after the call, and the
review grades it as an untraced write. Isolating a subagent is the platform's job, and branch
protection on the code host is the backstop for a merge.

## The run trace

superdev records what happened during a run in `<run-root>/trace.log`. Hooks and `scope.js` write it, never an agent,
so a reviewer can trust it as evidence of the order in which work happened, where the progress log is only the
agents' own account. A test-first slice should show a failing test before the implementation that makes it pass,
and only a record from outside the agent can show that order.

One line per event, each naming its slice, or `scope`, and its agent:

- **File edits** from the Edit, Write, and NotebookEdit tools, each classed as a test or an implementation by
  `## Test paths` in `docs/agents/verification.md`, or by the defaults: `tests/`, `test/`, `__tests__/`, and `spec/`
  directories, `*.test.*`, `*.spec.*`, `*_test.*`, and `test_*.py`, among others. A write a shell command makes is no
  edit line.
- **Test runs** through `scope.js test` (`full`, `focused`, `whole`, `path`, or `-- <command>`), with the command's
  own exit status and the commit.
- **Fail-to-pass outcomes** from `scope.js fail-to-pass`, which count as no test run.
- **Subagent dispatches** and their ends, each named: `completed`, `failed`, `denied`, `stopped`, `unknown`, or
  `session-end`. A `SendMessage` that resumes a finished subagent writes a `dispatch-resume` line.
- **Ledger writes** by `scope.js`, among them the **step**: the chain command a scope has started and not completed.
  The stage names the last completed step, so a scope under review reads stage `merged`, step `review`.

The slice review reads the trace through read-only `scope.js` verbs, so no reviewer filters it by hand.
`scope.js windows --slice <id>` lists each run of an implementer dispatch as a **window**, bounded by the trace's own
line order. `scope.js trace` takes `--slice`, `--kind`, `--window`, and `--last` and prints only the lines a check
needs, each exactly as recorded. A Missing RED step, a `pass-to-pass` outcome, and a change with no fail-to-pass
outcome are Important findings. `scope.js fail-to-pass-check` grades a change from the trace and its commits, so a
write a shell command made counts as a change too. On the full tier, the scope review
checks that every merged slice had a slice review that ended after its last implementation. A green full-suite record
is reused only where the latest run at that commit passed. The trace records no review verdict.

Each run has its own trace: a new run under a label whose earlier run is closed moves the old trace aside to
`trace-closed-<date>.log`. Run `/superdev:status <scope> --trace` to print a run's trace as a timeline, with
`--slice <id>` for one slice.

## When a run root is removed

The run root holds the ledger, `dod.md`, the trace, and the reports, the post-mortem trail of the run. A `Stop` hook,
`scope-prune`, deletes it only when every condition holds:

- The scope branch is **merged into the current branch, or gone**.
- The run root has sat untouched for **7 days or more**.
- The ledger's stage reads **`closed`**, which `/superdev:wrap-up` writes. A `shipped` run is never removed.
- No scopetree or slicetree remains under it.

A squash merge makes no commit of the branch an ancestor of the base, so `git branch --merged` never lists a
squash-merged branch. A host that squash-merges usually deletes the branch, and that deletion is the merge's only
local trace, so a gone branch counts as merged. Absence is read only from refs the repository already holds, local
and remote-tracking together, so an unfetched repository never prunes on stale information.

When the branch is not contained, `scope-prune` writes a `not-contained` file into the run root. The file names the
base commit and the branch commit that the check tested. While both commits stay the same, a later `Stop` skips the
check, so a finished turn does not repeat it. A moved base or a moved branch runs the check again. The file does not
count toward the seven days, and a gone branch still removes the run root.

`/superdev:abandon` removes a run root earlier than this hook does ([Abandoning a run](https://github.com/Bomret/superdev/wiki/Scope-runs#abandoning-a-run)).

`/superdev:status` collapses a `shipped` or `closed` scope to one line. To keep a run root past the seven days, copy
it elsewhere first.

## Abandoning a run

`/superdev:abandon <target>` drops work you no longer want before it ships. The target is a local intent file, an intent record, or a run from `planned` through `submitted`. It starts only when you type it and needs an attended session. A `shipped` or `closed` run, and a run whose pull request merged, goes to `/superdev:wrap-up` instead.

- **The inventory.** The command resolves the target and prints everything it owns locally: the worktrees, the slice and scope branches, the run-state ref, drafts, staged pages, and the run root. Each item that would lose work carries a mark, such as uncommitted changes or commits no other branch holds. A read that fails or times out is marked unknown and never reads as safe.
- **One question.** You confirm the whole inventory once. A branch deletes whether or not the base contains it, so that question is the only guard.
- **The teardown.** The command closes the pull request unmerged, closes this repository's open slices and any intent record as abandoned, then closes the scope anchor too. On a shared anchor, which several repositories' runs use, it closes no anchor: it notes each of this repository's own Definition-of-Done lines as abandoned and leaves the anchor open. It then deletes the items in the inventory. A remote branch that moved since the inventory keeps its commits. A rerun finishes what an earlier run left, because the run root stays while any item remains. A feature whose `Blocked by feature` line names the abandoned anchor stays waiting: the inventory lists it, and it waits until you edit that line.
- **A run in use.** A live run lock makes the command stop: a lock with no holder younger than an hour, or a lock whose holder session is listed by `claude agents --json`, however old (*The run lock* names the rule). A lock held by your own session never stops it, and a lock whose holder is gone no longer does.

Run it from your main checkout, because the teardown removes the run's worktrees.
