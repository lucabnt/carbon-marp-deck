# carbon-marp-deck

Slide decks in the style of the [Carbon Design System](https://carbondesignsystem.com/), written
in Markdown and exported to **PDF** and an **editable PowerPoint (PPTX)** file. Use it as a
template by hand, or as an **agent skill** so that a coding agent (Claude Code, Codex, Copilot…)
writes the deck from a brief.

Decks are rendered with [Marp](https://marp.app/), a tool that turns Markdown into slides.
The look comes from Carbon's open-source *tokens*: the published values for colours, type
sizes and spacing. Example renders: [`examples/pdf/`](examples/pdf/).

> [!IMPORTANT]
> **Unofficial.** A community project built only on open-source Carbon material. It is not
> affiliated with or endorsed by the Carbon Design System project. Use it for informal decks
> (team syncs, demos, drafts), not for material that must follow a reviewed corporate template.

## Quick start

Needs Node.js 18+, Python 3.9+ and Chrome or Edge ([details](#requirements)).
On macOS and Linux use `python3` where `python` is not found.

```bash
git clone https://github.com/lucabnt/carbon-marp-deck.git
cd carbon-marp-deck
pip install -r pptx-export/requirements.txt
python scripts/check_env.py                  # lists anything missing, with the fix

python scripts/new_deck.py "Q3 review" --author "Jane Smith — Staff Engineer"
# edit q3-review/q3-review.md, then:
python scripts/export_deck.py q3-review/q3-review.md --strict --preview
```

You get `q3-review.pdf`, `q3-review.pptx` and one PNG per slide in `q3-review-preview/`,
next to the `.md`. The first export downloads Marp CLI and the converter from npm (network
needed once).

`new_deck.py` creates the deck folder with four starter slides (cover, contents, one content
slide, closing) and the Plex fonts. Options: `--title`, `--footer`, `--out FOLDER`, `--force`.

## Use it with an agent

The repository is an [Agent Skill](SKILL.md): a folder with a `SKILL.md` file of instructions
that agents load when a request matches ("make a deck about…").

**Install.** Clone it into your agent's skills folder, **as a folder named `carbon-marp-deck`**
(the name must match the one in `SKILL.md`):

| Agent | All your projects | One repository |
|---|---|---|
| Claude Code | `~/.claude/skills/carbon-marp-deck` | `.claude/skills/carbon-marp-deck` |
| IBM Bob | `~/.bob/skills/carbon-marp-deck` | `.bob/skills/carbon-marp-deck` |
| OpenAI Codex CLI | `~/.codex/skills/carbon-marp-deck` | see the Codex documentation |
| GitHub Copilot (agent mode, CLI) | `~/.copilot/skills/carbon-marp-deck` | `.github/skills/carbon-marp-deck` |

```bash
git clone https://github.com/lucabnt/carbon-marp-deck.git ~/.claude/skills/carbon-marp-deck
pip install -r ~/.claude/skills/carbon-marp-deck/pptx-export/requirements.txt
python ~/.claude/skills/carbon-marp-deck/scripts/check_env.py
```

- In PowerShell write `$HOME` instead of `~`.
- Start a new agent session afterwards: most agents look for skills at start-up.
- Update with `git pull` inside the folder.
- These folders are set by each agent and can change. If the skill is not picked up, check
  the agent's documentation.
- **Agents without skill support** (Cursor, Gemini CLI, Windsurf…): add this line to the
  agent's rules file (`AGENTS.md`, `.cursor/rules`, `GEMINI.md`…):
  `To create a presentation or slide deck, follow <path-to>/carbon-marp-deck/SKILL.md.`
- **claude.ai**: build the upload with `python tools/build_skill_zip.py` (output in `dist/`)
  and upload it in **Settings > Capabilities > Skills**, with code execution on. Zipping the
  folder yourself does not work: claude.ai accepts at most 200 files. Its sandbox usually has
  no browser, so the agent writes the deck there but cannot export it.

**Ask for a deck** in plain language, or call the skill by name (`/carbon-marp-deck` in
Claude Code and IBM Bob):

> Create a 10-minute deck about our Q3 platform migration for the engineering team.
> Author: Jane Smith — Staff Engineer. Export PDF and PPTX.

The agent asks for what is missing in the brief, writes the slides, exports them, checks
the previews and fixes the deck until the export has no warnings. The full workflow is in
[`SKILL.md`](SKILL.md).

## Requirements

| Tool | Needed for |
|---|---|
| **Node.js 18+** | Running Marp CLI (version pinned in [`package.json`](package.json)) and the PPTX converter |
| **Chrome or Edge** | Rendering the slides. Set `CHROME_PATH` if it is not found |
| **Python 3.9+**, then `pip install -r pptx-export/requirements.txt` | The scripts and the PPTX (`python-pptx`, `Pillow`) |
| **Plex Sans, Serif and Mono** installed (recommended) | The PPTX only. The PDF always uses Plex, because the fonts are bundled in [`assets/fonts/`](assets/fonts/). PowerPoint uses installed fonts only, so every machine that opens the PPTX needs Plex. Free desktop fonts from the official Plex releases |

`python scripts/check_env.py` checks all of these and prints the fix for each missing item.

## Writing a deck

A deck is one `.md` file. Its *front matter*, the block between the first two `---` lines,
holds the metadata and the theme.

- Edit only `title`, `author` and `footer` in the front matter. **Never edit the `style: |`
  block**: it is generated from [`themes/carbon.css`](themes/carbon.css).
- Start each slide with `---` and set its layout with a class: `<!-- _class: lead -->`.
- Copy layouts and components from [`references/components.md`](references/components.md):
  covers, dividers, columns, cards, KPIs, bar and custom charts, meters, roadmaps, flows,
  tables, quotes and more.
- Leave an empty line after an opening `<div …>` and before `</div>` when Markdown goes inside,
  otherwise it shows as plain text.
- Put speaker notes in an HTML comment, `<!-- … -->`. They become the PowerPoint notes.

| Look for | In |
|---|---|
| A snippet for each slide class and component | [`references/components.md`](references/components.md) |
| Every component rendered | [`examples/00-full-showcase.md`](examples/00-full-showcase.md) and its [PDF](examples/pdf/00-full-showcase.pdf) |
| Design rules, Carbon tokens, where the template departs from Carbon | [`references/style-guide.md`](references/style-guide.md) |
| A complete deck to copy by hand | [`template.md`](template.md) |

**Live preview in VS Code.** Install [Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode)
and set `"markdown.marp.html": "all"` in the workspace settings, otherwise the preview drops the
inline styles that charts need. Use it for decks you trust: unlike the export, the preview
does not filter the HTML.

### Pictograms

1,429 Carbon pictograms are included. Find one by keyword, then reference it by name:

```bash
python scripts/pictograms.py search cloud security
```

```html
<img src="assets/pictograms/svg/cloud.svg" class="pictogram" alt="">
```

The export copies the pictograms a deck uses into the deck folder. Colours and sizes:
[`assets/pictograms/README.md`](assets/pictograms/README.md).

## Export

```bash
python scripts/export_deck.py my-deck/my-deck.md --strict --preview
```

The command first checks the deck for common mistakes (*lint*), then writes the PDF, the PPTX
and the previews next to the `.md`. Messages give the slide and line: `slide 3 (line 120): …`.

| Option | Effect |
|---|---|
| `--strict` | Every warning fails the export |
| `--preview` | One PNG per slide in `my-deck-preview/` |
| `--pdf-only` (or `--no-pptx`) / `--pptx-only` | Only one of the two files |
| `--reflow` | PPTX text re-wraps as you type in PowerPoint. Use it for decks that will be heavily edited; line breaks may then differ from the PDF |
| `--pdf-notes` | Speaker notes as PDF annotations |
| `--outdir DIR` | Write the outputs elsewhere |

**About the PPTX.** Every box is a native shape and every text an editable text box, at the
same position and with the same line breaks as the PDF. Pictograms become pictures. Tables
are made of separate shapes, not PowerPoint tables. Video, iframes and text drawn by CSS are
not exported and are reported as warnings. How it works: [`pptx-export/README.md`](pptx-export/README.md).

**PDF without Python**, from the repository folder:

```bash
npx --yes @marp-team/marp-cli@4.5.1 --no-stdin my-deck.md --pdf --config-file themes/marp.config.json --allow-local-files
```

Keep `--config-file`: without it Marp silently drops the inline styles, and charts, meters and
roadmaps render empty.

## Common problems

| Problem | Fix |
|---|---|
| `--strict` fails on a new deck with `placeholder text left` | Replace the starter text (`Subtitle`, `First topic`…), or export without `--strict` while drafting |
| Markdown shows as text (`**x**`, `###`) | Add an empty line after the opening `<div>` |
| HTML shows as text on a slide | That tag or attribute is not allowed (see [Security](#security)): use a documented component |
| Images missing | Keep `assets/` next to the `.md`; reference images with paths relative to it |
| `remote resource not loaded` | Download the image next to the deck and reference the local file |
| Unknown pictogram | The export suggests the closest names; or run `scripts/pictograms.py search` |
| `No Chrome/Edge found` | Install one, or set `CHROME_PATH` to its executable |
| `npx` not found | Install Node.js 18+ |
| `python-pptx` missing | `pip install -r pptx-export/requirements.txt` |
| PPTX export fails, PDF is needed now | `--pdf-only`; then run `npm ci` in `pptx-export/dom` and read the error (often a proxy) |
| The PPTX shows another font | Install the Plex desktop fonts on the machine that opens it |

More cases for the PPTX converter: [`pptx-export/README.md`](pptx-export/README.md#troubleshooting).

## Examples

| Deck | Shows | Renders |
|---|---|---|
| [`00-full-showcase.md`](examples/00-full-showcase.md) | every layout and component | [PDF](examples/pdf/00-full-showcase.pdf) · [PPTX](examples/pptx/00-full-showcase.pptx) |
| [`01-title-slides.md`](examples/01-title-slides.md) | covers, contents, dividers, backup, closing | [PDF](examples/pdf/01-title-slides.pdf) · [PPTX](examples/pptx/01-title-slides.pptx) |
| [`02-two-column.md`](examples/02-two-column.md) | two and three columns | [PDF](examples/pdf/02-two-column.pdf) · [PPTX](examples/pptx/02-two-column.pptx) |
| [`03-cards.md`](examples/03-cards.md) | cards and colour accents | [PDF](examples/pdf/03-cards.pdf) · [PPTX](examples/pptx/03-cards.pptx) |
| [`04-kpi-and-metrics.md`](examples/04-kpi-and-metrics.md) | KPIs, tags, bands | [PDF](examples/pdf/04-kpi-and-metrics.pdf) · [PPTX](examples/pptx/04-kpi-and-metrics.pptx) |
| [`05-flow-diagrams.md`](examples/05-flow-diagrams.md) | flows, nodes, arrows | [PDF](examples/pdf/05-flow-diagrams.pdf) · [PPTX](examples/pptx/05-flow-diagrams.pptx) |
| [`06-tables-and-quotes.md`](examples/06-tables-and-quotes.md) | tables, quotes, footnotes | [PDF](examples/pdf/06-tables-and-quotes.pdf) · [PPTX](examples/pptx/06-tables-and-quotes.pptx) |
| [`07-process-diagrams.md`](examples/07-process-diagrams.md) | process steps, pictograms | [PDF](examples/pdf/07-process-diagrams.pdf) · [PPTX](examples/pptx/07-process-diagrams.pptx) |
| [`08-bar-charts.md`](examples/08-bar-charts.md) | bar charts: simple, stacked, grouped | [PDF](examples/pdf/08-bar-charts.pdf) · [PPTX](examples/pptx/08-bar-charts.pptx) |
| [`09-meters-and-roadmaps.md`](examples/09-meters-and-roadmaps.md) | meters, targets, roadmap | [PDF](examples/pdf/09-meters-and-roadmaps.pdf) · [PPTX](examples/pptx/09-meters-and-roadmaps.pptx) |
| [`10-progress-and-statements.md`](examples/10-progress-and-statements.md) | progress, statement and quote slides, diverging bars, do / don't | [PDF](examples/pdf/10-progress-and-statements.pdf) · [PPTX](examples/pptx/10-progress-and-statements.pptx) |
| [`11-custom-charts.md`](examples/11-custom-charts.md) | line, area, scatter, dumbbell, slope, donut, heatmap | [PDF](examples/pdf/11-custom-charts.pdf) · [PPTX](examples/pptx/11-custom-charts.pptx) |

## Security

The export renders the deck in a browser, so it only allows the HTML the components need
(the *allowlist* in [`themes/marp.config.json`](themes/marp.config.json)): scripts, iframes and
event handlers are removed. Local images a deck references end up in the PDF and PPTX, so export
only decks you trust. Details and how to report a vulnerability: [`SECURITY.md`](SECURITY.md).

## Contributing

Where each kind of change goes and which checks to run: [`CONTRIBUTING.md`](CONTRIBUTING.md).
Changes by version: [`CHANGELOG.md`](CHANGELOG.md).

## Licence and trademarks

[Apache License 2.0](LICENSE); see also [`NOTICE`](NOTICE).

| Material | Licence |
|---|---|
| Theme, scripts, exporters, template, examples, docs | Apache-2.0 |
| Carbon pictograms (`assets/pictograms/svg/`) and token values | Apache-2.0, © the Carbon Design System contributors ([`LICENSE-CARBON`](assets/pictograms/LICENSE-CARBON)) |
| Plex fonts (`assets/fonts/`) | SIL Open Font License 1.1 ([`LICENSE-OFL.txt`](assets/fonts/LICENSE-OFL.txt)), Reserved Font Name "Plex", bundled unmodified |
| Marp CLI, puppeteer-core, python-pptx | Their own licences; installed, not bundled |

Carbon, Plex, IBM Bob, Claude, Claude Code, OpenAI Codex, GitHub Copilot and other names are
trademarks of their respective owners. They are mentioned only to describe compatibility; no
affiliation or endorsement is implied.
