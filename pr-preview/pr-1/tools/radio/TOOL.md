# Radio comms

**Who:** Field observers logging radio traffic during a test. Reviewers merge session JSON later.

**Role:** Producer (`collector.html`) + consumer (`review.html`).

**Schema:** `{ schemaVersion, missionId, meta, recentContacts, events, updatedAt }`

- **meta:** `dataCollector`, `date`, `testSiteName`, `location`, `observedUser`, `role`, `notes`
- **events:** `quicknote`, `communication`, `observation`, `techfailure`, `missionmarker`
- **Tri-state:** `alert` (communications only), `details.ack` on communications. `null` means not applicable, not “no”.

**Interop:** Reviewer flattens each event with parent meta and `sourceFile`. Field names must stay identical between collector and review.
