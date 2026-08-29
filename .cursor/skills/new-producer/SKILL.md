---
name: new-producer
description: Build a new field data collector (producer) HTML tool in this repo from a schema or brief. Use when adding a capture/logging/form tool, not a review dashboard.
---

# New producer tool

## Input

Prefer a `field-tools-brief` JSON from `brief.html`. If you only have chat notes, still produce a schema and `TOOL.md` before HTML.

## Steps

1. Choose a URL `slug` (lowercase, hyphens). Folder: `tools/<slug>/`.
2. Follow `.cursor/skills/schema-contract/SKILL.md`. Write `tools/<slug>/TOOL.md` and a sample export in the note.
3. Copy `templates/producer.html` → `tools/<slug>/collector.html`.
4. Change `<title>`, `STORAGE_KEY` (unique per tool), `createBlankSession()` meta to match the brief’s “whole session” facts.
5. Replace `eventTypeDefs` with the brief’s record types. Wire `renderSpecificFields`, `gatherCurrentFormEvent`, `buildEventSummary`.
6. Use segmented buttons for 2–5 options. Use `renderTriStateSegment` for yes/no/not-applicable. Do not pre-select Yes or No.
7. Keep JSON export/import. Add CSV export if records are tabular enough; JSON is required.
8. Write `tools/<slug>/tool.json` (`id`, `title`, `summary`, `producer`, `consumer` if any, `schemaVersion`).
9. Append the tool to `tools/catalog.json` (id, title, summary, folder, links). Do not edit `index.html` to add links.
10. If the brief asked for a reviewer, continue with `new-consumer`.

## Checks

- Mobile-first, 44px targets, no big marketing header on working screens.
- Conditional fields hidden until their trigger is met.
- `null` vs `false` documented in `TOOL.md`.
