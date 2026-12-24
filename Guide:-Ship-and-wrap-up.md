This guide covers the tail of a superdev run: from a reviewed and documented scope branch to a closed
scope anchor. Four commands take it there. `/superdev:submit-pr` opens the pull request. An unattended chain
ends there unless `/superdev:afk` consents for its scope. An attended chain continues on your yes to submit-pr's ship question, or on an approval you gave ahead of time. `/superdev:ship` merges the
pull request. `/superdev:verify-ship` settles the criteria that only a deployed system can show.
`/superdev:wrap-up` closes the anchor and takes the run down.

Of the four tail commands, `/superdev:submit-pr` accepts `--unattended`. Ship, verify-ship, and wrap-up accept it only under afk consent, which `/superdev:afk` gives for the scope it takes through the chain, and refuse it otherwise. Each starts only when you typed the command, asked for it,
or the command before it started it. You can start ship by typing it or asking for it. It also starts when
you answer yes to submit-pr's ship question, or when you approved the merge in your own words. A clean review or
documentation pass of a `submitted` scope starts it while your earlier consent is still recorded. Afk consent starts it
too. Verify-ship and
wrap-up start on ship's routes. `/superdev:wrap-up` also starts when `/superdev:verify-ship` settles every
criterion. Without afk consent, no unattended run performs any of these three. Under afk consent, submit-pr starts ship, and ship starts verify-ship and wrap-up on its routes. [The command chain](https://github.com/Bomret/superdev/wiki/The-command-chain) covers the chain start.
[Guide: Deploy after the merge](https://github.com/Bomret/superdev/wiki/Guide:-Deploy-after-the-merge) covers what `/superdev:ship` does after the merge.

## The stages

Each command reads the ledger's `**Stage:**` line before it acts, and writes it when it finishes:

1. `/superdev:submit-pr` opens the pull request. The stage becomes `submitted`.
2. `/superdev:ship` merges it and applies the deploy posture. The stage becomes `shipped`.
3. `/superdev:verify-ship` settles the open criteria. The stage stays `shipped`.
4. `/superdev:wrap-up` closes the anchor and removes the run's scaffolding. The stage becomes `closed`.

A feature that depends on another waits until the other feature's anchor is closed for a reason other
than abandonment, or until the store reports that anchor deleted. A merged feature whose anchor is still
open satisfies no dependency. An anchor closed as abandoned keeps its dependents waiting until you edit
their `Blocked by feature` line.

## Open the pull request

Run `/superdev:submit-pr [<scope>]` once `/superdev:review` and `/superdev:document` have run. With no
scope given, it picks from every run whose stage is neither `shipped` nor `closed`.

A document pass whose own commit breaks a criterion the review had met starts `/superdev:review` once more
before submit-pr. [The command chain](https://github.com/Bomret/superdev/wiki/The-command-chain) covers that
restart.

It gates on the stage first. A stage of `documented` proceeds silently. An earlier stage, or
`documented-unreviewed`, names the command that has not run and asks once whether to submit anyway. A
scope already at `submitted` prints its existing pull request and opens no second one. A standing
unresolved defect gets the same ask-once treatment. With `--unattended`, a missing step or a standing
defect is a refusal. Submit-pr also refuses while a defect that the run recorded as related to the scope is not fixed.
It refuses attended and unattended alike, and points you to `/superdev:review <scope>`. No answer submits past it.
[Review](https://github.com/Bomret/superdev/wiki/Review) covers both kinds of defect.

Submit-pr runs no test. The full suite runs after the pull request opens, at ship: in the named CI checks
that `docs/agents/verification.md`'s `## CI` section lists, or as a local run where it names none ([Tests](https://github.com/Bomret/superdev/wiki/Tests)).

It then pushes the scope branch and opens the pull request at the posture `docs/agents/code-management.md`
configures. The body carries the Definition of Done and the slice list, plus a fixed heading for each
record the run left: `## Full suite` (where the full suite runs), `## Degraded passes`, `## Unresolved defects`,
`## Deferred to a plan`, and `## Post-merge checklist`. The last one lists every criterion at the
verification ceiling as a checkbox. The pull request's number lands in the ledger the moment it opens.

The run stays standing: the scope checkout, the slice checkouts, the run lock, and the open anchor all
remain. Where you approved the merge ahead of time, submit-pr starts ship and asks nothing (see Approve a merge in your own words). Otherwise it asks one question: ship it now? The question names the pull request and says nobody has reviewed it.
Its yes is `Yes, ship it`, on the card, on a reply button, or typed in the session that asked it. An answer in your own words that clearly approves the merge counts too.
A yes merges it through `/superdev:ship`, exactly as typing the command does, so review it first and answer then.
Where CI checks are named, the question says that a yes merges once every one is green, and that ship waits up to
60 minutes for them where the code-host document carries the check-status read script. Any other answer prints `/superdev:ship <scope>` for later. An unattended run asks no ship question. You can still fix a submitted scope: `/superdev:review <scope>`
re-runs the review, and starts from a red suite record or a failed named check.

## Approve a merge in your own words

You can approve a merge before the pull request exists. The approval works on an attended run, from
`/superdev:implement` on:

1. Type the approval as a message of your own, for example `yes, ship it when the review is clean`. You can also put it
   beside the command, for example `/superdev:implement #12 and ship it once CI is green`.
2. Read what superdev shows you: the message it recorded, the run, the deploy posture, the deploy targets, the
   anchor's deploy line, and the named CI checks. A refusal shows its reason, and then nothing is recorded.
3. Let the run continue. It merges after its gates and asks no ship question.

Ship can still ask you before it goes on, in these cases:

- A deploy or CI term differs from the terms you approved, or superdev cannot compare them.
- An unresolved defect stands.
- No CI checks are named, and ship's local run ends red, denied, or unfinished.
- Under the `auto` posture, the deployment document changed on the base branch while the pull request merged. Ship then
  asks before it deploys.

superdev records only a clear approval. A question, a plan for later, pasted text, and a condition that superdev does not
check record nothing. The conditions it checks are a green review, a named CI check, and the full suite where ship takes
it. One message approves one run once.

To withdraw an approval, say so in your own words, for example `wait, do not merge yet`. The withdrawal ends every
approval of that run, a typed `/superdev:ship` included. A new approval counts again. The consent `/superdev:afk`
gives stays, and superdev tells you so. A run under a conductor is stopped in the conductor. A message you type
while a step runs in the foreground can reach superdev only after that step returns. To stop a merge at that
moment, interrupt the run. superdev tells you when the merge may already have landed.

An unattended run and a conducted run read no approval in your own words. An earlier superdev release without this
feature ignores a withdrawal, so do not continue the run on such a release.

## Merge the pull request

Run `/superdev:ship [<scope>]` once a person has reviewed the pull request. Calling it is the consent to
merge. It refuses, naming the reason, when one of these holds:

- The stage is short of `submitted`.
- No pull request is found. The `push-only` posture opens none, or someone closed the pull request by
  hand without merging.
- A defect that the run recorded as related to the scope still waits for its fix. No answer merges past it. Ship
  names each one and points you to `/superdev:review <scope>`.
- The scope branch carries a commit that no scope review judged and no doc pass made, such as a fix committed
  straight onto the branch after the review. Ship merges and pushes nothing, names each such commit, and points you
  to `/superdev:review <scope>`. A clean review covers those commits and starts ship again with no new yes from you.
  Commits past the review that are clean merges of the base branch, and the doc pass's own commits made from a
  tip a review covered, need no new review. Ship refuses the same way when it cannot judge the commits: no review on record
  (a run started before this check existed, or adopted on another machine, included), a rewritten scope branch, a
  merge of the base branch past the review on a git older than 2.36, or a git read that fails. One scope review makes such a scope mergeable.
- Named CI checks are recorded, and one of them is not green on the exact head ship would merge. Ship waits for
  them first, in the background, up to 60 minutes, where the code-host document's `## Check status` section holds
  the check-status read script (`/superdev:setup`'s re-run offers it). A check still pending at the deadline, or a
  check that finished not green, refuses, naming the commit and each such check: run ship again to wait again.
  Without the read script, ship reads the check status once, and a pending check refuses the same way. A failed
  check refuses with its link and points you to `/superdev:review <scope>`. A
  check-status read that fails refuses too (during the wait, three failed reads in a row). A wait that is
  stopped before it ends refuses with no verdict: run ship again to wait again. A code-host document with no
  `## Check status` section points you to `/superdev:setup`.
- No CI checks are named, the local run does not end green, and you do not accept that result. Ship reuses a green full-suite result the tip still earns.
  A green record on an earlier commit stays valid across the documentation step's Markdown-only commits
  ([Tests](https://github.com/Bomret/superdev/wiki/Tests)). A complete selector is a repository's declaration that its focused command finds every test a change
  can break ([Guide: Scope the test runs](https://github.com/Bomret/superdev/wiki/Guide:-Scope-the-test-runs)). In such a repository the carry applies: ship runs the focused command
  over every path changed since the green record, and a pass carries that record to the tip. Otherwise it runs the full command on the tip, and merges on green. When the run ends red, denied, or unfinished, ship asks you whether to merge exactly that commit
  anyway, and a no merges nothing ([Tests](https://github.com/Bomret/superdev/wiki/Tests)).
- An unresolved defect stands and you decline to merge with it standing.
- The scope branch takes an ADR number or an invariant id that the base branch, or the scope branch of another live
  plan run, already holds. Ship names each collision and the number to take. Renumber it on the scope branch,
  then run `/superdev:review <scope>` and `/superdev:ship <scope>`. A collision check that cannot run merges nothing
  either.
- The anchor lists a deploy target that `docs/agents/deployment.md`'s targets table lacks.
- The pull request is a draft and `docs/agents/code-management.md` states no **Mark ready** call. The refusal
  points you to `/superdev:setup`, whose re-run offers the call.

The code-host seeds open pull requests as drafts, and a host refuses to merge a draft. Calling ship is your
consent to merge, so ship marks a draft pull request ready through the document's **Mark ready** call
(`gh pr ready` on GitHub, `tea pr edit --ready` on Forgejo) and then merges, with no second instruction. With
named CI checks it marks the pull request ready before it waits on the check status, so a check that skips drafts
runs. A Mark ready call that fails merges nothing, and ship reports whether the pull request is still a draft.

Ship pushes and fetches through the remote that the `Remote:` value of `docs/agents/code-management.md`
names. A document with no `Remote:` value stops ship before it pushes or fetches anything, and the refusal
points you to `/superdev:setup`.
A `docs/agents/code-management.md` that exists but cannot be read is reported with the read failure named,
never read as a document with no `Remote:` value.

When base has moved since the last green result, ship merges base into the scope branch. With named CI checks,
it pushes the merged tip and waits for the named checks on it once the pull request shows the new commit. Without them, it
tries the focused run over the paths changed since the last green result first, and runs the full suite once only when that run does not
cover it.
A failing focused run is the red result, and ship runs no rerun for it. A conflict merges nothing. A red local result merges
nothing either, unless you accept it when ship asks ([Tests](https://github.com/Bomret/superdev/wiki/Tests)). You resolve both through
`/superdev:review <scope>`. That review merges base into the scope branch at `submitted` as well, resolves the conflict,
and has the resolution re-reviewed. It pushes nothing: the merged tip stays local until ship pushes it.

On the local path, ship pushes the tip to the pull request only when the tip carries a green record, the same
focused run covers it, or you accepted its result, so a tip with neither never reaches the host. With named CI checks, a local tip that differs
from the pull request's head is pushed, and ship waits for the named checks on it, so CI tests it before any merge. A non-fast-forward rejection means someone else pushed to the pull request, and ship
refuses. Before the merge, it prints the pull request, its head, the base, and the CI verdict, the suite result, the focused-run outcome, or your suite waiver. It then
squash-merges through the host, pinned to the local tip whose evidence it read. The host still decides approvals and
branch protection, and ship never forces past them.

The host can still refuse the merge, for example because branch protection requires a check that
`## CI` does not name, such as a lint check. Ship then reads every check reported on the tip once. Where one is
still pending, ship tells you the host's refusal message and waits for the reported checks in the background,
up to 60 minutes, under the consent you already gave. A refusal that no check can lift, such as a conflict or an
unmet approval, lets you stop the wait. Ship retries the same pinned merge exactly once when the checks finish
and also when the wait reaches its deadline. The host decides whether the retry lands. A retry the host refuses
again names each check that is pending, failed, or finished, with its link. A pull
request someone merged by hand during the wait is adopted as merged. Where no reported check is pending, ship
relays the host's refusal and says that it found no pending check. The wait needs the check-status read script:
without it, ship names the pending checks and points you to `/superdev:setup`. A wait that is stopped, or whose
reads fail three times in a row, retries nothing: run ship again. A merge call that gets no answer from the host
starts no wait; ship reads the pull request again, because the merge may have landed.

After the merge, the stage becomes `shipped`, and ship applies the deploy posture. Ship closes no anchor
and removes no checkout, worktree, or lock. It then picks the next command: `/superdev:verify-ship <scope>`
while a criterion is left to verify, and `/superdev:wrap-up <scope>` when nothing is.

### Continue from ship

Ship starts `/superdev:verify-ship` while a criterion is left to verify, and `/superdev:wrap-up` when none is, in
the same turn. Its other routes print their command and start nothing: `/superdev:plan` when a criterion needs a
repair, a re-verify, and the command a refusal names. A block that carries a `Blocked:` line, or a `First:` line
naming a step only you can take, such as a deploy you have not confirmed, starts nothing either.

A started command runs exactly as if you had typed it: each refusal and each question it has still reaches you.
A started verify-ship starts wrap-up itself once every criterion is settled (**Settle the open criteria**
below). When staged knowledge-base pages wait, the message names them, and the `### Next` block carries
`/superdev:publish-kb <scope>` on its `Or:` line, as an alternative nothing starts.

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
the staged knowledge-base pages and prints the next command. Verify-ship starts no wrap-up in these cases:

- A line waits on a hand-sync of the anchor's criterion text. Verify-ship names the line and prints
  `/superdev:wrap-up <scope>` as the command to run after the hand-sync.
- Verify-ship could not read the anchor's criteria. It prints `/superdev:wrap-up <scope>`.
- The start of wrap-up is refused or fails. Verify-ship prints `/superdev:wrap-up <scope>`.
- A line is still open. Verification can take several passes, so verify-ship prints its next command
  instead.

## Close the scope

Run `/superdev:wrap-up [<scope>]` once the criteria are settled. It collects every reason that holds and
refuses with all of them when any of these is true:

- The pull request is not merged. Where the `push-only` posture opened no pull request, wrap-up tests whether the
  base branch holds the scope branch. A repository with no remote configured is judged against the local base
  branch, and that answer counts as it reads.
- A Definition of Done line is neither ticked nor `accepted:`. The note's verdict decides, never the box.
  Wrap-up never accepts a criterion itself, and names `/superdev:verify-ship <scope>` for the line.
- The anchor's checklist disagrees with `dod.md`.
- A listed deploy target is not recorded `deployed`.
- A scope checkout or slice checkout holds a file under its own `.superdev/kb-pending/`. Removing the
  checkout would delete the file, so wrap-up names it and the directory to move it into.

For each unresolved defect still standing, it asks once: close with it standing, or keep the scope open.
It then closes every open slice record, then the absorbed triage records, then the anchor. Each slice and anchor
close first removes the status labels the issue carries (`ready`, `in-progress`, `in-review`, `blocked`, or Jira's ready
label), so a closed issue keeps `epic`, its type label, its test-applicability label, and `released`, and no
status label. No close removes a type label. A
label that fails to come off is reported, naming the issue, and the issue still closes. A store document set
up before this rule closes without removing labels; `/superdev:setup` offers the rule as a seed gap. A failed
store call stops the command with nothing else changed, and running it again retries. A failed call on an
absorbed record is the exception: wrap-up reports it, continues, and a rerun retries it.

### The feature label goes, on Forgejo

GitHub and Jira carry no label per feature: a feature's slices are its anchor's children, and the anchor's type
label stays. On Forgejo, a feature label groups the feature's issues and marks live work only. Once every issue
under it is closed, wrap-up deletes it, after it checks again that no open issue carries it. On GitHub and Jira
wrap-up has no label step. On Forgejo, wrap-up deletes only its own feature's label and leaves every
other label in place. A delete that fails, or that an issue opened again under the label refuses, stops wrap-up
with every close standing and the scope still `shipped`; running it again retries the delete. A repair keeps a
fixed `repair` label that nothing deletes, so a closed repair stays visible to the original's routing.
`/superdev:abandon` deletes the Forgejo label of the feature it drops the same way. Once that delete ran, an
interrupted abandon resumes with `/superdev:abandon <slug>`, because the anchor's reference then no longer resolves.
On GitHub and Jira the anchor's Scope line stays, so the reference still resolves while the run root stands.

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
An anchor with no `Absorbs` line has nothing to close, and it closes as usual.

After a successful close it removes the scope checkout, the slice checkouts, and any leftover slice branch.
It keeps the rest of the run root as the paper trail, and it keeps `.superdev/kb-pending/<scope>/`.

### Delete the scope branch

Once the checkouts are gone, wrap-up tests whether the base branch holds the scope branch. When it does, wrap-up
asks you one question: delete the scope branch now, locally and on the remote that the `Remote:` value of
`docs/agents/code-management.md` names, or keep both. A repository with no `Remote:` value is asked about the
local branch alone, and no remote is contacted. The question comes on every start, also when ship or verify-ship
started wrap-up: an earlier yes to ship does not answer it.

- **Yes.** Wrap-up runs `scope.js branch delete`, which tests the branch again and deletes the local branch, its
  remote-tracking ref, and the remote branch. The remote delete holds only while the remote branch is still at the
  commit wrap-up tested. A remote branch that moved since keeps its commits, and wrap-up reports it as kept. A
  remote branch the host already deleted on merge counts as deleted.
- **Keep.** Wrap-up deletes nothing. The `scope-prune` hook removes the local branch with the run root later.

When the base branch does not hold the scope branch, or the test cannot decide, wrap-up asks nothing. It reports
that the branch stays and why. A branch that fails to delete is reported per ref, with the git command to run by
hand. Such a report never stops the close.

### Delete the prototype branches

Wrap-up then deletes every prototype branch the plan pushed for this run, with `scope.js prototype push --delete`. It
asks no question, and it deletes them whatever happened to the scope branch.

- **The remote branch.** The delete holds only while the remote branch is still at the commit the plan pushed. A
  branch that moved since, or one the remote refuses to delete, stays, and wrap-up shows the git command to delete it
  by hand. A repository with no remote configured deletes nothing remote and shows that command for each branch.
- **The local branch.** Wrap-up deletes the local `prototype/<slug>` only in the clone that runs it, and only while it
  still points at the pushed commit. A branch you moved on, or one checked out in a worktree, stays.
- **Again.** A second wrap-up reads each deleted branch as gone. A sibling repository on a shared anchor holds no
  record of the push, so its wrap-up deletes no prototype branch.

A branch that stays never stops the close. A prototype branch nobody pushed stays yours.

Wrap-up then removes the run lock. The stage becomes `closed`, but only while no Definition-of-Done line is open. When a
line was changed after wrap-up first checked, the stage write refuses, wrap-up names each open line, prints
`/superdev:verify-ship <scope>` as the next command, and leaves the stage at `shipped`. When staged knowledge-base pages wait, the command
it prints is `/superdev:publish-kb <scope>`.

## If you merged by hand

Run `/superdev:ship <scope>` anyway. It reads the pull request by the number the ledger recorded and sees
it merged. It records the scope as `shipped`. With named CI checks, it reads their status on the merged
head and writes one degraded entry when they are not all green. Without them, it writes a degraded entry when the
merged head is not a commit the green suite record or your suite waiver covers. It writes one more degraded entry when the merged head carries commits no review or doc pass
covered, naming them, or naming why it could not read them. It then applies the deploy posture as usual.

When the ledger carries no pull request number, ship cannot tell a never-opened pull request from one
merged by hand. It names both cases and stops. Find the number on the host and give it to your Claude Code
session, with the request to record it. The session runs
`node "${CLAUDE_PLUGIN_ROOT}/scripts/scope.js" pr set <n> --root <run-root>`. Do not paste this command into your own
shell: `${CLAUDE_PLUGIN_ROOT}` stands for the installed plugin's directory, which your shell does not set.
`<run-root>` is the run's directory, `.superdev/scopes/<scope>/` in your repository's main working tree. Then run ship
again.
