---
schema_version: 1
id: TC-1321
title: As a user, I should not see the event type return null
product: Advanced Analytics
feature: Data Pipeline Space Util Report
component: data-pipeline
owner: '@ns-mhirwani'
priority: P1
category:
- functional
tags:
- needs-steps
test_layer: api
automation_status: manual-backlog
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_space_util_tests.py
    name: TestSpaceUtilEndToEnd::test_space_util_size_bytes_row_count_not_eql_zero
traceability:
  covers:
  - C2061278
  jira: []
---

## Objective

As a user, I should not see the event type return null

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

Migrated from TestRail C2061278. Source section: Data Pipeline > Space Util Report.
