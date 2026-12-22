# People biographies

One Markdown file per casualty, named `<id>.md`, where `<id>` matches the `id`
field in `../1976_cape_deaths.json` (e.g. `abduragman-allie`).

## Frontmatter

| Field | Required | Description |
| --- | --- | --- |
| `id` | yes | stable identifier; must match the JSON `id` |
| `name` | yes | full name |
| `born` | no | year or date of birth |
| `died` | no | date of death, ISO `YYYY-MM-DD` |
| `birth_place` | no | place of birth |
| `portrait` | no | image path under `people/images/` |
| `sources` | no | string or list of source references |

The body is free Markdown: headings, lists, links, and images are all supported.

## Example

    ---
    id: abduragman-allie
    name: Abduragman Allie
    died: 1976-09-07
    ---
    Biographical text…
