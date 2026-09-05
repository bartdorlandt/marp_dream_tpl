# Marp Dream Theme

Marp presentation template with the custom `dream` theme (Dream Networking & Automation branding).

## Requirements (MacOS)

- [Marp CLI](https://github.com/marp-team/marp-cli) — `npm i -g @marp-team/marp-cli` / `brew install marp-cli`
- [Task](https://taskfile.dev/) — `brew install go-task`
- `findutils` for `gfind` — `brew install findutils`

## Layout

| Path            | Purpose                                                   |
| --------------- | --------------------------------------------------------- |
| `<name>.md`     | Slide deck source (Markdown, front matter `theme: dream`) |
| `dream.css`     | The `dream` theme, extends `gaia`                         |
| `template/`     | Backgrounds, logos, QR codes                              |
| `images/`       | Deck-specific images                                      |
| `presentation/` | Build output (PDF / PPTX)                                 |
| `Taskfile.yml`  | Build and serve tasks                                     |

## Usage

Edit the `vars` block in `Taskfile.yml` — `BASE_NAME`, `TITLE`, `KEYWORDS`, `DESCRIPTION`.
`BASE_NAME` selects the source files: every `<BASE_NAME>*.md` in the repo root is built.

```sh
task              # list tasks
task present      # live preview on http://localhost:8080/ (with speaker notes)
task export:pdf   # -> presentation/<name>.pdf (no speaker notes)
task export:pptx  # -> presentation/<name>.pptx (with speaker notes)
```

## Theme helpers

CSS classes provided by `dream.css`:

- `.container` / `.col` — flexbox multi-column slide body
- `.logo-position` — logo top-right
- `.bottom-right` — free element bottom-right
- `.main-name` — speaker name on the title slide
- `.small` — 0.8em text

Blockquotes render italic without quote marks. Page-count pagination is
available as a commented-out rule at the bottom of `dream.css` (needs
`paginate: true`).
