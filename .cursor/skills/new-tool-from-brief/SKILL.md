---
name: new-tool-from-brief
description: Create a new field tool family from a brief.html JSON export (kind field-tools-brief). Use when an engineer filled the request form or pasted that JSON.
---

# New tool from brief

## Input

A JSON file with `"kind": "field-tools-brief"`. If the file is missing sections, do not invent event types. Ask only for gaps that would make the schema wrong (unknown record types, unclear yes/no/N/A).

## Map brief → files

| Brief section | Goes to |
|---|---|
| Title, one sentence, who | `TOOL.md` + `tool.json` summary |
| Capture / review / both | which templates to copy |
| Whole-session facts | `meta` fields |
| Repeatable records + per-type fields | `eventTypeDefs` + form renderers |
| Typical session story | acceptance check (you should be able to tap through that story) |
| Looking at data later | consumer filters |
| Out of scope | do not implement |
| Related existing tool | copy field names from that tool when they mean the same thing |

## Steps

1. `schema-contract` → `tools/<slug>/TOOL.md` + example JSON. Slug from the title (lowercase hyphens).
2. `new-producer` if role is producer or both.
3. `new-consumer` if role is consumer or both.
4. Update `tools/catalog.json`. Never add links by editing `index.html`.
5. Save a copy of the brief under `briefs/<slug>.json` so the request is archived next to the tool.

## After HTML exists

Walk the walkthrough in `TOOL.md` as a mental (or browser) pass: session fields first, then each record type in the story, then export JSON that matches the schema.
