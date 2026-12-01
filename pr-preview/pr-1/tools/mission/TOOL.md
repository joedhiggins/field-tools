# Mission collection

**Who:** Field observers logging mission events. Reviewers merge session JSON later.

**Role:** Producer (`collector.html`) + consumer (`review.html`).

**Schema:** `{ schemaVersion: 2, missionId, meta, recentContacts, events, updatedAt }`

- **meta:** `dataCollector`, `date`, `team`, `mission`, `observedUser`, `role`
- **events:** `quick_note`, `communication`, `geofence_alert`, `route_point`, `tech_failure`, `observation`, `pli_issue`, `route_pushed`, `mission_marker`

**Interop:** Reviewer flattens each event with parent meta and `sourceFile`. Do not rename fields between collector and review.
