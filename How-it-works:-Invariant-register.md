## Definition

The invariant register is the one place a repository states the rules its system may never break. Some
examples: a module loads once, an order total equals the sum of its lines, the domain layer imports no
infrastructure. superdev keeps the register in a single file at a fixed path, `docs/invariants.md`. The
file does not exist until the first invariant crystallizes. Nothing scaffolds an empty one.

## Purpose

A slice built in its own isolated worktree sees that slice and nothing else. Nothing in the plan or the
implement loop otherwise carries a system's standing rules into that isolation. A change can therefore
break one silently while the test suite stays green. The register closes that gap, once `/superdev:plan`
and `final-reviewer` read it.

A Claude Code `.claude/rules/*.md` file, with a `paths:` glob, auto-loads when a matching file is read,
but it only works inside this one harness. It also rots the moment a class moves to another file, because
the rule keeps reading correct while it stops applying. ADR 0077 in the repository's `docs/adr/` holds the full comparison.

## Entry format

```
### INV-0001

Class: architecture
Concepts: Order, OrderLine
Statement: An order total equals the sum of its lines.
Breaks: silently
Check: tests/order-total.test.ts
Symbols: Order.total
Paths: src/domain/order/**
```

- **`Class`, `Concepts`, `Statement`, `Breaks`** are mandatory on every entry. `Concepts` draws on your
  project's own glossary (`CONTEXT.md`). It is the coordinate that survives a rename or a file move,
  which is why the register keys on it rather than on a path.
- **`Symbols` and `Paths`** are optional. Add them when a concrete file or identifier is worth naming for
  precision. A stale one costs precision, not correctness, because `Concepts` still carries the real
  match.
- **`Check`** is required whenever `Breaks: silently`. Name the executable test that proves the
  invariant, or write `none` with the reason nothing cheap exists today. An invariant nobody can test yet
  still gets recorded, rather than staying unwritten in someone's head.

Ids follow the form `INV-NNNN`. Allocate the next one by scanning the register for the highest existing
id and adding one.

## Usage

You never hand-write the whole flow. `/superdev:plan` reads the register during grounding, and decides
which entries a new feature touches. It adds a Definition-of-Done criterion stating the behaviour the
entry protects — never the entry's own id, which belongs to the slice, not the epic — and writes the
invariant's id into the `spec`/`acceptance` of the slice that touches it. This is how an isolated
implementer worktree, which never reads `docs/invariants.md` directly, still sees the rule it must not
break.

`final-reviewer` reads the register itself once a scope's slices are integrated, not only the criteria it
was handed. A broken invariant becomes a review finding, at whatever severity it actually warrants. An
entry counts as covered when an epic criterion states the behaviour it protects, or the touching slice's
`spec`/`acceptance` names its id (ADR 0091 amends ADR 0077). Only when neither holds does the entry get
reported, as a plan-coverage gap. See
ADR 0091 in the repository's `docs/adr/`.

`/superdev:document` checks the register's own bookkeeping after a scope lands. It resolves every
entry's `Paths` glob and `Symbols` reference against the repository, and reports one that matches nothing
by its id. That report never means the invariant itself is wrong, only that its path or symbol drifted.

## Migration from `.claude/rules/`

If your repository still carries a `.claude/rules/*.md` file from before this register, `/superdev:setup
check` reports it and names `docs/invariants.md` as the new home. The move happens by hand, because
`Class` and `Concepts` are mandatory register fields that a path-scoped rule never recorded, so nothing
can convert one automatically. Read the rule, decide its `Class` and the `Concepts` it governs, and add
it as a new register entry.
