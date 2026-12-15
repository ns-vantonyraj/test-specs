---
schema_version: 1
id: TC-1352
title: Verify Obfuscation with Source Location Info
product: Advanced Analytics
feature: System & Integration Testing RBACv2
component: looker-integration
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
  - C2093872
  jira: []
---

## Objective

Verify Obfuscation with Source Location Info

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify location fields like country, city, location etc. are obfuscated | — |
| 2 | Attributes: | — |
| 3 | slc_latitude,slc_longitude,src_country,src_latitude,src_location,src_location,src_longitude,src_region,src_timezone,src_zipcode | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2093872. Source section: Looker functionality > System & Integration Testing > RBACv2.
