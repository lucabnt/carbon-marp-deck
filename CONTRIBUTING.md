# Contributing

Contributions must use only open-source material (Carbon tokens and assets under Apache-2.0,
the Plex fonts under the OFL). Do not add logos, brand assets or content from proprietary
templates.

## Setup

```bash
pip install -r pptx-export/requirements.txt
python scripts/check_env.py            # Node.js 18+, Chrome or Edge, Python packages, fonts
```

`tools/build_pictograms.py` also needs `pip install pyyaml pymupdf`.

## Repository layout

The layout follows the Agent Skills conventions: what an agent runs is in `scripts/`, what it
reads on demand in `references/`, the files it uses in `assets/`. Maintainer-only files are in
`tools/` and `tests/`.

```
SKILL.md                 agent workflow and content rules
template.md              reference deck; new_deck.py copies it
themes/carbon.css        the theme: single source, embedded into every deck
themes/marp.config.json  allowlist of the raw HTML a deck may use
references/              components.md (snippets), style-guide.md (design and tokens)
assets/                  fonts/ (Plex), pictograms/ (SVG, catalog.csv)
scripts/                 check_env, new_deck, export_deck, lint_deck, pictograms, sync_css;
                         toolchain.py holds the pinned Marp CLI and the browser search
pptx-export/dom/         PPTX converter (see pptx-export/README.md)
examples/                example decks, with pdf/ and pptx/ renders (tracked in git)
tools/                   build_examples, check_examples, check_fidelity, build_pictograms,
                         build_skill_zip, pictogram_exclude.txt
tests/                   converter-cases.md, no-notes.md, baseline.json
```

## Where to make a change

| Change | Edit | Then run |
|---|---|---|
| Colours, type, spacing, components | [`themes/carbon.css`](themes/carbon.css). Take every value from a Carbon token and name the token in a comment | `python scripts/sync_css.py`, then `python tools/build_examples.py` |
| Allowed raw HTML | [`themes/marp.config.json`](themes/marp.config.json) | the checks below; explain the need in the pull request |
| Agent workflow, content rules | [`SKILL.md`](SKILL.md). Keep it short: details go in `references/` | — |
| Snippets, design reference | [`references/`](references/) | — |
| A new component | the CSS, a snippet in `references/components.md`, the style guide, an example, and lint rules in `scripts/lint_deck.py` if it can be misused | everything below |
| PPTX converter | [`pptx-export/dom/`](pptx-export/dom/) | the checks below, and `tools/check_fidelity.py` if you have PowerPoint |
| Pictogram library | [`tools/pictogram_exclude.txt`](tools/pictogram_exclude.txt), or `CARBON_VERSION` in [`tools/build_pictograms.py`](tools/build_pictograms.py) | `python tools/build_pictograms.py` (see [`assets/pictograms/README.md`](assets/pictograms/README.md#regenerate-maintainers)) |
| A departure from Carbon | the code, plus the reason in [Divergences from Carbon](references/style-guide.md#11-divergences-from-carbon) | — |

`sync_css.py` copies `themes/carbon.css` into the `style:` block of `template.md` and of every
example. `npm run build`, `npm run check` and `npm run doctor` are shortcuts for
`build_examples.py`, `check_examples.py` and `check_env.py`.

## Checks

```bash
python tools/check_examples.py             # lint, CSS in sync, PPTX output vs tests/baseline.json
python tools/check_examples.py --no-pptx   # the same without the converter (no browser needed)
python tools/check_examples.py --update    # accept an intended change: review the renders first
python tools/check_fidelity.py             # PPTX vs PDF, slide by slide (Windows + PowerPoint)
python tools/build_skill_zip.py --check    # the claude.ai zip builds and stays under 200 files
```

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs on every push to `main` and every
pull request: syntax of the Python and JavaScript files, the allowlist, the claude.ai zip, and
`check_examples.py` on Ubuntu and Windows.

`check_examples.py` compares, for each slide of the examples and of `tests/converter-cases.md`,
the number of shapes, the speaker notes and the warnings with `tests/baseline.json`. When a
theme or converter change alters them on purpose, look at the regenerated examples, then run
`--update` and commit the new baseline in the same pull request, saying why.

## Pull requests

- One topic per pull request. Describe what changes visually; attach a before/after render for
  theme or converter changes.
- When the rendering changes, regenerate `examples/pdf` and `examples/pptx` with
  `python tools/build_examples.py` on a machine with the Plex fonts installed.
- Add a line to the "Unreleased" section of [`CHANGELOG.md`](CHANGELOG.md).
- Contributions are accepted under the [Apache License 2.0](LICENSE).

Security problems: report them privately as described in [`SECURITY.md`](SECURITY.md), not in an issue.
