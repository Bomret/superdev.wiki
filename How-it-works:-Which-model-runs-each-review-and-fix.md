superdev sets the model for every subagent it dispatches. A hook refuses a dispatch to a superdev
subagent that names no model.

## The reviews

- **Per-slice correctness review.** On a `full`-tier run, every `behavior` slice gets a slice review
  on `opus`. `mechanical` and `docs` slices get none.
- **Over-engineering pass.** The per-slice pass on a `full`-tier run, and the whole-range pass
  `/superdev:review` runs on its entry review, run on `sonnet`. On a `full`-tier run the per-slice pass runs
  beside the slice's first review. In both, each cut the controller warrants joins the review's fix set as a
  Minor finding (ADR 0138, ADR 0228). The controller warrants a
  recommended cut only when the cut honours the rules your
  repository documents for itself: its `AGENTS.md` or `CLAUDE.md` files, its `docs/agents/`
  configuration, and its invariant register. It names each cut it declines, with the rule the cut would
  break.
- **Scope review.** `final-reviewer` runs on `opus`.

## The fixes

- **Scope fix cycle.** The implementer that fixes the scope review's findings runs on `opus`. A fix the
  controller classifies as mechanical, such as a rename, runs on `haiku`.
- **Per-slice fix loop.** It keeps the mid-tier model, and `haiku` for a mechanical fix.
- **Inline fix.** The implementer that fixes an ad-hoc review's Minor findings runs on `opus`, and on
  `haiku` when every item is mechanical. The re-review continues the review's own `final-reviewer`.

Every fix dispatch asks the implementer to find each sibling surface: another place in its checkout
that states the rule the fix changes, such as a reference, a glossary entry, a comment, or a test. The
implementer brings each one into agreement and reports what it checked and changed. A place outside its
checkout, such as a slice-store issue, is reported, not edited. The `AGENTS.md` files and the knowledge
base are reported unedited too, because the documentation pass owns them. The controller also greps for the rule's key phrase, in its old and new wording, and compares the hits
with that list. A fix report without the checked-and-changed list goes back to the implementer before the
next step.

On a `lite`-tier run, when a review fix cycle lands commits after the inline documentation pass,
superdev clears the record of that pass. `/superdev:document` then runs the full documentation
writer, so the places the fix reported get updated.
