When `/superdev:brainstorm` or `/superdev:plan` asks you to choose between options, every option has already been checked. You choose between options that stand. You do not do the agent's research.

## What it does

Before the agent asks a question it composed, it checks each claim an option depends on. A claim about your repository is checked in the repository. A claim about a library, product, or service is checked against its official documentation. An option that fails a check is dropped. A claim that cannot be checked is labeled as an assumption.

A question offers at most two options, and one of them is marked as recommended. When only one option survives, the agent states it in one line with its reason and does not ask. You can object in any later turn. When no option survives, the agent names the failures and asks an open question instead.

## Where you meet it

Before each question, a short paragraph shows the evidence: a file and line, or a documentation link, for each claim, the assumption labels, and the options the agent dropped and why. The option descriptions stay short.

Brainstorm still explores two to four directions, but it offers only the two strongest that survive the checks. When the plan's derive pass finds gaps in the Definition of Done, the agent settles each gap with a reason and shows the result as one proposal. It waits for your confirmation before it slices.

Questions with a fixed set of choices keep that set: new or extend, the release question, the feature to extend, the deploy target, the placement of a defect the plan found, the brainstorm draft choices, and every setup decision.

## How to configure it

Nothing to configure. Unattended runs ask no questions, so the rule applies only to attended interviews.
