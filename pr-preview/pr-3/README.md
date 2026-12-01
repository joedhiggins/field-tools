# Field tools

Lightweight field data-collection and review pages. Static HTML, GitHub Pages, no backend unless a brief truly needs one.

This repo is the family that started as [dcform](https://github.com/joedhiggins/dcform). Existing collectors are copied here under `tools/` so they sit behind one hub.

## For test engineers (request a new form)

You do not need to design screens or JSON.

1. Open **[Request a new tool](brief.html)** on the Pages site (or open `brief.html` locally via a local HTTPS/http server).
2. Fill it in in plain language. Use the help text under each heading. A short story of a typical session is the most useful part.
3. Tap **Download JSON**. Send that file to the person who builds tools (or drop it into a Cursor chat on this repo).

You can save a draft on this device (Export JSON / Import JSON) if you need to come back later.

## For builders (Cursor)

Read `AGENTS.md`. Skills live in `.cursor/skills/`. A completed brief JSON is the input to the `new-tool-from-brief` skill.

## Hosting

GitHub Pages serves this site from the **`gh-pages`** branch at **`/`** (root).

- A push to `main` publishes the site to the root of `gh-pages`. The same workflow can be run by hand (`workflow_dispatch`). It leaves `pr-preview/` in place and rebases onto `gh-pages`, so open previews stay up.
- A pull request from a branch in this repo is published under `pr-preview/pr-<number>/` and that folder is removed when the PR closes. Fork pull requests are skipped. The workflow posts a sticky comment with the preview URL: `https://joedhiggins.github.io/field-tools/pr-preview/pr-<number>/`.
- Production publishes on its own queue, so a preview run cannot cancel it. Preview deploys for one PR share a queue; closing the PR uses a separate queue so a new push cannot cancel the removal. Cleanup waits until that PR's in-flight preview publish finishes, then deletes the folder. If the PR has been reopened, the folder stays. Publishes rebase onto `gh-pages` instead of force-pushing, so the removal only deletes that folder and does not roll back the rest of the site.
- Page links are relative (`tools/catalog.json`, `brief.html`, and the catalog `href`s), so the same files work at the site root and under a preview subfolder.
- Deploys omit `.github`, `.cursor`, `docs`, `briefs`, and `AGENTS.md`. `.nojekyll` is published so Pages serves the HTML as static files.

After the first deploy from `main` creates the `gh-pages` branch, set **Settings → Pages → Deploy from a branch → `gh-pages` / `/` (root)** once. The workflows do not change that setting.

The hub is `index.html`. It reads `tools/catalog.json` — do not hand-edit a link list into the hub when you add a tool. Add a folder under `tools/<slug>/` and a row in `catalog.json` (the Cursor skill does this).

## Layout

```
index.html              Hub (reads catalog.json)
brief.html              Fillable request form for new tools
.nojekyll               Tell GitHub Pages to skip Jekyll
tools/catalog.json      List of shipped tools
tools/<slug>/           One tool family (collector, review, tool.json, TOOL.md)
templates/              Golden-path HTML to copy
.github/workflows/      Deploy main to gh-pages; publish PR previews
.cursor/skills/         Agent workflows
docs/house-style.md     Full conventions
```
