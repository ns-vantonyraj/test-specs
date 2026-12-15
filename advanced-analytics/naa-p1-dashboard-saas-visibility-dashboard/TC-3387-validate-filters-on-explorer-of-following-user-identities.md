---
schema_version: 1
id: TC-3387
title: Validate Filters on explorer of Following User Identities widget
product: Advanced Analytics
feature: NAA P1 Dashboard SaaS Visibility Dashboard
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
  - C2464783
  jira: []
---

## Objective

Validate Filters on explorer of Following User Identities widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Dimensions - Ápplication Events User, Ápplication Events From User, Ápplication Events Activity, Ápplication Events Application Instance ID, Ápplication Events Application |
| 3 | Ápplication Events Access Method | Measures - Ápplication Events #Events |
| 4 | Ápplication Events Activity | — |
| 5 | Ápplication Events Event Date | — |
| 6 | Ápplication Events From User | — |
| 7 | Ápplication Events Application Instance ID | — |
| 8 | Ápplication Events Sanctioned (Yes / No) | — |
| 9 | Ápplication Events User | — |

## Expected Results

- Widget data should show :
- Dimensions - Ápplication Events User, Ápplication Events From User, Ápplication Events Activity, Ápplication Events Application Instance ID, Ápplication Events Application
- Measures - Ápplication Events #Events

## Notes

Migrated from TestRail C2464783. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SaaS Visibility Dashboard.
