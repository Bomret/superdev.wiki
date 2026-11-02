
A discovery conversation settles more than a design. It settles commitments — the sentences that explain
why the design is the shape it is. "The run log is the reason this is a binary and not a `curl`
invocation" is a commitment. It constrains every later decision about what may be cut.

Those sentences are captured today, in the intent `/superdev:brainstorm` writes. They still fail to reach
the decisions later made under them, and the reason is rank rather than capture: a paragraph in an intent
is weighed as one consideration among many, while the invariant register is the artifact
`/superdev:plan` already judges a decomposition against.

## What brainstorm writes

An intent gains a `## Load-bearing commitments` section. Each entry is a pair — the principle, then the
rule it implies:

> **Every call that reaches the service writes a record.** The run log is why this is a binary rather
> than a `curl` invocation, so a slice may not drop it to get smaller.

The pairing is the point. A principle on its own is cheap to invent under the pressure of an empty
field. A principle carrying the rule it implies is harder to fake, and the effort of naming that rule is
itself the test of whether the commitment is load-bearing or a mood.

A discovery that settled no commitment writes no section, and the conversation says so rather than
filling one. Brainstorm still writes nothing durable: the intent is a git-ignored scratch file, and the
section rides it.

## What plan does with one

`/superdev:plan` converts each commitment. It converts the ones an intent handed it, and the ones its own
interview originates — which is the more common source, since a commitment often crystallises as the
generalisation of a pattern of corrections that have not happened yet.

The sort asks what the commitment constrains:

| The commitment | Where it goes |
|---|---|
| A rule about **how the work is done** — how acceptance criteria are written, what a review must cover | An authoring rule. Out of scope, and named out loud as unhandled. |
| A rule about **the system being built** that constrains a later decision, and is cheaply testable | An invariant register entry, its `Check:` naming the proof. |
| The same, where nothing cheaply tests it | An invariant register entry all the same, with `Check: none` and the reason. |
| A commitment that constrains no later decision | A mood. Named out loud with the reason; nothing is written. |

The sort turns on what a commitment *constrains*, not on whether it implies a testable rule. Those come
apart, and the gap is where the original failure would recur: "this tool serves agents, not humans" binds
a hundred decisions and is no single testable rule. Treating untestability as disqualifying would drop
exactly the commitments most worth keeping, which is why `Check: none` exists.

The fourth row is meant to stay nearly empty. It is guidance rather than a check, and nothing enforces
it — a single run cannot see its own sort rate. A plan sorting *every* commitment there has certainly
mis-sorted.

## The authoring-rule row, and why it is a dead end on purpose

superdev's own authoring rules live in its `AGENTS.md`, because superdev is a tool for writing criteria.
A repository building a product mostly produces commitments about that product, which is the register.
superdev can name no equivalent authoring-rules destination in a consuming repository, so it routes
nothing there and says so.

The row exists anyway. Without it, an authoring rule answers "yes, it constrains later decisions" and
lands in the register — in a consuming repository, which is precisely what this feature forbids. Naming
the category is what keeps the deferral honest instead of turning it into a silent mis-route.

## Nothing is dropped in silence

`/superdev:plan` deletes a seeded intent once its content is durably in the slice store. That deletion is
gated: an intent is deleted only when every `Rejected direction` **and** every load-bearing commitment it
carried has a durable home or a reason said out loud. The gate is the whole enforcement — there is no new
artifact, no new check, and no new stage.

## Related

- Invariant register (`docs/invariants.md`) — where a converted commitment lands.
- ADR 0081 — the decision, and the four directions rejected on the way to it.
- ADR 0077 — the register itself.
