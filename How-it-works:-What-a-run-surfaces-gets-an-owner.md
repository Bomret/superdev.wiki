A superdev run meets things its contracts assign to nobody. This feature gives two of them an owner: a
decision about ending a fix loop, and a defect the run met that no slice covers.

## The clean verdict ends the loop

`/superdev:review` runs a fix loop bounded two ways: it repeats until the verdict is clean, or it stops at
the three-strike cap. Neither bound covers the case where the verdict comes back clean and a finding is
still standing — cheap to close, one more cycle away.

A clean verdict ends the loop. A finding still standing becomes a follow-up, not a fourth cycle. The rule
holds attended and unattended alike, so no controller decides it by judging how small the remaining work
looks. Every cap that can be suspended by the runner judging the rest cheap is not a cap: the fourth cycle
anyone ever wants is small, or it would have happened in the first three.

## An observation met gets a record

An **observation** is a real defect a run meets that no slice of it covers and that the scope did not
cause — a flaky test in untouched code, a defect an implementer reports alongside its own slice.

The scope review cannot take it. A reviewer judges the range its own dispatch names, and a finding
carries a severity that implies a gate. Gating a merge on a defect the scope never touched would be
wrong. The controller is the one participant that sees the observation and can hold it, so it is the one
that captures it.

The controller writes a triage record the moment it meets one.

- **At the moment it is met**, never at a handoff. A run that blocks, and a run that is abandoned, have
  already written the record.
- **The record is the only artifact.** No ledger line and no pull-request heading — the record already
  carries the finding, the conditions, the date, the feature label, the scope branch, the anchor, and a
  copy-pasteable `/superdev:plan` line, and it outlives the run.
- **It is recorded, never judged.** No severity, no stage held, no fix loop entered.
- **Capture reads before it writes**, so one defect met many times is one record.
- **Capture blocks no run.** A store defining no triage-record section names no create call: an
  observation met there is reported to the operator once and dropped, never recorded. Every other
  failure is best-effort. A failed or denied read still writes the record, since a duplicate a human
  deletes costs less than losing the observation. A failed or denied create is reported once, and the
  run continues.

## Each answer sits where the controller stands

Four decisions a controller meets already had written answers, in surfaces it was not standing in at the
moment it needed them. Each answer is restated where the controller stands: at the cap, at a
change-type revision, at an unmet Definition-of-Done criterion, and at a release inference. Review reads
each restatement against its source. No test compares the two (ADR 0153).

## The decomposition is re-read against itself

`/superdev:plan` grounds a decomposition by reading files, each opened for one question, and can then
form a proposal a file it already read contradicts. Before the decomposition is presented, every file
opened while grounding it is re-read — against the proposal, not against the question it was opened for.
