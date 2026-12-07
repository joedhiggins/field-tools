# Payload Evaluation

**Who:** Field observers score sensor and payload systems on an uncrewed surface vehicle (USV). One analyst merges those files later.

**Role:** Producer (`collector.html`) + consumer (`review.html`).

**Schema:** `{ schemaVersion: 1, missionId, meta, activeSystemId, events, updatedAt }`

`activeSystemId` is only a collector convenience (which system is on screen). The reviewer ignores it and flattens `meta` + `events`.

## Session vs system

A file is one collector's working set. Several systems can be open in that file. Collector name stays on `meta`. `meta.date` is only the default copied onto a system when that record is created. After that, each record keeps its own date. Event day and system name live on each event so switching systems does not relabel the others. `meta.event` and `meta.systemName` mirror whichever system was active at the last save. Review uses the event, and falls back to meta only when the event field is empty.

| Paper fact | Field |
|---|---|
| Collector name / initials | `meta.dataCollector` |
| Date | `events[].date` (local calendar date, defaults to today, or to `meta.date` when the record is created). Editable per record. |
| Event: Day 1 Form/Fit or Day 2 Function | `events[].type` is `form_fit` or `function` |
| System / vendor (free text) | `events[].systemName` |

## Events

One event is one system on one event day. The same system on Day 1 and Day 2 is two events (often two files). `events[].id` is stable so a later export of the same record can replace the older row.

`events[].details` holds both days' answers. Switching a system's day hides the other checklist and keeps what was already typed. Exports only fill columns for `events[].type`.

### Day 1 `form_fit`

Pass means the statement is true. Fail means it is not. Not observed means it was not checked or not seen.

| Paper item | Field | Values |
|---|---|---|
| Weight | `details.weight` | text |
| Weight note (optional, for example estimated or includes case) | `details.weightNote` | text |
| Dimensions | `details.dimensions` | text |
| Dimensions note (optional) | `details.dimensionsNote` | text |
| Mounting fit: fits the USV, includes needed mounting hardware, no improvised mounting | `details.mountingFit` | `true` Pass, `false` Fail, `null` Not observed |
| Mounting fit comments | `details.mountingFitComments` | text |
| Power fit: connectors fit, wires are long enough, internal battery present when the system has one | `details.powerFit` | tri-state, same as above |
| Vendor-supplied power requirement | `details.powerRequirement` | text |
| Power fit comments | `details.powerFitComments` | text |
| Fit with other attached systems: enough power if this one is added, enough mounting space if 5 sensors are added in parallel | `details.otherSystemsFit` | tri-state |
| Comments | `details.otherSystemsFitComments` | text |
| No wiring-harness incompatibilities and no incompatibilities with other systems used in parallel | `details.harnessCompat` | tri-state. Pass means no incompatibility |
| Comments | `details.harnessCompatComments` | text |
| Other observations / notes | `details.otherObservations` | long text |
| Test conditions (optional, both days) | `details.testConditions` | long text. Placeholder suggests day or night, weather or sea state, platform or hull ID, deviations, and photo filenames. Copy from the previous record, or apply the open record to every record in the file. |

### Day 2 `function`

| Paper item | Field | Values |
|---|---|---|
| Vendor system description | `details.vendorDescription` | long text |
| Vendor test plan / method | `details.vendorTestPlan` | long text |
| System is user operated, autonomous, or other | `details.operationMode` | `user_operated`, `autonomous`, `other`, or `null` if not chosen |
| Describe other (shown only when Other is selected) | `details.operationModeDetail` | text |
| Comments | `details.operationModeComments` | text |
| During the benchtop demo, operates on its own power without issues | `details.benchPower` | tri-state |
| Comments | `details.benchPowerComments` | text |
| No bugs, glitches, or failures during the demo | `details.noBugs` | tri-state. Pass means none were seen |
| Comments | `details.noBugsComments` | text |
| Does not require additional integration, software, or hardware to operate with the USV | `details.noExtraIntegration` | tri-state. Pass means nothing extra is required |
| Comments | `details.noExtraIntegrationComments` | text |
| Performance against vendor claims | `details.meetsClaims` | `true` Meets, `false` Does not meet, `null` Not observed |
| Comments | `details.meetsClaimsComments` | text |
| Any other relevant vendor explanation | `details.vendorExplanation` | long text |
| Observations and feedback | `details.observationsFeedback` | long text |

## Tri-state

`null` is Not observed. It is not a failure. The collector starts each pass/fail item, and the claims item, on Not observed so a paper checkbox that was never ticked still has a place to live. Nothing starts on Pass or Fail. Filters must not treat `null` as `false`.

`operationMode: null` means the choice was not made. That is separate from Other.

Day 2 fields on a Day 1 row are omitted (blank in CSV), not stored as Not observed. The question was not on that form. Test conditions are on both days.

When a pass/fail item is Fail, or claims are Does not meet, the comments box is highlighted and the form asks for a note. The note stays optional. Saving and export are never blocked.

A record whose date is not today shows a warning. If a Day 1 record and a Day 2 record share a system name (ignoring case and surrounding spaces) and the Day 2 date is not after the Day 1 date, both records show a warning. Warnings do not block saving or export.

## Timestamps

`events[].createdAt` is set once, when the record is created. `events[].updatedAt` changes on each edit of that record. Both are ISO 8601 with the device's local offset, such as `2026-12-01T21:15:00-05:00`. An older export that omits them still imports. Those CSV cells stay blank. A missing `events[].date` falls back to `meta.date` for the Date column only.

## Collector

- On-device draft is `localStorage` key `payloadEvalCollectorV1`. Export is the copy that gets sent in.
- System chips switch the open record. Answers autosave on that device.
- **Export** downloads the whole file. **Export this system** downloads a one-event session for the system on screen (same `missionId` and event `id`).
- **CSV** on the collector uses the same columns as review, with Source file left blank.
- **Import** replaces the on-device session.
- **Night** uses the house dark theme (`payloadEvalTheme` in `localStorage`). Touch targets are at least 44px.

## Review

Flattens each event with parent `meta` and `sourceFile`. Default sort is `timestamp` ascending, then system name.

**CSV shape:** wide, one row per system per event day. The Date column is that record's `events[].date` (or `meta.date` when an older file has no record date). Created and Updated are `events[].createdAt` and `events[].updatedAt`. Test conditions, weight note, and dimensions note are their own columns. Column order is fixed so Excel headers do not shift. Day 1 columns are blank on Day 2 rows and the reverse. UTF-8 BOM, CRLF, every cell quoted. A cell that starts with `=`, `+`, `-`, `@`, or a tab is prefixed with an apostrophe so Excel does not treat it as a formula.

Same `missionId` + `sourceFile` imports once (a newer `updatedAt` replaces that file). The same `missionId` + event `id` from a second filename keeps the newer session and drops the older row.

Filters: event day, collector, system, date, operation mode, and every tri-state including claims. Tri-state choices are Any / Pass / Fail / Not observed (claims: Any / Meets / Does not meet / Not observed). A Day 2 row does not match a Day 1 Not observed filter.

Each results row has a More button. It opens the full record in a dialog: collector, system, event day, date, created and updated times, last saved, source file, and test conditions, then that day's fields. Each check is shown with its Pass, Fail, or Not observed result beside its own comment. Text is not cut off, and line breaks are kept. A long record scrolls inside the dialog, and Close stays on screen. Close it with Close, Esc, or a click on the backdrop. The Notes column stays a 240-character preview. Day 2 items in that preview have a short label (mode, mode note, description, test plan, each check comment, vendor note, and feedback).

This page reads `schemaVersion` 1. It does not read a later version.

## Example

```json
{
  "schemaVersion": 1,
  "missionId": "11111111-1111-4111-8111-111111111111",
  "meta": {
    "dataCollector": "AB",
    "date": "2026-12-01",
    "event": "function",
    "systemName": "Example payload B"
  },
  "activeSystemId": "33333333-3333-4333-8333-333333333333",
  "events": [
    {
      "id": "22222222-2222-4222-8222-222222222222",
      "type": "form_fit",
      "timestamp": "2026-12-01T09:30",
      "date": "2026-12-01",
      "createdAt": "2026-12-01T09:30:00-05:00",
      "updatedAt": "2026-12-01T09:40:00-05:00",
      "systemName": "Example payload A",
      "details": {
        "weight": "4 kg",
        "weightNote": "includes case",
        "dimensions": "30 x 20 x 10 cm",
        "dimensionsNote": "",
        "testConditions": "Daylight, calm water",
        "mountingFit": true,
        "mountingFitComments": "Hardware was in the case.",
        "powerFit": null,
        "powerRequirement": "",
        "powerFitComments": "",
        "otherSystemsFit": false,
        "otherSystemsFitComments": "Not enough open mounts for a parallel set.",
        "harnessCompat": true,
        "harnessCompatComments": "",
        "otherObservations": "Checked in daylight.",
        "vendorDescription": "",
        "vendorTestPlan": "",
        "operationMode": null,
        "operationModeDetail": "",
        "operationModeComments": "",
        "benchPower": null,
        "benchPowerComments": "",
        "noBugs": null,
        "noBugsComments": "",
        "noExtraIntegration": null,
        "noExtraIntegrationComments": "",
        "meetsClaims": null,
        "meetsClaimsComments": "",
        "vendorExplanation": "",
        "observationsFeedback": ""
      }
    },
    {
      "id": "33333333-3333-4333-8333-333333333333",
      "type": "function",
      "timestamp": "2026-12-01T21:10",
      "date": "2026-12-02",
      "createdAt": "2026-12-02T21:05:00-05:00",
      "updatedAt": "2026-12-02T21:15:00-05:00",
      "systemName": "Example payload B",
      "details": {
        "weight": "",
        "dimensions": "",
        "testConditions": "Night, light chop",
        "mountingFit": null,
        "mountingFitComments": "",
        "powerFit": null,
        "powerRequirement": "",
        "powerFitComments": "",
        "otherSystemsFit": null,
        "otherSystemsFitComments": "",
        "harnessCompat": null,
        "harnessCompatComments": "",
        "otherObservations": "",
        "vendorDescription": "Self-contained demo unit.",
        "vendorTestPlan": "Benchtop script, then a short run.",
        "operationMode": "other",
        "operationModeDetail": "Remote start, then unattended",
        "operationModeComments": "An observer still watched the demo.",
        "benchPower": true,
        "benchPowerComments": "",
        "noBugs": false,
        "noBugsComments": "Display froze once and recovered.",
        "noExtraIntegration": true,
        "noExtraIntegrationComments": "",
        "meetsClaims": false,
        "meetsClaimsComments": "Short of the stated range.",
        "vendorExplanation": "They called the freeze a known startup case.",
        "observationsFeedback": "Usable with a workaround."
      }
    }
  ],
  "updatedAt": "2026-12-01T21:15:00.000Z"
}
```

## Walkthrough

1. Enter initials and the date. Choose Day 1 Form/Fit and name a system. Open the checklist.
2. Enter weight and dimensions. Mark mounting fit Pass. Leave power fit on Not observed. Mark fit with other systems Fail and add a comment.
3. Add a second system, switch back to the first, and confirm those answers are still there.
4. Set the second system to Day 2 Function. Choose how it operates. Mark benchtop power and the bug and integration items. Set claims to Meets or Does not meet.
5. Export that system (or the whole file) and send the JSON.
6. On the review page, drop in more than one collector file. Confirm one row per system per day. Open More on a row to read the full comments, then download CSV.
