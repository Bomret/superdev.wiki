A Forgejo or Codeberg repository wiki can hold your superdev knowledge base. `/superdev:setup` configures it for you, and `/superdev:publish-kb` publishes to it through your `tea` login.

## What it does

When you pick **Forgejo / Gitea repo wiki** in `/superdev:setup`, setup writes `docs/agents/knowledge-base.md` from superdev's Forgejo seed. It fills in your host and `owner/repo`, and it checks that `tea`, a `tea` login for the host, and `jq` are present. No token environment variable is used.

The configuration declares body-link hierarchy. A Forgejo wiki cannot nest pages, so `/superdev:publish-kb` links each child page from a list in its parent page instead. Create the root page first. A child published before its root lands, but stays staged as not linked until the root exists.

## An empty wiki

A Forgejo wiki that is enabled but holds no pages answers its page listing with "not found". superdev then reads the repository. When the repository shows an enabled internal wiki, the page counts as absent, and `/superdev:publish-kb` creates it. A disabled wiki, an external wiki, or a repository superdev cannot read leaves the page staged, and the report names the cause.

To enable a disabled wiki, run the command the configuration names.

## Existing configurations

If you wrote your Forgejo wiki configuration by hand, `/superdev:setup` compares it with the seed and offers each missing rule, the empty-wiki rule and body-link hierarchy included. Nothing changes until you accept a rule.

Gitea shares the Forgejo wiki API, but superdev has not tested it against Gitea.
