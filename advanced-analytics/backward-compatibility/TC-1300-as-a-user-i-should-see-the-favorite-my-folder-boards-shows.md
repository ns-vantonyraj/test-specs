---
schema_version: 1
id: TC-1300
title: As a user, I should see the favorite / my folder / boards shows properly when looker instance upgrade
product: Advanced Analytics
feature: Backward compatibility
component: looker-misc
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
  - C1985310
  jira: []
---

## Objective

As a user, I should see the favorite / my folder / boards shows properly when looker instance upgrade

## Preconditions

- 1. save the favorite looker query and dashboard from the old looker instance
- 2. save the my folder looker query and dashboard from the old looker instance
- 3. save the boards looker query and dashboard from the old looker instance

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

Migrated from TestRail C1985310. Source section: Looker functionality > MISC > Backward compatibility.
