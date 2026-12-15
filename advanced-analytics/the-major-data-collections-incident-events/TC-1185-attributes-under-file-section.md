---
schema_version: 1
id: TC-1185
title: Attributes under File Section
product: Advanced Analytics
feature: The Major Data Collections Incident Events
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_incidents_tests.py
    name: TestIncidentEndToEnd::test_incident_file
traceability:
  covers:
  - C1502669
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: skipped
  last_duration_sec: 0.001
  consecutive_failures: 0
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 0
    since: '2026-12-15'
---

## Objective

Attributes under File Section

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open the Explorer | — |
| 3 | Go to Incident Event | — |
| 4 | Check File related dimension | — |
| 5 | a. Attachment | — |
| 6 | b. DLP Fingerprint Classification | — |
| 7 | c. DLP Fingerprint Match | — |
| 8 | d. DLP Fingerprint Score | — |
| 9 | e. Encryption Status | — |
| 10 | f. Exposure | — |
| 11 | g. External Collaborator Count | — |
| 12 | h. File Language | — |
| 13 | i. File Password Protected (Yes / No) | — |
| 14 | j. File Path | — |
| 15 | k. File Size | — |
| 16 | l. File Type | — |
| 17 | m. Internal Collaborator Count | — |
| 18 | n. MD5 | — |
| 19 | o. MIME Type | — |
| 20 | p. Original File Path | — |
| 21 | q. Owner | — |
| 22 | r. Previous Sensitivity Label ID | — |
| 23 | s. Previous Sensitivity Label Instance | — |
| 24 | t. Previous Sensitivity Label Name | — |
| 25 | u. Previous Sensitivity Label Vendor | — |
| 26 | v. Sensitivity Label ID | — |
| 27 | w. Sensitivity Label Instance | — |
| 28 | x. Sensitivity Label Name | — |
| 29 | y. Sensitivity Label Vendor | — |
| 30 | z. Shared Domains | — |
| 31 | aa. Shared With | — |
| 32 | ab. Total Collaborator Count | — |
| 33 | ac. True File Type | — |
| 34 | ad. True Obj Type | — |
| 35 | Click run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502669. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
