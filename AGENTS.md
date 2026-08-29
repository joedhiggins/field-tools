# Agent instructions (field-tools)

You are building small field data-collection tools for a small test team. Cheap architecture wins. Default to a single self-contained HTML file on GitHub Pages.

## Before writing UI

1. If the user (or a test engineer) provided a brief JSON from `brief.html`, follow `.cursor/skills/new-tool-from-brief/SKILL.md`.
2. Otherwise ask for a brief or follow `.cursor/skills/new-producer/SKILL.md` / `new-consumer`.
3. Write the schema and `tools/<slug>/TOOL.md` first. Stop if field names or tri-state meaning are still ambiguous.

## Defaults

- Copy `templates/producer.html` and/or `templates/consumer.html`. Do not invent a new visual language.
- Put the tool in `tools/<slug>/` (`collector.html`, `review.html`, `tool.json`, `TOOL.md`).
- Append the tool to `tools/catalog.json`. Do not add hardcoded links to `index.html`.
- Data shape: `{ schemaVersion, meta, events }` (plus `missionId` / `updatedAt` as in the templates).
- Android Chrome, mobile-first, 44px targets, no forced defaults on yes/no/not-applicable fields.
- JSON + CSV export. JSON import. No backend, auth, bundler, or npm unless the brief requires it.

## Do not

- Collapse `null` into `false` in filters or exports.
- Rename fields between a collector and its reviewer.
- Depend on `file://` as a supported path.
- Treat chrissie-data-hub or ConnectorData as the visual/source template unless the user says this tool is that kind of product.

## Reference implementations

- `tools/radio/` — clean producer/consumer pair (prefer this).
- `tools/mission/` — larger event set, same family.
