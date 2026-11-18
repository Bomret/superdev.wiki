
This guide covers the tail of a superdev run: from a reviewed and documented scope branch to a closed
scope anchor. Four commands take it there. `/superdev:submit-pr` opens the pull request and ends the
automated chain. `/superdev:ship` merges the pull request. `/superdev:verify-ship` settles the criteria
that only a deployed system can show. `/superdev:wrap-up` closes the anchor and takes the run down.

Of the four tail commands, only `/superdev:submit-pr` accepts `--unattended`, and `/superdev:ship` refuses it. Each of the other three
starts only when you typed the command, asked for it, or agreed to an offer. `/superdev:wrap-up` also starts
when `/superdev:verify-ship` settles every criterion. No unattended run performs any
of the three. **The command chain** covers the offer.
**Guide: Deploy after the merge** covers what `/superdev:ship` does after the merge.

## The stages

Each command reads the ledger's `**Stage:**` line before it acts, and writes it when it finishes:

1. `/superdev:submit-pr` opens the pull request. The stage becomes `submitted`.
2. `/superdev:ship` merges it and applies the deploy posture. The stage becomes `shipped`.
3. `/superdev:verify-ship` settles the open criteria. The stage stays `shipped`.
4. `/superdev:wrap-up` closes the anchor and removes the run's scaffolding. The stage becomes `closed`.

A feature that depends on another waits until the other feature's anchor is closed. A merged feature
whose anchor is still open satisfies no dependency.

## Open the pull request

Run `/superdev:submit-pr [<scope>]` once `/superdev:review` and `/superdev:document` have run. With no
scope given, it picks from every run whose stage is neither `shipped` nor `closed`.

It gates on the stage first. A stage of `documented` proceeds silently. An earlier stage, or
`documented-unreviewed`, names the command that has not run and asks once whether to submit anyway. A
scope already at `submitted` prints its existing pull request and opens no second one. A standing
unresolved defect gets the same ask-once treatment. With `--unattended`, a missing step or a standing
defect is a refusal. **Review** covers what such a defect is.

When `docs/agents/verification.md` configures a whole-repo command, submit-pr runs it once over the
scope branch's tip, or reuses a green record the tip still earns. A red result opens no pull request:
the run records an unresolved defect and points you to `/superdev:review <scope>`.

It then pushes the scope branch and opens the pull request at the posture `docs/agents/code-management.md`
configures. The body carries the Definition of Done and the slice list, plus a fixed heading for each
record the run left: `## Whole-repo run`, `## Degraded passes`, `## Unresolved defects`,
`## Deferred to a plan`, and `## Post-merge checklist`. The last one lists every criterion at the
verification ceiling as a checkbox. The pull request's number lands in the ledger the moment it opens.

The run stays standing: the scope checkout, the slice checkouts, the run lock, and the open anchor all
remain. It asks whether to start `/superdev:ship <scope>` now, and prints the command when you decline.
The pull request is not reviewed yet at that point: a yes merges it now, exactly as typing the command
does, so review it first and answer then. You can still fix a submitted scope:
`/superdev:review <scope>` re-runs the review and records a fresh suite result for the tip you land.

## Merge the pull request

Run `/superdev:ship [<scope>]` once a person has reviewed the pull request. Calling it is the consent to
merge. It refuses, naming the reason, when one of these holds:

- The stage is short of `submitted`.
- No pull request is found. The `push-only` posture opens none, or someone closed the pull request by
  hand without merging.
- The scope branch's tip carries no green full-suite result to reuse. A green result survives the
  documentation step's Markdown-only commits when the focused run at the tip passed
  (**Tests**). In a repository that declares a complete selector
  (**Guide: scope the test runs**), ship first runs the focused command over every path changed since the
  green record, with no extra question. A pass merges with no full run, and ship's report states it. A fail
  records the suite red at the tip and points you to `/superdev:review <scope>`. With a whole-repo command
  configured, the green record must be a whole-repo one for the focused run to cover the tip. Ship runs that
  command itself when the tip earns no green record and the focused run does not cover it, and a red result
  refuses. The focused run needs a record at an earlier commit than the tip, so a record at the tip itself
  gives it nothing to cover.
- An unresolved defect stands and you decline to merge with it standing.
- The anchor lists a deploy target that `docs/agents/deployment.md`'s targets table lacks.
- The pull request is a draft and `docs/agents/code-management.md` states no **Mark ready** call. The refusal
  points you to `/superdev:setup`, whose re-run offers the call.

The code-host seeds open pull requests as drafts, and a host refuses to merge a draft. Calling ship is your
consent to merge, so ship marks a draft pull request ready through the document's **Mark ready** call
(`gh pr ready` on GitHub, `tea pr edit --ready` on Forgejo) and then merges, with no second instruction. A
Mark ready call that fails merges nothing, and ship reports whether the pull request is still a draft.

When base has moved since the last green result, ship merges base into the scope branch. It tries the
same focused run over the merged tip first, and runs the full suite once only when that run does not cover it.
A failing focused run is the red result, and ship runs no rerun for it. A conflict or a red result merges nothing, and you resolve it through
`/superdev:review <scope>`.

Ship pushes the tip to the pull request only when the tip carries a green record, or the same focused run covers it, so an untested tip never
reaches the host. A non-fast-forward rejection means someone else pushed to the pull request, and ship
refuses. Before the merge, it prints the pull request, its head, the base, and the suite result or the focused-run outcome. It then
squash-merges through the host, pinned to the local tested tip. The host still decides approvals and
branch protection, and ship never forces past them.

After the merge, the stage becomes `shipped`, and ship applies the deploy posture. Ship closes no anchor
and removes no checkout, worktree, or lock. It then picks the next command: `/superdev:verify-ship <scope>`
while a criterion is left to verify, and `/superdev:wrap-up <scope>` when nothing is.

### Continue from ship

Ship offers the next command its `### Next` block prints at every route and every refusal that block allows,
as every chain command does: `/superdev:verify-ship` while a criterion is left to verify, `/superdev:wrap-up`
when none is, `/superdev:plan` when a criterion needs a repair, and the command a refusal names. No skill adds an
offer condition of its own (ADR 0223). A block that carries a `Blocked:` line, or a `First:` line naming a step
only you can take, such as a deploy you have not confirmed, makes no offer.

- **In the Claude desktop app**, the offer is a New task card. **Start** runs the command in a new session with a
  fresh context, and **Do it here** runs it in this conversation.
- **In the terminal**, ship asks one question. **Stop** prints the command, and **Start** runs it now.

A started command runs exactly as if you had typed it: each refusal and each question it has still reaches you.
A started verify-ship starts wrap-up itself once every criterion is settled (**Settle the open criteria**
below). When staged knowledge-base pages wait, the message names them, and the `### Next` block carries
`/superdev:publish-kb <scope>` on its `Or:` line, as an alternative the offer does not start.

## Settle the open criteria

Run `/superdev:verify-ship [<scope>]` after the deploy. It refuses below `shipped`. Under `auto`, a target
not recorded `deployed` sends you back to `/superdev:ship`. Under `manual`, a target recorded `pending`
gets one question: did you deploy it?

It then takes every Definition of Done line that is neither ticked nor `accepted:`. At this stage those
are the `ceiling:` lines and its own earlier `not met:` lines. It observes each one read-only, through
the read-only reach `docs/agents/deployment.md` records for a target. An HTTP GET or a status command
is such a read. It never runs a deploy target's command.

- Observed true: the line is ticked with the evidence as its note.
- Observed false: the line stays unticked with a `not met:` note naming what was seen.
- Cannot observe: you are asked. Answer *verified*, *false*, *accept as unverifiable* with a reason, or
  *later*.

Each verdict is written to `dod.md` and to the anchor before the next line is observed. The command is
safe to run again.

Once every line is settled, it prints its summary and starts `/superdev:wrap-up <scope>` in the same turn,
with no question. Starting verify-ship is the consent to close a scope whose criteria all hold, and wrap-up
keeps every check and every question it has when you type it. Wrap-up's last message ends the run: it names
the staged knowledge-base pages and offers the next command. Verify-ship starts no wrap-up in these cases:

- A line waits on a hand-sync of the anchor's criterion text. Verify-ship names the line and prints
  `/superdev:wrap-up <scope>` as the command to run after the hand-sync.
- Verify-ship could not read the anchor's criteria. It prints `/superdev:wrap-up <scope>` and offers it.
- The start of wrap-up is refused or fails. Verify-ship prints `/superdev:wrap-up <scope>` and offers it.
- A line is still open. Verification can take several passes, so verify-ship prints its next command
  instead.

## Close the scope

Run `/superdev:wrap-up [<scope>]` once the criteria are settled. It collects every reason that holds and
refuses with all of them when any of these is true:

- The pull request is not merged.
- A Definition of Done line is neither ticked nor `accepted:`. The note's verdict decides, never the box.
  Wrap-up never accepts a criterion itself, and names `/superdev:verify-ship <scope>` for the line.
- The anchor's checklist disagrees with `dod.md`.
- A listed deploy target is not recorded `deployed`.
- A scope checkout or slice checkout holds a file under its own `.superdev/kb-pending/`. Removing the
  checkout would delete the file, so wrap-up names it and the directory to move it into.

For each unresolved defect still standing, it asks once: close with it standing, or keep the scope open.
It then closes every open slice record, then the absorbed triage records, then the anchor. Each slice and anchor
close first removes the status labels the issue carries (`ready`, `in-progress`, `in-review`, `blocked`, or Jira's ready
label), so a closed issue keeps its feature label, `epic`, test-applicability label, and `released`, and no
status label. A label that fails to come off is reported, naming the issue, and the issue still closes. A
store document set up before this rule closes without removing labels; `/superdev:setup` offers the rule as a
seed gap. A failed store
call stops the command with nothing else changed, and running it again retries. A failed call on an
absorbed record is the exception: wrap-up reports it, continues, and a rerun retries it.

### Absorbed triage records

A scope anchor can carry an `Absorbs` line that names triage records the scope takes over. Wrap-up closes
those records with the anchor, so they do not wait in the backlog after the work shipped. For each named
record, it finds the Definition of Done criterion whose text carries `(triage <reference>)`, the form
`/superdev:plan` writes. It reads that criterion's verdict from `dod.md`, never from the box.

- `met:` closes the record with a comment naming the merge commit and the scope anchor.
- `accepted:` asks once per record: close it, or keep it open. A close carries the same comment. A keep
  comments on the record with the scope anchor and leaves it open.
- A record that no criterion cites stays open, and wrap-up reports it by name.

Wrap-up asks again about a kept record on a rerun, because the store offers no read of a record's comments.
A store document that describes no `Absorbs` line has nothing to close, and the anchor closes as usual.

After a successful close it removes the scope checkout, the slice checkouts, any leftover slice branch,
and the run lock. It keeps the rest of the run root as the paper trail, and it keeps
`.superdev/kb-pending/<scope>/`. It never deletes the scope branch: the `scope-prune` hook removes that
branch with the run root later. The stage becomes `closed`. When staged knowledge-base pages wait, the
command it prints is `/superdev:publish-kb <scope>`, and an attended run asks whether to start it.

## If you merged by hand

Run `/superdev:ship <scope>` anyway. It reads the pull request by the number the ledger recorded and sees
it merged. It records the scope as `shipped`. When the merged head is not the commit the suite tested, it
also writes a degraded entry naming that head. It then applies the deploy posture as usual.

When the ledger carries no pull request number, ship cannot tell a never-opened pull request from one
merged by hand. It names both cases and stops. Find the number on the host, record it with
`node "${CLAUDE_PLUGIN_ROOT}/scripts/scope.js" pr set <n> --root <run-root>`, and run ship again.



