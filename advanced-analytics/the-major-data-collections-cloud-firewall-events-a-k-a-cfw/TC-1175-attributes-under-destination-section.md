---
schema_version: 1
id: TC-1175
title: Attributes under Destination Section
product: Advanced Analytics
feature: The Major Data Collections Cloud Firewall events a.k.a CFW events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_cfw_tests.py
    name: TestRavenEndToEnd::test_cfw_dest
traceability:
  covers:
  - C1502652
  jira: []
---

## Objective

Attributes under Destination Section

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
| 3 | Go to Cloud Firewall Events | — |
| 4 | Check Destination Related Dimension | — |
| 5 | a. Destination City | — |
| 6 | b. Destination Country | — |
| 7 | c. Destination Country Code | — |
| 8 | d. Destination Host | — |
| 9 | e. Destination IP | — |
| 10 | f. Destination Port | — |
| 11 | g. Destination Region/State | — |
| 12 | h. Destination Zipcode | — |
| 13 | Click Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502652. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Cloud Firewall events a.k.a CFW events.
