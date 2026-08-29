---
name: schema-contract
description: Design or check the JSON contract for a field-tools collector/reviewer pair. Use before building UI, when naming fields, or when versioning an export format.
---

# Schema contract

## Shape

```json
{
  "schemaVersion": 1,
  "missionId": "uuid",
  "meta": {},
  "events": [],
  "updatedAt": "ISO-8601"
}
```

`meta` is once-per-session. `events` is the repeating log. Optional extras (`recentContacts`, etc.) are allowed if they help the collector, but reviewers must still flatten from `meta` + `events`.

## Rules

- **schemaVersion** integer, bump when field meaning changes, not for copy tweaks.
- **Stable names.** If radio uses `observedUser`, a new tool that means the same thing uses `observedUser`, not `user` or `subject`.
- **Tri-state.** Booleans that can be “does not apply” are `true | false | null`. Document `null` in `TOOL.md` (e.g. “alert is null because this event type never has alerts” vs “false because it fired and was missed”).
- **Do not pre-fill false.** Unanswered stays `null` or the field is omitted only if the whole event type does not include it.
- **Timestamps** on events; date on meta is the session calendar date.
- **Ids** on events (`id` uuid) so import/merge and edit can round-trip.
- **Provenance.** Reviewers add `sourceFile` when flattening. Producers do not need it on export.

## Meta vs events (plain test)

If it is true for the whole outing (who is collecting, which site, who is being observed), it is `meta`. If it happens more than once and they would tap a button each time, it is an event.

## Versioning

Keep reading older `schemaVersion` in the reviewer if you can. If not, say so in `TOOL.md` and still accept the current version.

## Output of this skill

A field list in `TOOL.md` and a minimal example JSON (one meta block, two events) before any HTML changes.
