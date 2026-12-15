---
schema_version: 1
id: TC-1293
title: Check Historical Dimension under DLP session
product: Advanced Analytics
feature: The Major Data Collections Incident Events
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
  - C1985272
  jira: []
---

## Objective

Check Historical Dimension under DLP session

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | No Query Error |
| 2 | 2.Open the Explorer | — |
| 3 | 3.Go to Incident Event | — |
| 4 | 4.Check DLP related dimension | — |
| 5 | n. Historical Assignee | — |
| 6 | o. Historical Assignee Last Update Time | — |
| 7 | p. Historical DLP Incident Severity Status | — |
| 8 | q. Historical DLP Incident Status | — |
| 9 | r. Historical DLP Incident Status Last Update Time | — |
| 10 | s. Historical DLP Severity Status Last Update Time | — |
| 11 | Click run | — |

## Expected Results

- No Query Error

## Notes

Migrated from TestRail C1985272. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
