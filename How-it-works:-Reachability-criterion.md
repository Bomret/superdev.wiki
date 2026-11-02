Every plan superdev writes answers one question before anything is built: how does a user reach this
feature? The answer lives in the feature's Definition of Done as a criterion led by the word
`Reachable:`.

## The problem it solves

A feature can pass every gate and still be dead code. The service is written and unit-tested, the
application's composition root never registers it, and nothing injects it. The test suite is green,
because a unit-tested unregistered service is green. The per-slice review checks the slice against a
specification that never mentioned the wiring. The whole-scope review checks that the slices fit
together, which they do.

Nobody learns the feature is unreachable until somebody tries to use it.

## What the criterion looks like

It names the entrance as an interface — an endpoint, a command, a screen — never a file path and never a
test file. The test that proves it is the implementer's choice.

```
- [ ] Reachable: POST /orders (OrderApi) returns 201 and persists the order
- [ ] Reachable: the checkout page's Place Order button calls POST /orders
- [ ] Reachable: orders.proto generated client, both sides compile
- [ ] Reachable: none — published SDK, consumers are external
```

`Reachable: none` is a real answer, and it carries its reason. A library whose consumers live outside the
repository has no in-repo entrance and should not invent one. Writing the reason down is what separates
that deliberate choice from the oversight this criterion exists to catch.

## When it applies

Every feature carries the criterion, on every change type. Only a behaviour-preserving refactor answers
`none — entrance unchanged`.

A prose feature is a skill, a reference, or a checklist entry, and it names the surface that reaches the
running system as its entrance. That surface is a skill step that runs, a reference some other
surface reads, or a checklist section a named agent applies. That is how prose reaches anything at all. A
reference nobody routes to is dead code in exactly the sense this criterion exists to catch.

A feature with no in-repo consumer still answers `Reachable: none` and states that reason. The rule
stays uniform, so `/superdev:plan` never has to judge whether it applies. That judgment is where the
previous conventions drifted.

A feature with a single slice carries the criterion in that slice's acceptance criteria, since those
already serve as its Definition of Done. Extending a feature with `/superdev:plan`'s append mode adds a
further `Reachable:` criterion for the extension.

## What it changes about planning

Where the entrance is not yet reachable, making it reachable becomes one of the plan's slices. In a
monorepo that slice often belongs to a different workspace than the feature itself: a library gains
behaviour, and the application that consumes it gains the call.

## Its limits

The criterion covers an orphan inside one process, where the composition root never registers the symbol.
It does not see across a process boundary. An endpoint no client calls, or a message no producer sends,
leaves both suites green and both entrances tested. The consuming side's own slice is what covers that
case, and a schema both sides generate from covers it at no cost.

For a feature whose plan never got the criterion, the whole-scope review is the backstop: its checklist
names **orphan production symbol** — a new production symbol with no non-test reference, no registration,
and no route.
