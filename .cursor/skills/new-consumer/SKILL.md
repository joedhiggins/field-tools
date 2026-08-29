---
name: new-consumer
description: Build a review/merge tool that imports producer JSON, flattens events with metadata, filters, and exports JSON/CSV. Use when adding a companion reviewer for a collector.
---

# New consumer tool

## Input

The producer schema (`TOOL.md` + a sample JSON) or a brief that asked for review/merge. Field names must match the producer exactly.

## Steps

1. Copy `templates/consumer.html` → `tools/<slug>/review.html` (same slug as the producer).
2. Set `EVENT_TYPE_LABELS` to the producer’s types.
3. In `rebuild()`, flatten each event with parent `meta` plus `sourceFile`. Copy every field reviewers will filter or export — do not drop tri-state fields.
4. Default sort: timestamp ascending.
5. Filters: type, collector, observed person, role, site/mission, and every tri-state flag. Filter values: Any / Yes / No / N/A. Matching: `null` is N/A, never coerced to `false`.
6. Table: compact, sortable. No charts unless the brief asked.
7. Exports: all rows and filtered rows, JSON and CSV. CSV must include provenance columns (`sourceFile`, session id, meta fields).
8. Update `tool.json` and `tools/catalog.json` with a Review link. Do not hardcode links in `index.html`.
9. Update `TOOL.md` with reviewer behavior.

## Checks

- Multiple files import via picker and drag-and-drop.
- Duplicate same `missionId` + `sourceFile` is ignored or clearly handled.
- Filtered export does not mutate the full dataset.
