`/superdev:status` answers one question: **where does the work stand, and what should I work on next?**
It is read-only. It writes no issue, no label, no comment, and no file.

## Why it exists

The runs already started live in local ledgers: their slice counts, their blocked slices, their stage.
Everything the store holds and no run has picked up lives only in the slice store. `/superdev:status`
prints both in one report: every run's ledger block first, then a survey of the slice store, so you never
have to choose between two commands or run both to get one picture.

Five kinds of item need a human before any command can act on them:

- a plan nobody has **released**: written, but not yet agreed to build,
- an anchor nobody **decomposed**: an epic with no slices under it,
- a **triage record**: the finding `/superdev:review` deferred because fixing it would add a capability
  the Definition of Done never asked for,
- an **intent record**: a ready intent that `/superdev:brainstorm`, `/superdev:sweep`, or
  `/superdev:review-tests` handed off, waiting for `/superdev:plan`,
- an **untriaged item**: an open record you filed yourself, carrying no type label, no test-applicability
  label, no triage signal, and no intent signal, that no `/superdev:plan` interview has reached yet.

Those five are the planning backlog. They accumulate where nobody looks, and the survey half of
`/superdev:status` is the report that shows them.

## What it prints

First, every run's ledger block, exactly as the ledger records it. Then every open **scope anchor**, every
open **intent record**, every **triage record**, every **stranded run root**, and every **untriaged item** the store holds, each in
exactly one bucket, in the order a work session takes them:

| Bucket | What puts an item there, and what it needs |
|---|---|
| `running` | A run a session is working: its run lock names a session that is listed as live, or its ledger names a step and a lock with no holder is under an hour old, whatever its stage. A lock **names its holder** when it carries the session that wrote it; **Scope runs** → *The run lock* states that rule. A record that a live `/superdev:brainstorm` or `/superdev:plan` session works on, before any run root exists (its **pre-run lock**), is `running` too, and so is a live session of either command that names no record. The survey cannot tell which session holds a lock with no holder, so it may be your own. A holder's act reads `live: <command> in session <name>, lock <n>m old`, and ends `this session's own` for your own session. A lock with no holder reads `live: <step>, lock under an hour old — leave it unless that run is this session's own or its session has stopped`. A run whose anchor is not filed yet shows its scope name where the anchor reference would stand. |
| `deploy resume` | A run root at stage `shipped` whose deploy posture is `auto` and whose deploy record leaves a listed target undeployed. An `auto` deploy stopped midway. Run `/superdev:ship <scope>`. |
| `blocked` | A blocked signal, an anchor with no `**Scope:**` line, a Scope name that fails the slug rule, a type label that disagrees with the Scope line, a slice with no parent anchor, two open anchors whose Scope names share a slug, an unreadable Definition of Done, an unreadable run-state snapshot, a `Blocked by feature` line whose blocker cannot be read or is no scope anchor, or a finished (`closed`) run on an anchor that is still open. A human, now. The row names what is wrong and the fix, such as adding the Scope line. For a blocker, the row names it and the read that failed. For a finished run, close the anchor. |
| `stranded` | A run root whose stage is short of `shipped` and matches no open anchor. A human, now: resume the run if its anchor still exists, otherwise delete the branch, scopetree, and run root. |
| `awaiting merge` | A run root at stage `submitted` whose pull request is open on the host. The operator merges on the host, then runs `/superdev:ship <scope>`. |
| `merge unrecorded` | A run root at stage `submitted` whose pull request was merged by hand. Run `/superdev:ship <scope>` to record the merge. |
| `awaiting repair` | A merged scope with a criterion observed false, while an open repair anchor's `**Repairs:**` line names it. Run `/superdev:plan`'s repair choice, or `/superdev:verify-ship <scope>` again for a transient observation. |
| `needs repair` | The same, while no open repair anchor names it. Run `/superdev:plan`'s repair choice, or `/superdev:verify-ship <scope>` again for a transient observation. |
| `awaiting verification` | A merged scope with a Definition-of-Done criterion neither ticked nor accepted, or a `manual` deploy target not yet recorded as deployed. Run `/superdev:verify-ship <scope>`. |
| `awaiting wrap-up` | A merged scope with every criterion settled and every target deployed. Run `/superdev:wrap-up <scope>`. |
| `in flight` | A run whose ledger stage has not reached the next chain command. Run that command. |
| `elsewhere` | An open anchor with no run root in this checkout whose run-state snapshot reads a stage past `planned` and short of `shipped`: a run on another machine. The row names the stage and step. Finish the run on the machine that holds it, or, when none does, run `/superdev:implement <anchor reference>`, which adopts it. |
| `claimed` | An open anchor with no run, or a run root at `planned`, assigned only to people other than you. The row names them. It is theirs; `/superdev:implement` asks before taking it over. |
| `waiting` | A feature that depends on another feature whose anchor is not yet closed, or was closed as abandoned. The other feature. For an abandoned one, the row says so: edit the `Blocked by feature` line. |
| `absorbed` | A triage record that an open anchor's `Absorbs` line names. The row names that anchor. The act is that anchor's own next step. |
| `likely resolved` | A triage record a closed scope anchor's body names, and no open anchor absorbs. The row names every such closed anchor. Check that anchor, and close the record if the fix holds. |
| `needs planning` | A triage record no open anchor absorbs and no closed anchor names, or an anchor with no slices. Run `/superdev:plan`. |
| `intent` | An open intent record. Run `/superdev:plan`, which offers it. |
| `unreleased` | A plan nobody released. A release decision. |
| `legacy` | An open feature planned under a per-feature label, before anchors carried a type label and a Scope line. Add the type label, such as `type:feat`, and the line `**Scope:** <old label>` to its anchor by hand, or abandon it and plan it again. |
| `ready` | A released plan with no run. Run `/superdev:implement <anchor reference>`, such as `/superdev:implement #12`. |
| `untriaged` | An open record superdev never wrote. Read it, then a human decides. |

A **running** row exists because a stage does not move while a command runs. A scope under review still
reads `merged`, a scope being shipped still reads `submitted`, and a plan whose anchor is not filed yet
matches no anchor at all. The survey therefore reads each run's liveness, not its stage alone. A live run is
never a `stranded` row, even when it matches no anchor, and it counts as backlog: a store with no other
item but one running run root or live session does not print the empty-backlog line. A run that
stopped or crashed keeps its step but lets its lock go stale, or loses its listed session, and then it takes its
ordinary bucket again, so it stays visible as work to resume.

An **absorbed** record is a triage record that a planned scope already covers. The scope's anchor carries an
`Absorbs` line naming the record, so planning it again would duplicate work. The survey reads every open
anchor's `Absorbs` line once and shows each named record in the `absorbed` bucket, never also under `needs
planning`. When two open anchors name one record, the row names both. The record returns to `needs
planning` once its absorbing anchor closes, so a record the scope did not settle is never lost from the
planning queue, unless a closed anchor names it elsewhere in its body. A store document that describes no `Absorbs` line absorbs nothing, and the survey groups
every record as before with no gap line.

A **likely resolved** record is a triage record a finished scope probably fixed. A closed scope anchor's
body names it, so the survey shows it as a check to make, not as work to plan. A closed anchor's run-state
section does not count, because its deferred and unresolved lines name records the run left open. Neither
does the closed anchor's own `Absorbs` line, because `/superdev:wrap-up` already decided whether to close
those records. A reference matches only whole: a body naming `#1059` does not name `#105`. A closed anchor
that names a record it did not fix, for example as a non-goal, still moves it here, and the check costs one
read. When the store returns no body with a closed anchor, the survey reads it with the store's own read
call, and a closed anchor it cannot read is named in one line above the table.

An **elsewhere** row is a run this checkout has no run root for, seen through the run-state snapshot on its
anchor. The survey cannot tell whether that run is live, so it never recommends taking it over. An anchor
with a run root in this checkout routes by its ledger, whatever its snapshot says. A `planned` or `shipped`
snapshot, an anchor with no run-state section, and a store that carries no snapshot route as an anchor with
no run root always has. A snapshot whose markers are broken, or whose stage or step the ledger does not
know, is a `blocked` row naming what could not be read.

A **claimed** row is a feature someone else holds: its anchor carries assignees, and you are none of them
(**Scope runs** → *Who holds a feature*). The survey reads the assignees of each open anchor from the store. Where the store's anchor listing carries them, it
reads that listing. Where the listing carries none, as with Forgejo, it makes one read per open anchor. A
`running`, `elsewhere`, or `blocked` anchor keeps that row whoever holds it, and an unassigned anchor, or one
assigned to you, routes as before. A triage record a claimed anchor absorbs names the claim instead of
`/superdev:implement`. A store document without a `## Claim` section, or an identity the survey cannot resolve,
prints one line above the table and no `claimed` row.

A **stranded run root** is a run that started and was abandoned before it shipped. A run root at stage
`shipped` sits in one of the two `awaiting` rows until `/superdev:wrap-up` closes it. It sits in
`deploy resume` instead when an `auto` deploy stopped midway. A run root at stage `closed` gets no row when no open anchor matches it.
That is the ordinary end state a finished run sits in until it is reaped, not a mismatch to report. When
its anchor is still open, the row is `blocked`, with the act to close the anchor: run init adopts no
finished run, so `/superdev:implement` would start the feature again.

An **untriaged item** is an open store record superdev never wrote. It has no type label, no test-applicability label, and no triage
signal, because a human filed it and nobody has planned it yet. It always ranks last, because it is the
furthest thing from finished. A store with real reporters can hold more of them than the rest of the table
combined, so the bucket alone is capped at 5, oldest first. Above the cap, one line above the table names
the total and how many are shown. At or below it, the rows print with no such line. Age orders and selects
them, and this bucket is the only one that shows one.

An untriaged item's title comes from outside the tooling. Anyone with store access can file one, so the
survey prints a title and treats it as data.

Each row names the concrete next act: a copy-pasteable superdev command, or the human act in a few
words. A scope that already has a run is **one row** carrying its stage. Its individual slices are in its
ledger block above the table.

The last line is one recommended move, and the rule behind it is **finishing beats starting**. A merged
scope one command from closed outranks both an in-flight scope and a ready plan. An in-flight scope
outranks a ready plan, which outranks a fresh one. A stranded run holds a branch, a worktree, and a lock,
and drifts further from the base every day. A `blocked` row outranks all of it, because nothing else moves
until somebody clears it. A `likely resolved` row ranks behind a ready plan and just ahead of
`needs planning`: closing a fixed record is finishing work. An `absorbed` row is never the recommended move: the absorbing anchor's own row
is. A `running` row is never the recommended move either, because a second session on the same scope
collides with the first. An `elsewhere` row is never the recommended move, because the run may be live on
another machine. A `claimed` row is never the recommended move, because the feature is someone else's. A table with no row that can be the move ends with one line saying so, and why.

## When the store does not answer

The ledger blocks print before the survey reads the store. A slice store that is not configured gets one
line naming `/superdev:setup`. A listing that fails, even one of several, gets one line naming what failed.
Neither prints a table or a move, because an empty or partial table would read as a clear backlog. A
broken ledger read gets one line too, and the survey still runs.

## How it stays backend-agnostic

The command names no store's own query. It resolves every fact through the `docs/agents/issue-tracker.md`
your repo is configured with:

- its `## Scope anchor` section for the candidates,
- its `## Triage record` section for the records,
- its `## Intent record` section for the intent records,
- its `## Untriaged item` section for the untriaged items,
- its `## Release` section for the release signal,
- its **Read an anchor's Absorbs line** call for the records a scope absorbs.

Configure a different slice store and the survey works there with no change to the command. A store
document with no `## Untriaged item` section is a configuration gap and not an empty set. The survey names
the gap above the table and does not guess at a query.

It reads each in-flight scope's stage from the same ledger the ledger blocks print, so the block and the row
report the same stage for a scope. For an open anchor with no run root in this checkout, it reads the stage
from the anchor's run-state snapshot instead.

Run roots are a filesystem fact and not a backend one. The survey lists them once, up front, from the main
checkout. That is the same location whether you run it from the repo root or from inside a scope worktree.
It matches each one to an anchor by scope slug.

## Where it sits

Outside the implement chain. No command prints it as a next step, and running it changes nothing you
would have to undo. Run it whenever you have lost the thread. `/superdev:status <scope> --trace` prints one
run's trace as a timeline instead, and reads no slice store.

## What it is not

It is not a control command: acting on a row is another command or a human decision. When a row is ambiguous, the survey shows the row with what it saw, because a wrong row costs you a
glance. Running `/superdev:implement` on an anchor gets you that command's own checks.

