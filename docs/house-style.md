# House Style: Lightweight Field Tools

Conventions for this family of small, single-file web tools. Default unless a project explicitly calls for something else.

## 1. Core philosophy

- **Cheapest reasonable architecture wins.** Single-purpose, low-traffic tools for a small team, not production SaaS. Avoid backends, databases, and hosting complexity unless the task needs server-side state shared in real time.
- **Static-first.** Single self-contained HTML file (embedded CSS + JS, CDN only if needed). No build step, no server, no auth.
- **Local-first data.** The device/browser is the source of truth during use. Export/import (JSON, CSV) is the interoperability layer — not live sync.
- **Producer → consumer.** Capture tools vs review/merge/analyze tools. Fit one role cleanly unless there is a good reason to combine them.

## 2. Hosting and deployment

- GitHub Pages is the default host.
- One repo holds multiple tools as sibling folders under `tools/`. The hub (`index.html`) reads `tools/catalog.json`.
- Primary client is **Android Chrome**, mobile-first. Desktop is secondary unless stated.
- Avoid relying on `localStorage` if the tool might be iframed. Prefer in-memory state + explicit export; use `localStorage` only on the hosted site, always with export as a safety net.
- `file://` on Android Chrome is unreliable. Host at a real HTTPS URL.

## 3. Data model

- Every export includes `schemaVersion` at the top level.
- **Metadata vs events:** `{ meta: {...}, events: [...] }`.
- **Tri-state for “not applicable.”** Use `true` / `false` / `null`. Document what `null` means. Never treat `null` as `false` when aggregating.
- **Consistent field names** across a collector and its reviewer.
- **Flatten-with-context** when merging: attach parent meta to each child record.
- Keep `sourceFile` (or equivalent) on merged records.

## 4. UI/UX

- Minimal chrome after first-use. Compact status bars, not decorative headers.
- Buttons over dropdowns for 2–5 options when speed matters.
- No forced defaults on ambiguous fields. Leave visually unset until chosen.
- Progressive disclosure for conditional fields.
- 44px minimum touch targets, mobile-first, single-column forms unless there is a strong reason otherwise.
- Cut decorative copy on working screens.

## 5. Producer workflow

1. Clarify data and natural categories.
2. Design JSON schema first.
3. Build mobile UI around fast entry.
4. Autosave + JSON export + CSV export.
5. JSON import to restore/continue a session.

## 6. Consumer workflow

1. Accept multiple producer files (drag-and-drop + file picker).
2. Flatten records with parent metadata and provenance.
3. Sort by timestamp by default.
4. Filters for dimensions that matter; respect tri-state.
5. Export everything and export the filtered view, JSON and CSV.
6. Plain sortable table until visualization is a proven need.

## 7. When to add a backend

Only when static/local-first cannot satisfy a real requirement (live multi-user updates, device-loss risk that export cannot cover). Until then, zero backend.

## 8. Documentation

For every new tool, a short `TOOL.md`: purpose, who uses it, field meanings (especially tri-state and conditionals), how it interops with other tools.
