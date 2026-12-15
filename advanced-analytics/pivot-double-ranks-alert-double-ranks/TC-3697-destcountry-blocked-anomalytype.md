---
schema_version: 1
id: TC-3697
title: destcountry-blocked-anomalytype
product: Advanced Analytics
feature: Pivot / Double Ranks Alert - Double Ranks
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_alerts_ranks_tests.py
    name: TestAlertRanksEndToEnd::test_alert_pivot_ranks2
traceability:
  covers:
  - C51318692
  jira: []
---

## Objective

destcountry-blocked-anomalytype

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

_No steps recorded in TestRail._

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C51318692. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks.
