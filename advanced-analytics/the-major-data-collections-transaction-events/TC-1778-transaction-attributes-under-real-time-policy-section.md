---
schema_version: 1
id: TC-1778
title: Transaction - Attributes under Real Time Policy section
product: Advanced Analytics
feature: The Major Data Collections Transaction events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2460588
  jira: []
---

## Objective

Transaction - Attributes under Real Time Policy section

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | Make sure each of the dimensions has data and not query error |
| 2 | 2.Open the Explorer | — |
| 3 | 3.Go to Transaction Events | — |
| 4 | 4.Check the Real time policy related dimensions | — |
| 5 | a. rtp_action | — |
| 6 | b. rtp_name | — |
| 7 | Click Run | — |

## Expected Results

- Make sure each of the dimensions has data and not query error

## Notes

Migrated from TestRail C2460588. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Transaction events.
