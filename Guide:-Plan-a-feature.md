`/superdev:plan` turns an intent into a set of independently green vertical slices, with explicit dependencies, written to the configured slice store. This page covers when to brainstorm first, what the plan interview asks, and what lands in the store. It also covers append mode, which adds slices to a feature that already has some.

**Planning a feature** explains what the interview does along the way: the design sketch, the epic's visuals, the `Reachable:` and `Release risk:` criteria, load-bearing commitments, intent records, and the reviewer's derived criteria.

## Brainstorm first, when the idea is not sharp

`/superdev:plan` converges: one question at a time, toward a Definition of Done. `/superdev:brainstorm` diverges first. Run it when the idea has no clear problem or no checkable success criteria yet. The plan interview itself suggests it when the intent stays vague.

Brainstorm pulls a solution-shaped idea ("add a cache") back to the problem: who feels the pain, and why it matters now. It explores two to four candidate directions, checks each against the repository, and offers at most the two strongest that survive, with a recommendation. It finds the smallest end-to-end version that delivers value, and names the assumptions and risks. A question that turns on seeing or running something earns a recommended prototype detour, as in the plan interview.

Brainstorm writes its intent file to `.superdev/brainstorm/<intent-slug>.md` as the interview runs, with `status: draft` in the frontmatter, and keeps the file current. The file carries the problem statement, the target user, the success criteria, and the scope and non-goals. It also carries the still-open decisions, the load-bearing commitments, and the rejected directions. The handoff sets `status: ready`, writes the intent to the slice store as an **intent record**, deletes the local file, and names `/superdev:plan` as the next command. When the record cannot be written whole, the file stays ready and the report says the intent exists only in this checkout. A draft never reaches the store. See **Planning a feature**. A later `/superdev:brainstorm` offers each draft to resume, to delete, or to leave in place.

Brainstorm writes no glossary entry, no ADR, and no slice.

## The plan interview

Run `/superdev:plan`, with the intent as the argument or with nothing. With nothing, the command offers every open intent record in the slice store together with the ready intents under `.superdev/brainstorm/`, and never selects one itself. An argument can name an intent record by its reference or its title. A picked record seeds the interview from its whole body and from the comments earlier plans left on it. A draft intent is skipped and named, with `/superdev:brainstorm` as the way to resume it. An argument naming a draft is refused.

Before the interview commits to building, the command audits prior art. It searches the repository for an existing implementation of the behavior by domain concept. It also reads `.out-of-scope/*.md` for a rejected request that resembles this one. A match is presented before any further question.

The interview is the main event. It walks the whole design tree, one question at a time, and explores the code instead of asking wherever it can. It pins the problem, the solution shape, the constraints, and the global Definition of Done. Each criterion names observable behavior as a bare requirement, without the command that checks it. The interview asks "in every configuration?" of every criterion and surfaces a criterion verifiable only on a live system, offering to keep it out of the branch-verifiable Definition of Done. A `Release risk:` criterion is the exception: it stays in the Definition of Done. It writes a `Reachable:` criterion naming how a user reaches the feature. It picks the Scope name, the change type plus a slug, and asks what the feature deploys to when the repository records deploy targets. It then writes `Release risk:` criteria for rollback, deploy-window data compatibility, consumer compatibility, and production visibility, answering from the code where it can and naming each risk that does not apply, with its reason, on one `Release risk: none` line. In a repository with no recorded deploy posture it asks once whether the feature reaches a running production system. **Planning a feature** explains the categories. A `fix` starts from its reproduction. A claim about a third-party library is verified against official docs before it enters the Definition of Done.

A defect the interview finds in the code is fixed. The only question is where: in a planned slice that touches that code, in its own slice in this feature, or later. Later means a triage record, written the moment you choose it.

Before slicing, the command drafts the Definition of Done and dispatches the `final-reviewer` in derive mode to find criteria the draft misses. The command settles each gap itself, as a criterion, a fold into an existing criterion, or a named non-goal, with a one-line reason. It shows the settlement as one proposal and waits for your confirmation before it slices. You can correct any line, and a corrected gap is settled again. As terms, decisions, and rules crystallize, the command captures them in `CONTEXT.md`, `docs/adr/`, and `docs/invariants.md` on the scope branch, in a scopetree it cuts. The invoking checkout is never switched.

### Live options

Every question comes with a recommended answer and at most two options. Before it asks, the interview checks each claim an option depends on, in the repository or in the official documentation, and drops an option that fails. A short paragraph before the question shows the evidence, labels any claim it could not check as an assumption, and names the dropped options. Every option beside the recommended one states what choosing it saves: time, scope size, risk, reversibility, or a human check. An option that saves nothing is dropped. When one option survives, the decision has one defensible answer. The interview states it in one line with its reason and continues, and you can object in any later turn. When no option survives, the interview asks an open question instead. See **Planning a feature**.

A question whose answer turns on seeing or running something gets a prototype detour as its recommended answer. Examples are how a screen looks, which of two variants reads better, and whether a data shape survives real data. On your yes, the interview builds the prototype, and your judgment of it answers the question. See **Planning a feature**.

A question a command requires by name keeps its fixed option set, is outside the two-option cap, and is asked every time: the release question, new or extend, the feature to extend, the deploy target, where a found defect goes, the brainstorm draft choices, and the setup choices. The same rule governs `/superdev:brainstorm` and the decisions in `/superdev:setup`.

Right after the deploy question, the command states whether the feature is structural, yes or no with its reason, and shows the verdict again in the breakdown. On a new plan in a repository with no target architecture, it writes one for a structural feature and asks whether to derive one for any other (**Planning a feature**).

## Slicing and the store

Once the tree is exhausted, the command grounds the decomposition in the code, offers a design sketch, and cuts vertical slices. Each slice is a complete path through every layer, green on its own, classified `behavior`, `mechanical`, or `docs`. Its `spec` names the interface its tests exercise, and its `acceptance` names its domain-level edge cases. Each slice gets a stable `id` and a `depends-on` list. A slice depends on another only when it cannot be green without it. You review the numbered breakdown and iterate until you approve it. When the breakdown is too large for one pull request review, it also proposes cutting the work into a chain of features, which you accept, change, or decline in the same approval (see **Cutting large work into a chain** on the Planning a feature page).

The store then receives:

- The epic, carrying the global Definition of Done, a type label for the change type (such as `type:feat` on GitHub or Jira), and a `**Scope:**` line naming the Scope name (Forgejo carries the Scope name in the feature label instead), each criterion tagged by the slice ids that deliver it. It also carries the visuals the plan earned (`## Slice graph`, `## Touch map`). A single-slice feature has no epic, and the lone slice carries the Definition of Done.
- One issue per slice, created in parallel as a child of the epic, with its labels and the configured assignee applied at creation, then the `depends-on` links. On GitHub, plan refuses a feature of more than 100 slices before it creates any issue, because GitHub caps one issue's sub-issues at 100.
- On the scope anchor, the `**Deploy:**` line, the `**Structural:**` line with the verdict, an anchor dependency when the interview named a prerequisite feature, and an `**Intent:**` line naming the intent record the plan started from.

The command then tells you the expected execution tier: three slices or fewer run `lite`, more run `full`. It pushes the scope branch to the configured remote, so the feature can be implemented on another machine (**Planning a feature**). It then asks whether to release the feature now or leave the release to a human, and prints `/superdev:implement <anchor reference>` with the real reference, such as `/superdev:implement #12`. Plan refuses a Scope name whose slug an open anchor or a run root in this checkout already uses, except on an append to that same anchor.

## Append mode

A feature often grows after part of it has been planned. Before the interview, `/superdev:plan` asks whether you are planning a new feature or extending one that already has slices. **New** makes no store call. **Extend** lists the open scope anchors by reference and Scope name, loads the picked feature's epic, slices, and Definition of Done, and starts the interview from that context. Use it when the new scope belongs to the feature. Plan a separate feature only when the scope is a different feature.

Append mode never edits, renumbers, closes, or deletes a merged slice. It never reuses an id, and it never replaces the Definition of Done. New criteria are added in place, and the criteria merged slices satisfy stay. The derive pass covers the whole amended Definition of Done. A feature planned as a single slice has no epic, so append mode creates one. It copies the lone slice's acceptance into the epic as the Definition of Done and leaves the slice's own text unchanged. On GitHub and Jira the type label and Scope line move from the former lone slice to the new epic.

### Parked questions

An interview can park a load-bearing question it cannot resolve, in the epic's `## Parked questions` section. Append mode shows every parked question before the interview branches into new ground. A question this interview resolves has its line deleted, and the new slice's `spec` and `acceptance` become the record. One left unresolved carries forward untouched.

### When append refuses

Append mode refuses, and writes nothing, on any of these signals:

- The store holds a slice `in-progress`, `in-review`, or `blocked`. A run is active elsewhere.
- The scope's run root exists with a ledger stage from `implementing` through `documented`. The chain has not shipped, so appending would add criteria the open pull request never carries.
- The ledger stage reads `shipped` or `closed`, or the scope anchor sits at the store's done status. Either signal alone refuses.

The refusal names the signal and what clears it. There is no override. For a shipped feature nothing clears it: plan the follow-up as a new feature carrying `**Blocked by feature:** #<anchor>`. A `planned` stage is different. The earlier plan run cut the branch, but no slice has run, so appending revises that plan and proceeds.

### Release and build

On an append the release question applies in both directions. **Later** removes a release signal the anchor already carries, so `/superdev:implement` does not build unreleased slices without asking.

Run `/superdev:implement <anchor reference>` as usual. Run init seeds every slice the store reports as merged as `merged` and never dispatches it, so nothing is built a second time.


