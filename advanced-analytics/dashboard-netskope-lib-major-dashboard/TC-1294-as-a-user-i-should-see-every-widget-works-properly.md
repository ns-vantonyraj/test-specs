---
schema_version: 1
id: TC-1294
title: As a user, I should see every widget works properly on industry benchmark without any error
product: Advanced Analytics
feature: Dashboard (Netskope Lib) Major Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C1985304
  jira: []
---

## Objective

As a user, I should see every widget works properly on industry benchmark without any error

## Preconditions

- Generate the events by event generator

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the looker01dev VM instance on the data-qe GCP | — |
| 2 | Open the industry benchmark | — |
| 3 | Check the widget | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C1985304. Source section: Looker functionality > Dashboard (Netskope Lib) > Major Dashboard.
