---
schema_version: 1
id: TC-1542
title: Alerts - Dimensions under IaaS Audit Logs
product: Advanced Analytics
feature: The Major Data Collections Alerts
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
  - C2359736
  jira: []
---

## Objective

Alerts - Dimensions under IaaS Audit Logs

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
| 3 | Go to Alert Event | — |
| 4 | Check the IaaS Audit Logs related dimensions | — |
| 5 | a. Access Key ID | — |
| 6 | b. Error Code | — |
| 7 | c. Error Message | — |
| 8 | d. External ID | — |
| 9 | e. Identity Resource Name | — |
| 10 | f. Principal ID | — |
| 11 | g. Recipient Account ID | — |
| 12 | h. Session Name | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2359736. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
