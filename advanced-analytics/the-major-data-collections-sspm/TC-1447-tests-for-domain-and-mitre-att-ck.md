---
schema_version: 1
id: TC-1447
title: Tests for Domain and MITRE ATT&CK
product: Advanced Analytics
feature: The Major Data Collections SSPM
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_sspm_tests.py
    name: TestSSPM::test_spm_domain_mitre
traceability:
  covers:
  - C2105682
  jira: []
---

## Objective

Tests for Domain and MITRE ATT&CK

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

Migrated from TestRail C2105682. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > SSPM.
