# Contributing a biography

Biographies are Markdown files in `people/`, one per person, named after the
person's `id` from `1976_cape_deaths.json`.

## How it works

1. Find the person's `id` in `1976_cape_deaths.json` (the `id` field, e.g.
   `abduragman-allie`).
2. Create or edit `people/<id>.md`.
3. Add frontmatter and a Markdown body (see below).
4. Commit to `master`.

Everything after the commit is automatic: a GitHub Action bumps the map site's
submodule pointer, which triggers a redeploy on Netlify. The page appears at
`https://1976.webbedfeet.co.za/people/<id>`.

## File format

The file starts with YAML frontmatter between two `---` lines, followed by the
biography in Markdown.

| Field | Required | Description |
| --- | --- | --- |
| `id` | yes | stable identifier; must match the JSON `id` and the filename |
| `name` | no | full name (defaults to the JSON record's name) |
| `born` | no | year or date of birth |
| `birth_place` | no | place of birth |
| `sources` | no | source reference, or a YAML list of them |

Photos and other images go in the Markdown body with normal image syntax
(`![alt text](https://…)`).

## Template

````markdown
---
id: <slug>
name: <full name>
born: 1952
birth_place: Cape Town
sources:
  - South African History Online
---

Write the biography here. You can use **bold**, *italics*,
[links](https://…), lists, block quotes, and images.

## Early life

…

## Death and legacy

…
````

## Add or edit on the web (no local git)

1. In this repo, open `people/`.
2. Click **Add file → Create new file**.
3. Name it `<id>.md` (use the person's `id`).
4. Paste the template and fill it in.
5. Under "Commit changes", select **Commit directly to the `master` branch**.

## Add or edit with git

```bash
git clone git@github.com:pvanheus/1976.git
cd 1976
# create or edit people/<id>.md
git add people/<id>.md
git commit -m "Add biography for <Name>"
git push origin master
```

## Notes

- The `id` must match an existing `id` in `1976_cape_deaths.json` and the
  filename. A page is never generated for an unmatched id.
- `name` is the page title when present; the Markdown body is the biography.
- `born`, `birth_place`, and `sources` are shown on the page when provided.
