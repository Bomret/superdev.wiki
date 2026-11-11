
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
- [Guide: Deploy after the merge](https://github.com/Bomret/superdev/wiki/Guide:-Deploy-after-the-merge): the deploy posture and what ship does under each.
- [Guide: Install and configure](https://github.com/Bomret/superdev/wiki/Guide:-Install-and-configure): install the plugin, run `/superdev:setup`, keep the operator file, upgrade.
- [Guide: Plan a feature](https://github.com/Bomret/superdev/wiki/Guide:-Plan-a-feature): brainstorm, the plan interview, slicing, append mode.
- [Guide: Publish to the knowledge base](https://github.com/Bomret/superdev/wiki/Guide:-Publish-to-the-knowledge-base): send a scope's staged pages to this wiki.
- [Guide: Scope the test runs](https://github.com/Bomret/superdev/wiki/Guide:-Scope-the-test-runs): the full and focused test commands, affected suites in a monorepo.
- [Guide: Ship and wrap up](https://github.com/Bomret/superdev/wiki/Guide:-Ship-and-wrap-up): submit-pr, ship, verify-ship, wrap-up.
- [Guide: Survey the backlog](https://github.com/Bomret/superdev/wiki/Guide:-Survey-the-backlog): what is planned, stuck, waiting, or unbuilt.
- [Guide: Sweep a repository](https://github.com/Bomret/superdev/wiki/Guide:-Sweep-a-repository): one read-only report across code, docs, tests, and config.

## Topics

- [Definition of Done and verification](https://github.com/Bomret/superdev/wiki/Definition-of-Done-and-verification): how criteria get ticked, what verification may touch, and which criteria the doc pass settles.
- [Documentation and knowledge base](https://github.com/Bomret/superdev/wiki/Documentation-and-knowledge-base): how the doc pass keeps docs and the knowledge base true, the writing standard, and topic pages.
- [Planning a feature](https://github.com/Bomret/superdev/wiki/Planning-a-feature): what the plan interview pins down, the criteria every plan carries, and the records a plan reads and writes.
- [Review](https://github.com/Bomret/superdev/wiki/Review): how slices and scopes are reviewed, how findings are fixed, and where the findings a run does not fix go.
- [Scope runs](https://github.com/Bomret/superdev/wiki/Scope-runs): the scope branch and its worktrees, the run root and its lock, run state, the guards, and the run trace.
- [Tests](https://github.com/Bomret/superdev/wiki/Tests): where a run runs your tests, what keeps them cheap and meaningful, and how to audit the suite.
- [The command chain](https://github.com/Bomret/superdev/wiki/The-command-chain): the commands a scope walks, how each offers the next, its message shape, the operator file, and Windows.

One page per subject you look up: what superdev does there, where you meet it, and how to configure it.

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
