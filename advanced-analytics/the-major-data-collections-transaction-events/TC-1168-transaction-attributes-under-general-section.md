---
schema_version: 1
id: TC-1168
title: Transaction - Attributes under General section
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
  - C1502645
  jira: []
---

## Objective

Transaction - Attributes under General section

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | 2.Open the Explorer | — |
| 3 | 3.Go to Transaction Events | — |
| 4 | 4.Check the General related dimensions | — |
| 5 | a. access_method | — |
| 6 | b. client_ssl_error | — |
| 7 | c. error_type | — |
| 8 | d. page_id | — |
| 9 | e. request_content_header | — |
| 10 | f. request_process_duration | — |
| 11 | g. traffic_type | — |
| 12 | h. transaction_id | — |
| 13 | i. transaction_type | — |
| 14 | j. tunnel_id | — |
| 15 | Click Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502645. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Transaction events.
