
superdev is a Claude Code plugin that takes a feature from a rough idea to a verified deploy. `/superdev:plan` interviews you until the
Definition of Done is checkable and cuts the work into vertical slices. `/superdev:implement` drives the slices
to merge, and a separate reviewer checks each one. The chain continues through review, document, submit-pr, ship,
verify-ship, and wrap-up, each command printing the next. Beside the chain, superdev audits tests, sweeps a whole
repository, reports the state of every run, and publishes docs to a knowledge base.

This wiki is written for adopters first and maintainers second. The repository's `AGENTS.md` files serve
agents working in the code and are not mirrored here.

## Guides

One page per thing you do with superdev.

- [Guide: Audit tests](https://github.com/Bomret/superdev/wiki/Guide:-Audit-tests): what a test suite costs, ranked.
- [Guide: Check prose](https://github.com/Bomret/superdev/wiki/Guide:-Check-prose): one file, range, or paste against the writing standard.
- [Guide: Deploy after the merge](https://github.com/Bomret/superdev/wiki/Guide:-Deploy-after-the-merge): the deploy posture and what ship does under each.
- [Guide: Install and configure](https://github.com/Bomret/superdev/wiki/Guide:-Install-and-configure): install the plugin, run `/superdev:setup`, keep the operator file, upgrade.
- [Guide: Plan a feature](https://github.com/Bomret/superdev/wiki/Guide:-Plan-a-feature): brainstorm, the plan interview, slicing, append mode.
- [Guide: Profile a run](https://github.com/Bomret/superdev/wiki/Guide:-Profile-a-run): where a scope run's time went.
- [Guide: Publish to the knowledge base](https://github.com/Bomret/superdev/wiki/Guide:-Publish-to-the-knowledge-base): send a scope's staged pages to this wiki.
- [Guide: Scope the test runs](https://github.com/Bomret/superdev/wiki/Guide:-Scope-the-test-runs): the full and focused test commands, affected suites in a monorepo.
- [Guide: Ship and wrap up](https://github.com/Bomret/superdev/wiki/Guide:-Ship-and-wrap-up): submit-pr, ship, verify-ship, wrap-up.
- [Guide: Survey the backlog](https://github.com/Bomret/superdev/wiki/Guide:-Survey-the-backlog): what is planned, stuck, waiting, or unbuilt.
- [Guide: Sweep a repository](https://github.com/Bomret/superdev/wiki/Guide:-Sweep-a-repository): one read-only report across code, docs, tests, and config.

## How it works

One page per mechanism, titled by the behavior you meet. Each says what it does, where you meet it, and how to
configure it.

- [How it works: Blind slice review](https://github.com/Bomret/superdev/wiki/How-it-works:-Blind-slice-review)
- [How it works: Command chain](https://github.com/Bomret/superdev/wiki/How-it-works:-Command-chain)
- [How it works: Content-type lens](https://github.com/Bomret/superdev/wiki/How+it+works%3A+Content-type+lens.-)
- [How it works: Definition of Done ticks](https://github.com/Bomret/superdev/wiki/How-it-works:-Definition-of-Done-ticks)
- [How it works: Derived review criteria](https://github.com/Bomret/superdev/wiki/How-it-works:-Derived-review-criteria)
- [How it works: Design sketch](https://github.com/Bomret/superdev/wiki/How-it-works:-Design-sketch)
- [How it works: Inline documentation on the lite tier](https://github.com/Bomret/superdev/wiki/How-it-works:-Inline-documentation-on-the-lite-tier)
- [How it works: Invariant register](https://github.com/Bomret/superdev/wiki/How-it-works:-Invariant-register)
- [How it works: Load-bearing commitments](https://github.com/Bomret/superdev/wiki/How+it+works%3A+Load-bearing+commitments.-)
- [How it works: Plan visuals](https://github.com/Bomret/superdev/wiki/How-it-works:-Plan-visuals)
- [How it works: Reachability criterion](https://github.com/Bomret/superdev/wiki/How-it-works:-Reachability-criterion)
- [How it works: Response shapes](https://github.com/Bomret/superdev/wiki/How-it-works:-Response-shapes)
- [How it works: Review fix loop](https://github.com/Bomret/superdev/wiki/How-it-works:-Review-fix-loop)
- [How it works: Run state on the scope anchor](https://github.com/Bomret/superdev/wiki/How-it-works:-Run-state-on-the-scope-anchor)
- [How it works: Scope branch topology on a resumed run](https://github.com/Bomret/superdev/wiki/How-it-works:-Scope-branch-topology-on-a-resumed-run)
- [How it works: Scope run-root pruning](https://github.com/Bomret/superdev/wiki/How+it+works%3A+Scope+run-root+pruning.-)
- [How it works: Slice assignee](https://github.com/Bomret/superdev/wiki/How-it-works:-Slice-assignee)
- [How it works: Test cost discipline](https://github.com/Bomret/superdev/wiki/How-it-works:-Test-cost-discipline)
- [How it works: The doc loop](https://github.com/Bomret/superdev/wiki/How-it-works:-The-doc-loop)
- [How it works: Triage records for deferred findings](https://github.com/Bomret/superdev/wiki/How-it-works:-Triage-records-for-deferred-findings)
- [How it works: Unresolved defects](https://github.com/Bomret/superdev/wiki/How-it-works:-Unresolved-defects)
- [How it works: Verification ceiling](https://github.com/Bomret/superdev/wiki/How-it-works:-Verification-ceiling)
- [How it works: What a run surfaces gets an owner](https://github.com/Bomret/superdev/wiki/How-it-works:-What-a-run-surfaces-gets-an-owner)
- [How it works: Writing standard](https://github.com/Bomret/superdev/wiki/How-it-works:-Writing-standard)
- [How it works: Pages linked from their parent](https://github.com/Bomret/superdev/wiki/How-it-works:-Pages-linked-from-their-parent): how a page on a wiki without nesting is linked from its parent
- [How it works: Minor findings are fixed in one sweep](https://github.com/Bomret/superdev/wiki/How-it-works:-Minor-findings-are-fixed-in-one-sweep): how a large plan queues Minor findings and fixes them in one batch.
- [How it works: Each command offers the next one](https://github.com/Bomret/superdev/wiki/How-it-works:-Each-command-offers-the-next-one): at its end, each command asks whether to start the next one, in a new session where the app allows it
- [How it works: Suite reuse across doc commits](https://github.com/Bomret/superdev/wiki/How-it-works:-Suite-reuse-across-doc-commits): a green review result covers later Markdown-only commits, with no further test run
- [How it works: Implement starts on the current remote base](https://github.com/Bomret/superdev/wiki/How-it-works:-Implement-starts-on-the-current-remote-base): every implement run merges the remote base into the scope branch before its first slice
- [How it works: Fail-to-pass run](https://github.com/Bomret/superdev/wiki/How+it+works%3A+Fail-to-pass+run.-): how superdev checks that a change's tests can fail without it
- [How it works: The run trace](https://github.com/Bomret/superdev/wiki/How-it-works:-The-run-trace): the event record of a scope run that reviewers read as evidence
- [How it works: Forgejo wiki knowledge base](https://github.com/Bomret/superdev/wiki/How-it-works:-Forgejo-wiki-knowledge-base): keep the knowledge base in a Forgejo or Codeberg repository wiki
- [How it works: Intent records](https://github.com/Bomret/superdev/wiki/How-it-works:-Intent-records): a ready intent kept in the slice store until a plan settles it.
- [How it works: operator configuration](https://github.com/Bomret/superdev/wiki/How-it-works:-operator-configuration): the settings you keep in `.superdev/info.json`, and why superdev reads no environment variable
- [How it works: A working run stays live](https://github.com/Bomret/superdev/wiki/How-it-works:-A-working-run-stays-live): how a long run keeps its run lock fresh, so no second session takes its scope checkout
- [How it works: What the guards check](https://github.com/Bomret/superdev/wiki/How-it-works:-What-the-guards-check): what merge-guard and tree-guard deny, and how superdev detects an outside edit of a run's ledger
- [How it works: Ad-hoc review fixes Minors inline](https://github.com/Bomret/superdev/wiki/How-it-works:-Ad-hoc-review-fixes-Minors-inline): an ad-hoc review fixes its Minor findings on a fresh branch after one yes.
- [How it works: Which model runs each review and fix](https://github.com/Bomret/superdev/wiki/How-it-works:-Which-model-runs-each-review-and-fix): the model behind every review and fix dispatch.

## Concepts

- [Concepts](https://github.com/Bomret/superdev/wiki/Concepts): the terms you configure or size, one section each.

[Concepts](https://github.com/Bomret/superdev/wiki/Concepts) defines the terms you configure or size: slice store, code host, documentation convention,
knowledge base, toolchain, verification, execution tiers, unattended runs, deploy posture, seed gaps.

## Decisions

Architecture decision records live in the repository at
[docs/adr](https://github.com/Bomret/superdev/tree/main/docs/adr). Pages here cite a decision by its number.

## Compatibility

superdev runs on Claude Code only, which reads its skills, agents, and hooks natively (ADR 0102). Release
`v0.54.1` is the last one that renders superdev for OpenCode or Codex. On either of them, stay on `v0.54.1`.
