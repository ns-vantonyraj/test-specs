---
schema_version: 1
id: TC-1630
title: App Events - Dimensions under Source Section
product: Advanced Analytics
feature: The Major Data Collections Application Events
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2411451
  jira: []
---

## Objective

App Events - Dimensions under Source Section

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
| 4 | Check the Source related dimensions | — |
| 5 | a. Event Source Location | — |
| 6 | b. Source City | — |
| 7 | c. Source Country | — |
| 8 | d. Source Country Code | — |
| 9 | e. Source IP | — |
| 10 | f. Source Location | — |
| 11 | g. Source Region/State | — |
| 12 | h. Source Zipcode | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2411451. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events.
