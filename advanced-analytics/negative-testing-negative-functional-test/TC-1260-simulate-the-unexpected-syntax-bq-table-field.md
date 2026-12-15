---
schema_version: 1
id: TC-1260
title: Simulate the unexpected Syntax BQ Table Field
product: Advanced Analytics
feature: Negative Testing Negative Functional Test
component: looker-negative
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C1981524
  jira: []
---

## Objective

Simulate the unexpected Syntax BQ Table Field

## Preconditions

- Apply the GCP access

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Try to adjust the exiting BQ table field user to &&&users&& in testing environment | The Looker ML should do the error handling and return the error message |

## Expected Results

- The Looker ML should do the error handling and return the error message

## Notes

Migrated from TestRail C1981524. Source section: Looker functionality > Negative Testing > Negative Functional Test.
