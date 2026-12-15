---
schema_version: 1
id: TC-1039
title: App Events - Dimensions under File Section
product: Advanced Analytics
feature: The Major Data Collections Application Events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_app_tests.py
    name: TestRavenEndToEnd::test_app_file
traceability:
  covers:
  - C1502510
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.025
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

App Events - Dimensions under File Section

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
| 3 | Go to Application Event | — |
| 4 | Check the File related dimensions | — |
| 5 | a. Encryption Status | — |
| 6 | b. Exposure | — |
| 7 | c. External Collaborator Count | — |
| 8 | d. File Language | — |
| 9 | e. File Password Protected (Yes/No) | — |
| 10 | f. File Path | — |
| 11 | g. File Size | — |
| 12 | h. File Type | — |
| 13 | i. Internal Collaborator Count | — |
| 14 | j. MD5 | — |
| 15 | k. MIME Type | — |
| 16 | l. Original File Path | — |
| 17 | m. Owner | — |
| 18 | n. Previous Sensitivity Label ID | — |
| 19 | o. Previous Sensitivity Label Instance | — |
| 20 | p. Previous Sensitivity Label Name | — |
| 21 | q. Previous Sensitivity Label Vendor | — |
| 22 | r. Sensitivity Label ID | — |
| 23 | s. Sensitivity Label Instance | — |
| 24 | t. Sensitivity Label Name | — |
| 25 | u. Sensitivity Label Vendor | — |
| 26 | v. Shared Domains | — |
| 27 | w. Shared With | — |
| 28 | x. Total Collaborator Count | — |
| 29 | y. True File Type | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502510. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events.
