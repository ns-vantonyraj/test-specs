---
schema_version: 1
id: TC-1437
title: As a user I should see EPDLP SKU apply properly
product: Advanced Analytics
feature: EPDLP Events EPDLP SKU
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: not-automatable
not_automatable_reason: TestRail marks this case not automatable (custom_automatable=0); the original
  reason was not recorded.
automation:
  test_refs: []
traceability:
  covers:
  - C2104711
  jira: []
---

## Objective

As a user I should see EPDLP SKU apply properly

## Preconditions

- The EPDLP depends on the base SKU, but the epdlp event will not defaul enable to the data collection, Make sure user use Feature Flag to enable.
- The netskope_pop should be NSKP-QA

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | As a user I should see EPDLP SKU apply properly |

## Expected Results

- As a user I should see EPDLP SKU apply properly

## Notes

Migrated from TestRail C2104711. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > EPDLP SKU.
