A scope walks a chain of commands from its first slice to a closed anchor: `/superdev:implement`,
`/superdev:review`, `/superdev:document`, `/superdev:submit-pr`, then `/superdev:ship`, `/superdev:verify-ship`,
and `/superdev:wrap-up`. Each command reports and starts the next one in the same turn at its clean exit. This
page covers what each command does, the stage line that remembers where a scope stands, the execution tiers,
unattended runs, the conductor for several repositories, the text superdev writes for other readers, how each command starts the next, the shape of its last message, how superdev asks, the operator file, and
running on Windows. **Guide: Ship and wrap up** covers the tail after the pull request.

## The chain

**Naming a feature.** Every command after `/superdev:plan` names a feature by its scope anchor's store reference:
`#12` on GitHub or Forgejo, `PROJ-12` on Jira, in any spelling `/superdev:status` matches, such as `12`,
`owner/repo#12`, or the issue URL. A slice's reference names its anchor's feature. The anchor carries the
feature's **Scope name**, such as `fix/lite-perf`, on a `**Scope:**` line, and the Scope name names the scope branch
and the run root. A command also accepts the bare slug, `lite-perf`, where a run root in this checkout holds it. An
argument that reads as both stops and names both readings. A `<type>/<slug>` argument is refused with a message that
names the reference form, except by `/superdev:review`, which reads it as a branch. A store document that states no call for reading the Scope line needs no change, because a command then
applies superdev's own rule for that read (ADR 0332, ADR 0348).

The chain is a series of commands rather than one invocation (ADR 0013). Each command is still its own step with
its own checks, and the ledger in the run root remembers where the scope stands, so a command you type partway
through chains on from there. Review in scope mode, document, submit-pr, ship, verify-ship, and wrap-up each run as a
step agent (ADR 0333): the command you type, or the previous step, dispatches an agent of its own in a fresh context, so no step
carries the conversation of the steps before it. The agent ends on one `step:` line that names the next step, a question for you, the
ship question, a stop, or the finished stage. The main loop in your session reads that line, asks you any question the agent relays,
and dispatches the next step. Ad-hoc `/superdev:review <range>` stays in the main loop. Before and after each dispatch the main loop
takes an after-step check of your main checkout (see **What the guards check** on **Scope runs**).

- **`/superdev:implement`** drives the plan's slices to merge as a dependency-ordered graph. Where your repository
  names no CI check and has a full command, run handoff then runs the full suite once and records the result.
  Its handoff pass settles the `scope` criteria, writes the stage `merged`, and starts
  `/superdev:review`. The scopetree and the run lock stay standing.
- **`/superdev:review`** in scope mode dispatches `final-reviewer` and fixes what it finds. It starts no
  full-suite run, apart from the one a fix cycle makes for red evidence that names no failed test file. A red local suite record, or a failed named CI check on the pull request's head, counts as a Critical
  finding at entry (**Review**). You can set the local record aside when the review asks (**Tests**). A clean verdict writes `reviewed` and starts `/superdev:document`.
- **`/superdev:document`** dispatches `doc-writer` over the scope's range and reader-tests the result with
  `doc-reader`, with one fix round (**Documentation and knowledge base**). It writes `documented` and starts
  `/superdev:submit-pr`. When its own doc commit breaks a criterion the review had met, it starts
  `/superdev:review` once instead (**Each command starts the next one**).
- **`/superdev:submit-pr`** gates on the stage, refuses while a related defect awaits the scope review, asks once
  about a step that has not run or a defect that stands unresolved, pushes the scope branch, and opens the pull
  request. It runs no test, and writes `submitted`. On an attended run it asks once whether to ship, and your yes
  starts `/superdev:ship`. Where you approved the merge ahead of time, it asks nothing and starts ship. Where your
  repository names CI checks, the question says that a yes merges once every named check is green, and that ship
  waits up to 60 minutes for them where the code-host document carries the check-status read script.
- **`/superdev:ship`** refuses before its merge while a related defect awaits the scope review, naming
  `/superdev:review`. It takes the scope's full-suite evidence on the head it merges: every named CI check green,
  or its own local run of the full command where none is named. While a check is pending it waits in the
  background, up to 60 minutes, where the code-host document carries the check-status read script, and refuses
  when a check fails or is still pending at the deadline. Without the read script it reads the check status once,
  and a pending check refuses. It merges the pull request through `scope.js merge`, which runs your repository's merge script pinned to the head whose evidence ship read and merges only on a recorded consent, deploys the merge under the
  repository's deploy posture (**Guide: Deploy after the merge**), and starts `/superdev:verify-ship` while a
  criterion is left to verify, `/superdev:wrap-up` otherwise.
- **`/superdev:verify-ship`** observes the deployed system and settles the criteria only it can show. When every
  criterion settles, it starts `/superdev:wrap-up` itself.
- **`/superdev:wrap-up`** closes the triage records the anchor absorbs, closes the anchor, and takes the run down.

Every command also works outside the chain: `/superdev:review` on a commit range is read-only, and
`/superdev:document` with no range reconciles the whole doc tree. Ship, verify-ship, and wrap-up start only when
you type them, ask for them, or the command before them starts them. Ship also starts on your yes to a ship question, which submit-pr asks and which a document pass on a submitted scope
with no consent recorded asks too, on an approval you gave in your own words, and on carried consent from a clean review or document pass on a submitted scope
(see The repair loop).

### The stage line

The ledger's `**Stage:**` line names the last completed step: `planned`, `implementing`, `merged`, `reviewed`,
`documented`, `submitted`, `shipped`, and `closed`. A scope where `/superdev:document` ran before
`/superdev:review` reads `documented-unreviewed`. A stage write never moves a run backwards, so running an
earlier command again does not undo progress, with one exception: a review whose fix loop lands commits over
`documented-unreviewed` writes `reviewed`, because those commits made the doc pass stale. `/superdev:status`
reports the stage of every run. A command finds its scopetree from disk and reads the branch from the ledger's
`**Branch:**` line.

### The conductor

A feature whose scope anchor several repositories share runs one chain per repository. A participant is a repository
that holds slices of the anchor. The slice store marks each slice with the repository's **Repository component**, a
Jira component name recorded in the repository's `docs/agents/issue-tracker.md` ([definition](https://github.com/Bomret/superdev/blob/main/CONTEXT.md)). The run refuses to start for
a repository with none. `/superdev:conduct <anchor reference>` drives the participants from one session, and starts only
when you type it. It asks once for a permission mode (`auto`, `acceptEdits`, or `default`). Ask the conductor to change it mid-run, and it runs `scope.js conduct set <scope name> mode <mode>`: the new mode applies from the next session start or resume, a running session keeps its own, and no other mode is accepted. It takes this checkout as
its own participant where this checkout holds a slice of the anchor, and takes each other participant's checkout path from the
sibling record `/superdev:setup` wrote (see **Sibling repositories** below), asking you only for a path the record lacks. It refuses a path that is no git
checkout, has no Jira store document or one without a `## Configuration` section, or names a component that matches none of the anchor's slices. It then starts that repository's
chain as a headless `claude -p` session in its checkout, passing `--conducted`. The command depends on the run's stage:
a run short of `submitted`, one with no run root yet included, starts `/superdev:implement`, which carries the run on from the
stage its ledger records, also when every slice is done. A run at `submitted` or `shipped` starts `/superdev:ship`, which deploys
what is pending and hands off to `/superdev:verify-ship` or `/superdev:wrap-up`. A run at `closed` starts nothing. The conductor builds no slice and
writes no repository's run root. It keeps its own state in a git-ignored conduct record, and each repository's
ledger and the slice store win over that record. Each participant has its own session directory beside the record. Every
start and resume clears the earlier session's files there, and the files stay readable until the run closes. Only a Jira store is supported.

Before every session start and resume, the conductor checks `claude auth status --json`. A login that is not usable, such as an expired claude.ai login, stops the run before the start, naming `claude auth login` and `claude setup-token`. A conduct record for the same label in another checkout refuses the start and names that checkout.

Before it writes its record, and on every rerun before it starts or resumes a session, the conductor checks each participant's share of the Definition of Done, the same check each repository's `/superdev:implement` makes at its start. A line whose owner it cannot tell, or a participant without its own `Reachable:` or `Release risk:` line, stops the run before any session starts. You see each refused line once, and the stop names `/superdev:plan` (extend) to fix the epic and `/superdev:conduct <feature-label>` to rerun. A conducting checkout that holds no slice of the anchor is checked for nothing of its own.

**Sibling repositories.** A repository records the other repositories of its Jira project that a feature can spread across, its siblings, when you run `/superdev:setup`. Each sibling's Repository component goes into the tracked `docs/agents/issue-tracker.md`, and its checkout path goes into `.superdev/info.json` under `issue-tracker.siblings`. Each repository records its own siblings and setup writes into no sibling. With the record, `/superdev:conduct` runs from any sibling's checkout, one owning no slice of the anchor included. That checkout is then no participant and starts no session. A feature whose slices sit in exactly one other repository routes to `/superdev:implement` in that repository's checkout, and the conductor and `/superdev:status` name the command.

A conducted command runs as an unattended one does, with each standing answer taken. Where an unattended run blocks,
a conducted run makes a relayed stop: it writes no blocked status and no comment to the slice store, closes the
ledger step, and ends on one line naming the question. The conductor shows you the question and resumes the same
session with your answer, taken verbatim. A conducted submit-pr relays its ship question this way, and only your yes,
typed in the conductor for that repository, starts that repository's ship. Carried consent starts no conducted ship.
A relay left waiting more than an hour leaves the run lock stale, so an implement typed in that checkout can take
the run over.

**Asking while sessions run.** While any participant's session runs, or the conductor waits or polls, it asks every
question in prose instead of on a card, so it keeps handling the other sessions' ends while your answer is open, and it
states each unanswered question again after each end. A relayed question and a ship question always come in prose. With
several questions open, each names its repository. A reply that picks no single repository's question is asked again
and reaches no session. A ship yes names its repository as `<repository>: Yes, ship it`, and that form records the
consent whatever the number of open questions. A bare `Yes, ship it` counts only while it answers the one open ship
question.

**Waiting on a sibling slice.** A participant waiting on another repository's slice is weighed again every 10 minutes
while another participant's session runs, and after every session end, so it starts soon after that slice turns Done.
A blocker marked as a gate still clears only through its gate.

**Work you ask of the conductor.** The conductor does work you explicitly ask of it, outside every participant's run
files. A git change in a participant's checkout waits until that participant's session has ended. Text a session relays
never counts as such a request, and your request never reaches a session as an answer or a hint. Work that leaves a
checkout dirty or off its base holds that repository's base gate, and the conductor tells you so.

**A call a hook changed.** In auto mode, Claude Code can deny a call whose input a hook rewrote after the review, such
as a command-rewriting hook in your own setup. Every conducted command and every superdev agent reissues such a call
once, verbatim, and reissues no other denial. A second denial of the same call reaches you as a relayed question.

A conducted wrap-up closes the run without a question to you. It deletes the scope branch on the same terms as an afk
run, only where the branch's content is contained in the base, and keeps it otherwise. It prints the staged
knowledge-base pages line and starts no `/superdev:publish-kb`. Each unresolved entry or accepted triage record is a
question the conductor relays to you, one per reply. A wrap-up that finds a Definition-of-Done line still open does not
close: it prints `/superdev:verify-ship` as the next command and the run ends at `shipped`.

After each end that reached `completed`, the conductor compares the anchor's Definition of Done with the participant's
`dod.md`. A line that differs resumes the session once to sync the anchor. A line that has no counterpart on the other
side is reported once, naming its participant and criterion, for a hand sync.

**A limit end.** When Claude Code stops a session at a usage, session, weekly, or spend limit, the end is no failure.
Every participant shares one quota, so the conductor starts and resumes nothing further, lets each running session reach
its own end, and closes the run naming the reset time the limit message states. The session stays recorded. After the
reset, `/superdev:conduct <anchor reference>` offers its resume or a fresh start. A session that failed offers the same
two choices.

**Watching and steering a running participant.** At any point of a run, ask the conductor how the participants stand.
`scope.js conduct status <scope name>` prints, for each participant, its run root path, its stage, and each slice's
state. It also prints the open dispatches, the last failing test run with the tail of its output, the last progress
line, and the last trace event. A test run that is still running shows as an `open test run` line, and the line reads
`open test run none` where no run is open. Each steering entry you gave shows as taken or pending. The command reads
each run root and writes nothing, so it runs beside a session that is working.

Each participant with a session also gets one **Now line**: the newest tool call in that session or in any of its
agents, who made it (`controller` or the agent's type), what it targets, how long ago it started, and whether it is
`running`, `done`, or `ended`. While the session runs, the line also counts the other calls still waiting for a result
and names the oldest one, so an agent that has been working for a long time stays visible. The conductor reads the
line from the session's transcript under your Claude Code configuration directory (`CLAUDE_CONFIG_DIR` where set),
reads a bounded part of each file, and caps the line's length. It shows you the line as data from that repository. A
transcript it cannot find or read gives `now: unknown` with the reason, and every other status line still prints. The
transcript format is internal to Claude Code, so a Claude Code release can turn the line to `unknown`.

The conductor chooses each session's id before it starts the session and records it as the participant's live
session, so a status read finds the transcript while the session runs. A rerun after the conductor itself stopped
asks Claude Code which sessions still run (`claude agents --json`). A session that still runs is left alone, reported
as running, and checked again every two minutes while every other participant goes on. A session that is gone is
offered for resume where Claude Code kept its transcript, or for a fresh start. Where the session list cannot be read,
the conductor asks you before it treats a session as gone.

- **A hint.** Words you type for a running participant reach the next matching tool call once, as quoted data
  attributed to you, never as an instruction the agent must obey. A hint can name one agent type or the participant's
  controller, and without a name any agent takes it.
- **A stop.** A stop makes the participant's hooks deny every tool call from a subagent. The hooks also deny the
  controller's Agent, SendMessage, Edit, Write, and NotebookEdit calls. The controller's Bash calls, reads, and
  searches pass. The participant closes the step it was in, writes
  no blocked status and no store comment, and ends on `conducted: stopped`. A conducted test run in progress ends too.
  The conductor then asks whether to resume the session or leave it stopped. A resume reopens the step and continues
  from the ledger. No process signal or cross-session message carries a stop, and the stop publishes no run-state
  snapshot, so the anchor's run state stays as it was until the resumed session exits.

Before every start and resume the conductor archives the participant's earlier steering entries, so a hint or stop
never outlives the session it was given to.

A **gate** is a cross-repository blocker `/superdev:plan` marks on the gated slice with a `**Gate:**` line. A `base`
gate clears once the producer's pull request has merged into the producer's base branch and the conductor has
fast-forwarded that checkout's local base. A `release` gate clears once the producer's deploy target prints a
version other than the one it printed before the merge, through the target's optional `Version` command in
`docs/agents/deployment.md`. The conductor then writes a `**Gate cleared:**` line on the gated slice, and only that
line satisfies the gate. A blocker no `**Gate:**` line names keeps its ordinary meaning: done satisfies it, and a
slice closed as abandoned never does. A cycle among the blockers, a gate counting as a blocker on every slice of the
producer's repository, refuses the run before it starts.

## Execution tiers

`/superdev:implement` derives the tier from the slice count on every run, and never persists it.
`/superdev:plan` names the tier a plan triggers.

- **`full`**, more than three `behavior` slices. Each unblocked slice runs in parallel, in its own slicetree, with its own
  `implementer` subagent. A `behavior` slice then gets a `slice-reviewer` before the controller merges it. Its first
  review checks the slice against its specification and also looks for over-engineering in the slice's diff. A
  `mechanical` or `docs` slice gets no slice review: the suite is its net. The controller alone merges a slice into the
  scope branch.
- **`lite`**, three `behavior` slices or fewer. The controller implements each slice itself, test-first, in the scopetree:
  no slicetrees, no parallel workers, and no per-slice review. It performs the doc pass inline before it hands
  off.

On a feature whose change type is `fix`, each `behavior` slice starts at the diagnosis loop before its first
failing test, whether the full tier's `implementer` or the lite controller builds it. A `docs` or `mechanical`
slice skips the loop. Each builder reads the change type from the scope branch the ledger records.

The scope review dispatches `final-reviewer`, except on a repeat review that finds the scope unchanged, with no
red evidence and no related defect. Its over-engineering pass runs on the entry review, except on
a full-tier scope whose every slice is `behavior`, where each slice's first review already made that check. The scope review's pass is the
`simplicity-reviewer`, which reads a diff for unnecessary complexity only: what to delete, what the standard library or the platform already
does, which abstraction has one implementation. It is read-only, and the controller applies only the cuts it
warrants. The dispatcher chooses each dispatch's model, or leaves the agent's default (**Review** describes the choice).

## Unattended runs

The chain commands accept `--unattended` as an argument to that one invocation. It
is never written to the run root, so an interrupted unattended run leaves the next command asking its questions as
usual (ADR 0016). A command carrying the token never asks a question and never starts an interview command such as
`/superdev:setup` or `/superdev:plan`. At each stop it takes the standing answer written for that stop. A stop with
no standing answer blocks: the command moves the scope anchor to `blocked`, comments on it with the stop, the
reason, and what you do next, and leaves the scope branch standing. Without afk consent, every unattended run ends at `/superdev:submit-pr`, and `/superdev:ship`, `/superdev:verify-ship`, and `/superdev:wrap-up` refuse `--unattended`. `/superdev:afk` is the one driver superdev ships for the token, described under **Afk runs**. Under afk consent, the three commands past submit-pr accept it.

Inside a command, an attended run stops to ask where a decision is yours: an unreleased feature or contradicting
slices at implement, an unmet Definition-of-Done criterion or a red local suite result at review, a step not run or a
defect standing at submit-pr, and a local suite run without a green result at ship. A fix loop that reaches its cap with a blocking finding stops and asks nothing.

## Text in your slice store, pull requests, and repository

Your slice store, your pull requests, and your repository can have readers who do not run superdev. The text superdev
writes there therefore describes the behavior and the step in plain words. This covers record titles, bodies, and
comments, the published run state, and pull request titles, bodies, and comments. The same rule covers the documents
superdev writes in your repository (**Documentation and knowledge base**). The text holds no tool name. That rules out
superdev's name, its commands, scripts, environment names, `.superdev/` paths, and plugin files, and the ids of its own
decisions and invariants. In a quoted text, such as a permission refusal, each such name is replaced by plain words in
square brackets. A comment on a blocked anchor says why the run stopped and what a person does next. The exact command
stands in the run's terminal output.

Text about superdev itself is the exception and names what it is about. That is text written in superdev's own
repository, or text that describes how superdev behaves, such as a defect in one of its commands. Text about a product
that connects to superdev counts too, where it says what the product connects to. A value that contains the name, such as a repository name, stays as your repository
holds it.

## Afk runs

`/superdev:afk [<filter>]` takes released scope anchors through merge and close while the operator is away. The operator types it, and typing it is the merge consent for exactly the afk set it prints at its start. The set holds the open anchors that the slice store records as released, that are not shared with another repository, and that are not blocked. Each has no run past `planned`, matches the filter (a change type that its Scope name leads with, or an anchor reference), and has dependencies that are closed or belong to the set. afk takes them one at a time, in dependency order and then oldest first. Each runs in its own headless session, which starts `/superdev:implement <anchor reference> --unattended` under the one permission mode the operator picks at the start. The set stays as printed: afk makes no second survey. Before each next anchor, it re-reads the dependencies and the status of the anchors it recorded. An anchor that blocked, failed, or is waiting keeps its dependents from starting, directly and through other anchors. It ends with a report of what closed, what blocked, what failed, and what waits.

Consent is bound to one child session. Submit-pr starts ship only where `scope.js afk consent` confirms two things: the scope's anchor is the one the afk record lists as running, and the invoking session is that anchor's recorded child session. A ship typed by hand, a ship from an outside loop, and a session started after a crash therefore merge nothing. A ship that afk consent started and then refuses the merge blocks the anchor, and the refusal leaves no consent for a later review to carry. Under posture `auto`, that ship deploys only where `docs/agents/deployment.md` carries the line `Unattended deploy: allowed`. Without the line, each target stays pending and the anchor waits for you.

A recorded run that stopped is offered for resume or discard at the next `/superdev:afk`. A resume settles each interrupted anchor from its ledger and restarts none of them.

Each anchor the run starts ends in one of four states:

- **Closed.** The chain merged the pull request and closed the anchor.
- **Blocked.** The chain stopped and blocked the anchor, with a comment that names the reason.
- **Failed.** The session ended before the anchor reached one of the other states. The run tries to block the anchor,
  with a comment that names the failure and the session.
- **Waiting.** The anchor merged but stays open for you.

Before each session, the run reads the installed superdev version. When the version changed since the run started,
the run stops before the next anchor and names it. A resume under the new version stops again, so a discard is the
only way to start a fresh run under that version.

A store with no comments writes the block reason into the anchor's body instead of a comment. Both store writes
are best effort, so a blocked or failed anchor's status or comment can be missing. For up to an
hour after the session ends, `/superdev:status` still shows the run as running. After that, it lists the anchor in
the blocked row, whose act is for a human and names no command.

Above that table, status also reports each run with the stage it reached and, where one stands, its step.
You continue by typing the chain command that step names. With no step standing, you type the chain command
that follows the stage the run reached. That command runs attended from there and asks its questions as usual. A later `/superdev:afk` leaves
the anchor out while it carries the blocked status. Once its run has gone past the `planned` stage, afk leaves it out
even after you clear the status. An anchor blocked while its run was still `planned`, before any session started,
becomes eligible again once you clear the status.

## Each command starts the next one

At its clean exit a chain command starts the next one itself, in the same turn, with the arguments its
`### Next` block would print, so you do not type it (ADR 0253). Implement starts review, a clean review starts
document, and document on a reviewed scope starts submit-pr. The command first closes its step and records its
run state, then starts the next one, and prints nothing after the started command returns: the last command
that ran owns the last message.

**Document restarts the review once.** A doc commit can break a Definition-of-Done criterion that the scope
review had already met, for example a README line the review checked. Document then starts `/superdev:review` on
the scope itself, so the review's fix loop repairs the line and ticks it again, and the chain continues through
document to submit-pr. A related defect the doc pass records starts the same review, which fixes it (**Review**).
This restart happens at most once per scope run, shared by both causes. `scope.js docs restart` records the claim
in the run trace before the start. A second doc commit in the same run that breaks a criterion starts no review.
Instead, document prints `/superdev:review` for you to type. So does a doc commit that breaks a criterion no
scope review had met yet. An unattended run blocks the anchor at either exit instead, as **Unattended**
describes. A run trace that is missing, empty, or edited outside
superdev counts as a restart already used (INV-0229).

A command starts nothing, and prints its next command for you to type, on any other exit: a blocked stop, a step
you must take by hand first, a refusal, a review with findings left, a doc pass whose broken criterion takes no
review restart, or a start that fails. An ad-hoc review or
document run starts nothing, and `/superdev:plan` starts nothing: you type `/superdev:implement` after reading the
plan. A started command runs exactly as if you had typed it, with every check and question it has.

**The ship question.** After it opens the pull request, `/superdev:submit-pr` asks one question: ship it now? Where
you approved the merge ahead of time, it asks nothing and starts ship. A document pass on a submitted scope with no
consent recorded asks the same question, and so does a conducted review at `submitted`. It names the pull request
and says nobody has reviewed it. A yes merges it now through `/superdev:ship`, under your code host's approval
rules and branch protection, so review the pull request first. Its yes is `Yes, ship it`, on the card, on a reply
button, or typed as your message in the session that asked it. Typing `/superdev:ship <scope>` is a typed start and
merges as well. On an attended run, an answer in your own words that clearly approves the merge counts too. Any
other answer starts nothing, names `Yes, ship it` as a reply that ships, and leaves `/superdev:ship <scope>` for
later. Ship then starts `/superdev:verify-ship` or `/superdev:wrap-up` on those routes, and verify-ship starts
wrap-up once every criterion settles. A ship another session's brief started asks you one yes first, because a
brief is never merge consent.

**An approval ahead of time.** On an attended run you can approve the merge in your own words at any point from
`/superdev:implement` on. superdev records the message only where the session transcript shows that you typed it, and
shows you the terms it covers. The chain then starts ship with no ship question. You withdraw the approval in your own
words too. [Guide: Ship and wrap up](https://github.com/Bomret/superdev/wiki/Guide:-Ship-and-wrap-up) gives the steps (ADR 0345).

**The repair loop.** When `/superdev:ship` refuses on a failed check, a conflict, or a red suite, it names
`/superdev:review <scope>` for you to type. That review fixes what it finds on the scope at `submitted`. On a clean
verdict it starts `/superdev:document` when it unticked a `docs` criterion, and `/superdev:ship` otherwise, and
document then starts ship (ADR 0268). If that doc pass breaks a criterion the review had met, document starts
the review restart above, not ship. Each start of ship there needs your earlier consent to still stand: the
refused ship you started is that consent, or your approval in your own words is, and `scope.js consent` reads it from the run trace, so the start
behaves the same after `/clear` or in a new session. Your consent ends when you withdraw it, when a later ship ends any other way,
when you decline ship's question whether to merge with a defect standing, or when you decline the deploy-gate
question below. Each decline runs `step clear`, which withdraws the consent. Without it, review and document print
`/superdev:ship <scope>` for you to type. A started ship keeps every check and question it has when typed, and
asks you once before it merges where a fix changed the deploy posture, a deploy target, or the named CI checks.
On the CI path it pushes the repaired tip and waits for the named checks on it. An unattended run and an ad-hoc review start no ship.

**Unattended.** An unattended run carries `--unattended` to each command it starts and ends at submit-pr, which
asks no ship question. Afk consent is the exception, described under **Afk runs**. An unattended doc pass that
stops before `shipped` and starts no next command blocks the scope anchor, with a comment that names the stop and
its reason. An afk run then reads the anchor as blocked, never as still open. A doc pass at `shipped` or
`closed` leaves the anchor as it is.

The Claude desktop app's own wrap-up guidance can occasionally win over a start. The command then ends on its
`### Next` block, and you type the command it names.

## How superdev asks

superdev asks each question in the form that fits it (ADR 0338). An interview question, such as one from
`/superdev:plan` or `/superdev:brainstorm`, comes in prose: the recommended answer and its reason first, then the
alternative, and you answer in your own words. A short question with fixed options, such as the release question
or the permission mode, comes on a click card, with its context in prose above the card. A question whose options
are findings, drafts, or records comes in prose, its options listed.

A prose question that offers several picks says how to give several, one, or none. A prose question that would
delete, push, discard, resume, or override a wait acts only on a clear yes, and reads any other reply as no. A
command that stops on a question has not ended: it prints its `### Next` block only after your answer.

To have superdev ask every question in prose, add a deny rule that names `AskUserQuestion` alone, in
`~/.claude/settings.json` for every project or in a project's `.claude/settings.local.json` for that project:

```json
{
  "permissions": {
    "deny": ["AskUserQuestion"]
  }
}
```

The rule removes the card from all of Claude Code, every other plugin and Claude Code's own questions included.
superdev then asks every question in prose, and the ship question merges on a typed `Yes, ship it`, on a
typed `/superdev:ship <scope>`, or on a clear approval in your own words on an attended run. A card you
dismiss counts as no, and superdev does not ask it again. An unattended run asks nothing, and a conducted run
still relays each question to the conductor.

## The shape of the last message

A response shape is a fixed layout for a message a command shows you (ADR 0113), defined once in
`references/response-shapes.md`.

**The Next block** closes the last message of every chain command, of `/superdev:brainstorm`, `/superdev:plan`,
`/superdev:sweep`, and `/superdev:review-tests`. It holds a `### Next` heading, the next command in a fenced code
block with its arguments resolved, one line on what that command does, and optional `Or:` lines, one per
alternative. Nothing follows it. Three variants change the lines around the fence: `Blocked: <reason>` before a
fence that holds the command that resumes the run, `First: <action>` before a fence that holds the command that
follows an action only you can take, and one line such as "Nothing. Scope `<scope>` is closed." where no command
follows. Every exit ends on the block, a refusal and an unattended run included. A `/superdev:sweep` leg returns
its findings to the sweep instead.

**The brainstorm report** closes `/superdev:brainstorm` with an opening verdict line and the intent file's path,
then `### Settled`, `### Rejected`, `### Still open`, and `### Findings`, one-line bullets each, then the Next
block. A section with no bullet is left out.

No test checks a printed message: the block decides where the next command appears, never which one it is.

## The operator file

superdev reads every setting you can change from one file, `.superdev/info.json` in the main working tree, and no
environment variable of its own. A file shows what is set and belongs to one repository, and `.superdev/` is
git-ignored, so a value that identifies you, such as a login, reaches no teammate.

Every key is optional. A time bound or the test-slot count outside its range counts as absent, and superdev
names it once on stderr. A time bound is a whole number from 1 to 2147483647, and the test-slot count one from 1
to 64. The table leaves out the `issue-tracker` keys: **Planning a feature** describes the assignee, and **The
conductor** the sibling paths.

| Key | Default | What it sets |
|-----|---------|--------------|
| `code-host.pushTimeoutMs` | 60000 | The bound, in milliseconds, on every network git call that puts a scope branch on the remote. |
| `verification.testSlots` | 1 | How many test and prepare runs of the repository run at once on this machine. |
| `knowledge-base.timeoutMs` | 30000 | The bound on every command of the knowledge-base backend. |
| `knowledge-base.teaLogin` | none | For a Forgejo wiki: the `tea` login to use when several match the host. |

```json
{
  "code-host": { "pushTimeoutMs": 120000 },
  "knowledge-base": { "teaLogin": "codeberg-work" }
}
```

`/superdev:setup` writes a key when you ask it to, and you can edit the file by hand. A knowledge-base backend
command receives one argument, the path of a JSON file holding the page title, the body file, the `find` result,
and the `knowledge-base` section of this file under `operator`. No value reaches the command text, so a page title
cannot inject shell code.

## Running on Windows

superdev runs on Windows when Claude Code uses Git Bash as its shell. You need Git for Windows, which provides Git
Bash and `sh`, `node` on the PATH for the hooks, and `jq` where your slice store or knowledge-base backend uses it.
Your test commands and knowledge-base backend commands run under `sh` from the PATH, as on every platform. A path
written the Git Bash way, such as `/c/Users/you/repo`, means the same folder as `C:/Users/you/repo`. When a test run
exceeds its bound, superdev ends it and every process it started, though on Windows a process whose parent already
exited can outlive the run. Windows without Git Bash, where Claude Code uses PowerShell, is not supported.
