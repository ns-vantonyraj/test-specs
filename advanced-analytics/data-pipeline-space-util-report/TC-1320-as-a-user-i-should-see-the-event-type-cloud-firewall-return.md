---
schema_version: 1
id: TC-1320
title: As a user, I should see the event type CLOUD-FIREWALL return non-zero size bytes and row count
product: Advanced Analytics
feature: Data Pipeline Space Util Report
component: data-pipeline
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_space_util_tests.py
    name: TestSpaceUtilEndToEnd::test_space_util_size_bytes_row_count_for_cfw
traceability:
  covers:
  - C2061277
  jira:
  - id: ENG-1007541
    type: plan
  - id: ENG-1009962
    type: plan
---

## Objective

As a user, I should see the event type CLOUD-FIREWALL return non-zero size bytes and row count

## Preconditions

- Use the event generator to generate the major event

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | There is no Looker ML Query Error 2.The CLOUD-FIREWALL event type has non-zero size bytes and non-zero row count (the 2026-05 CFW space-util fix populated this event type; it previously returned 0). |
| 2 | Open the Explorer | — |
| 3 | Go to Cloud Firewall Event | — |
| 4 | Check the size bytes and row count for the CLOUD-FIREWALL event type | — |
| 5 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error 2.The CLOUD-FIREWALL event type has non-zero size bytes and non-zero row count (the 2026-05 CFW space-util fix populated this event type; it previously returned 0).

## Notes

Migrated from TestRail C2061277. Source section: Data Pipeline > Space Util Report.
