A wiki that cannot nest pages, such as a Codeberg wiki, shows its structure only through links. A page is reachable when its parent page links to it, and that parent is reachable from `Home` the same way. `/superdev:publish-kb` writes that link for you, so a page it publishes never ends up as an orphan.

## What it does

When `/superdev:publish-kb` publishes a page that names a parent, it reads the parent page as it is live on the wiki. If no list item in the parent already links to the page by its title, publish-kb adds the page's link line under the parent's named section, after the last top-level list item there and everything that item carries (nested items, continuation lines, fenced code), or as the section's first list item when the section holds no list, and saves the parent. If the parent already links the page, publish-kb leaves it unchanged. Republishing a page whose link is missing adds it.

Deleting a page removes its link line from the parent. When the parent holds other references to the deleted page, such as a link elsewhere on the page or a list item that carries nested items or fenced code, publish-kb leaves them in place and lists them in its report as **link kept in parent**, so you can remove them by hand.

publish-kb changes only that one line. Every other line of the parent, and its title, stay as they were.

## Where you meet it

In the `/superdev:publish-kb` report. A page that is published but whose link could not be written is reported as **not linked**, with the reason and the fix. For example, the parent has no heading of that name. A delete whose link could not be removed is reported as **not unlinked**. The staged file stays in both cases, and the next `/superdev:publish-kb` run tries again.

`/superdev:plan` and `/superdev:document` stage the parent, the section, and the link line for every page that your knowledge-base outline places under another page.

## How to configure it

Add this bullet to the `## Configuration` section of `docs/agents/knowledge-base.md`:

```
- **Hierarchy:** links
```

Then name, in your outline, the parent page and section of each group of pages, and the link form your wiki uses. Without the bullet, publish-kb nests pages through the backend's own parent field, as it does for Confluence.

The link line's address carries `{sub_url}` as written. publish-kb replaces it with the address the wiki reports for the page, once the page exists, so you never slug a title by hand.

The body format must be markdown. For any other body format, publish-kb sends nothing for a page that names a parent and reports it as **not linked**, or **not unlinked** for a delete. An aggregate page cannot be a parent, because a section patch replaces the links in that section.
