superdev installs as a Claude Code plugin and reads its configuration from one small document per concern under `docs/agents/`. This page covers the install, the `/superdev:setup` interview, the per-operator file setup writes outside the repository, re-running setup, and the upgrade path.

Every document this page names is one `/superdev:setup` writes. You can edit each one by hand later. **Concepts** defines the terms, and **The command chain** describes which command reads which document during a run.

## Install

superdev ships as a single-plugin marketplace. The marketplace and the plugin share the name `superdev`, so you install `superdev@superdev`:

```
/plugin marketplace add https://github.com/Bomret/superdev.git
/plugin install superdev@superdev
```

The marketplace pins the latest release tag, so an install copies released code and never unreleased work on `main`. To hack on the plugin, clone the repository and start Claude Code with `claude --plugin-dir ./plugin` from the clone's root. That loads the clone's own files for the session. A session started in the clone without `--plugin-dir` runs the installed release instead. When that release's version differs from the clone's, a `SessionStart` hook shows a notice naming both versions. The notice offers three remedies: load the working tree, bring the install up to date, or update the clone. An installed release older than the first release carrying this check gives no notice. Adding the clone as a marketplace installs the release tag, not the clone's files. `/plugin list` and `/plugin details superdev@superdev` show what is installed. The install is verified on Claude Code v2.1.237. No lower bound is claimed, because none has been tested.

Claude Code provides `node` for the hooks. The chosen backends need their own CLI or token: `gh` for GitHub, a `tea` login for a Forgejo host, or a Jira token in an environment variable. Then run `/superdev:setup` once in each repository you use superdev in.

## Run setup

`/superdev:setup` is an interview, not a script. It explores the repository first: `git remote -v`, an existing `docs/agents/`, `CLAUDE.md` or `AGENTS.md`, build manifests, and deploy scripts. Then it asks one decision at a time, with a proposed default inferred from what it found. Each alternative states what choosing it saves. The decisions:

- **Slice store.** Where slices and plans live: GitHub Issues, Forgejo or Codeberg Issues, Jira, or another tracker you describe in prose. GitHub and Jira ask for the name of the token environment variable, never the secret. GitHub and Jira also ask for the type-label prefix, `type:` by default, which makes the one label each scope anchor carries for its change type, such as `type:fix`. Setup refuses an empty prefix, because the `docs` type label would then equal the `docs` test-applicability label, and any prefix under which a type label would equal another superdev label. Forgejo asks for no token and checks for a `tea` login whose URL matches the host. Jira and other trackers also map their status workflow onto superdev's lifecycle. A Jira map records one status name per lifecycle status and no transition id, because each move resolves its transition from the target status when it runs. Every issue backend records how a ticket is released and who owns the created issues (the assignee, below). Written to `docs/agents/issue-tracker.md`.
- **Code host.** Where the scope branch is pushed and the pull request opens: GitHub (`gh`), Forgejo (`tea` plus `jq`), or other. Setup confirms the default pull request posture (`draft`, `ready`, or `push-only`) and the base branch. Written to `docs/agents/code-management.md`.
- **Documentation.** The in-repo convention, by default an `AGENTS.md` hierarchy, and the writing standard the doc agents apply: `controlled`, a path to your own style guide, or `none`. Setup also offers the markdown directories the default tree does not reach as an `## Audit set`. Written to `docs/agents/documentation.md`. **Documentation and knowledge base** covers the standard.
- **Knowledge base.** Optional: Confluence or another remote wiki, local markdown under `docs/kb/`, or none. A knowledge base gets its audiences, its language, and an agreed outline. A remote backend also gets a backend command contract (`find`, `read`, `create`, `update`, `delete`), and setup probes the `find` template before it writes the section. Written to `docs/agents/knowledge-base.md`. **Guide: Publish to the knowledge base** covers publishing.
- **Verification.** The full test command, the focused one, an optional timing command, and the CI checks that together run the full suite, if any: setup proposes the names your code host reports for the latest pull request, and records `none` where CI runs only part of the suite. Written to `docs/agents/verification.md`. **Guide: Scope the test runs** covers the whole decision.
- **Toolchain.** Detected rather than asked. The next section describes the scan. Written to `docs/agents/toolchain.md`.
- **Deployment.** One posture for the whole repository: `none`, `manual`, or `auto`. Setup proposes `manual` and never proposes `auto`. Under `manual` or `auto` it offers the deploy scripts it found as candidate targets. For each confirmed target it asks the name, the deploy command, and a read-only way to verify it. Written to `docs/agents/deployment.md`. **Guide: Deploy after the merge** covers what reads it.

Setup shows a draft of every document and of the `## Agent skills` block before writing. The block states the
project's rules in full, one section per topic, and names the document each rule comes from. A coding agent that reads
only the root instruction file can work from it. The documents under `docs/agents/` own every rule, and the block is a
copy that setup and the doc pass correct from them. The block goes into `AGENTS.md`, or into `CLAUDE.md` or
`.claude/CLAUDE.md` where that file is the only one, and setup asks which to create when neither exists. Where Claude
Code reads a Claude file that does not import the `AGENTS.md` holding the block, setup offers to add the import line.
The documents and the block name no superdev command, script, or path (**Documentation and knowledge base**). When it found no `AGENTS.md` hierarchy, it points at `/superdev:document`, whose bootstrap mode seeds one from the code.

One trust boundary applies: `/superdev:implement` executes slice specifications from the store as build instructions. Keep write access to the tracker, or to the type label, restricted to trusted authors.

## Toolchain discovery

Setup scans for build and package manifests (`package.json`, `*.csproj`, `pom.xml`, `pyproject.toml`, `Cargo.toml`, `go.mod`, a `Makefile`, and others), formatter and linter configs, and style prose such as `CONTRIBUTING` or a coding-guideline section in `AGENTS.md`. From the scan it proposes a profile, one section per workspace in a monorepo:

- The package manager.
- Each build, lint, format, and release command, described by intent rather than by name alone.
- A component whose purpose setup cannot infer. Setup asks what it is for, and your answer becomes its description.
- A formatter or linter config no command runs, noted as not wired. This is a coherence check only. Setup never grades a tool's configuration.
- The `test` entry, which points at `docs/agents/verification.md` instead of restating the command.

The profile records pointers, not copied rules, so the config files stay the source of truth. A repository with no manifest, no config, and no style doc gets no `toolchain.md`. Any detection at all writes one.

The `implementer` reads `toolchain.md` when present and uses the recorded package manager and commands instead of running its own discovery. The `final-reviewer` checks that a change honors the recorded tooling. `/superdev:plan` and `/superdev:implement` suggest `/superdev:setup` when the file is absent while build manifests exist. That suggestion does not block.

On a re-run, setup re-scans and reconciles the file: it adds new tooling, updates changed tooling, and drops removed tooling. It keeps your confirmed descriptions of components that still exist, and asks again only about a newly unclear component.

## Operator configuration

Some of what superdev needs identifies you, not the repository. That value lives in `.superdev/info.json`, one key per backend role:

```json
{
  "issue-tracker": { "assignee": "bomret", "displayName": "Stefan Reichel", "siblings": { "payments-api": "/home/you/src/payments-api" } }
}
```

`assignee` is the account every issue `/superdev:plan` creates is assigned to, the epic and each slice. Its format is the store's own: a login on Forgejo or GitHub, an `accountId` on Jira. Setup proposes the identity your API token belongs to and accepts a different account, which matters when a shared or bot token files the issues. `"none"` creates the issues unassigned. Setup also writes `displayName`, the name the store holds for that account, so the file names a person rather than a login or an `accountId`. Issues are assigned by `assignee` alone, and a re-run of setup adds a missing name without a question.

On a Jira store with a Repository component, setup also asks which other repositories share the Jira project, your sibling repositories. It lists the project's components, proposes `<parent of this checkout>/<component>` as each sibling's checkout, and accepts a path only when it is a git checkout whose `docs/agents/issue-tracker.md` names the same Jira base URL, the same project key, and that sibling's component. The components go into this repository's `docs/agents/issue-tracker.md`, and the absolute paths go into the file as `siblings`, a map from component to path. `none` records that the repository has no siblings, so a re-run asks nothing. Setup reads a sibling checkout and writes nothing into it.

Tokens stay out of the file. They stay in environment variables, and `docs/agents/issue-tracker.md` records only the variable's name. Anything the team shares (the store, the labels, the release signal) is repository configuration and belongs in `docs/agents/`.

`.superdev/` is git-ignored, so the file is untracked by construction. A repository several people maintain then records none of them. A fresh clone has no `info.json`, so you configure it again per checkout, or you skip it. With no file, no key, or no `assignee`, superdev resolves the token's own identity and assigns that. Malformed JSON, or an empty `assignee`, falls through to the same identity and is reported once per run, naming the file. A plan never loses its issues to a bad `info.json`.

A repository configured before this file existed carries an `Assignee:` bullet in `docs/agents/issue-tracker.md`. Nothing reads it. `/superdev:plan` reports it once per run. Move the identifier into `.superdev/info.json` and delete the bullet.

## Re-run setup

A plain re-run on a configured repository reconciles each document with its seed, the plugin's template for that
backend. A seed gap is a seed section the document lacks, or a seed rule a matched section lacks or contradicts. A
newer release reaches your documents this way. Setup offers each gap on its own, with the document's text beside the
seed's, and three choices:

- **Apply.** The section or rule goes in at its seed position. Every other section keeps your text.
- **Record as a seed deviation.** Setup asks for your reason and writes a dated bullet into the document's `## Seed deviations` section. The gap is never offered again.
- **Leave for later.** Nothing is written, and the gap is offered next time.

A re-run also offers these changes, each with the same three choices:

- **Tool names.** The changes that only replace a superdev command, script, or path with plain words come as one diff
  per file, before that file's gaps. A rule that differs in more than such a name is a gap of its own.
- **Moved rules.** A rule your store document still states in full, although superdev's shared contract states it,
  is offered for removal on its own. Record a deviation to keep your wording.
- **The Agent skills block.** After the documents, setup offers each part of the block that disagrees with them, lacks
  a statement, or holds a tool name. On a block in a Claude file beside an `AGENTS.md` that holds none, setup offers to
  move it into `AGENTS.md`. Where each of the two files holds a block, it offers to merge them. Where the block stands in
  `AGENTS.md` and your Claude file does not import it, setup offers to add the import line.
- **The target-architecture marker.** A `docs/architecture.md` marked `superdev: architecture` gets the marker
  `document: target-architecture`. Until then the file counts as no target.

Commit the result together, and check that everyone who runs superdev on the repository has a release that knows the
reworded documents. An older release looks for calls in them that they no longer state.

Nothing is written for a gap without your choice. A deviation bullet that names no rule in the current seed is a stale deviation, offered with **Drop** or **Keep**. A backend switch writes the new seed fresh. `toolchain.md` keeps the reconcile rule above. The knowledge base's `## Commands` section shows the delta and keeps your template for each verb unless you replace it.

`/superdev:setup check` runs the same comparison read-only. It reports each document as absent, present and consistent, or present and drifted. Drift is a fact the repository no longer supports: a command the manifest no longer defines, or a recorded remote that no longer matches `git remote -v`. The report lists the seed gaps and names the plugin version it compared against. It also judges the `## Agent skills` block part by part against the documents, and names each tool name left in the block and under `docs/agents/`. It writes nothing and queries no remote.

## Upgrade

`/superdev:upgrade` runs `claude plugin marketplace update superdev` and `claude plugin update superdev@superdev`, reports each command's output, and tells you to run `/reload-plugins` to load the new version. Restart Claude Code if the new version does not load after the reload. The update command is idempotent, so running it on a current install changes nothing.

superdev is a third-party marketplace, so auto-update is off by default. The manual equivalent:

```
/plugin marketplace update superdev
/plugin update superdev@superdev
/reload-plugins
```

Refreshing the catalog alone upgrades nothing. For a hands-off setup, open `/plugin`, then **Marketplaces**, then `superdev`, then **Enable auto-update**. A `SessionStart` hook prints a one-line notice when a newer version is published. It checks at most once a day and stays silent offline. After an upgrade, re-run `/superdev:setup` to see the seed gaps the new release added.
