---
schema_version: 1
id: TC-1299
title: As a user, I should not see any error or warning happens when do the Looker ML scan
product: Advanced Analytics
feature: Static Scan
component: looker-misc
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
  - C1985309
  jira: []
---

## Objective

As a user, I should not see any error or warning happens when do the Looker ML scan

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the looker01dev VM instance on the data-qe GCP | — |
| 2 | Open side menu → develeper → netskope | — |
| 3 | Open Project health → do LookML validation | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C1985309. Source section: Looker functionality > MISC > Static Scan.
