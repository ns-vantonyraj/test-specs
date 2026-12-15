---
schema_version: 1
id: TC-1661
title: As a user, I should see the incident update event consume to common / tenant project
product: Advanced Analytics
feature: Deprecated
component: deprecated
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: deprecated
deprecated:
  reason: 'TestRail Deprecated section'
  since: '2026-11-26'
automation:
  test_refs: []
traceability:
  covers:
  - C2449487
  jira: []
---

## Objective

As a user, I should see the incident update event consume to common / tenant project

## Preconditions

- 1.Ingest the event via the data-qe repo
- 2.Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to Bigquery. | 1.Pipeline executed Successfully. |
| 2 | 2.Click on Airflow job for incident update event. | 2.There is no Looker ML Query Error |
| 3 | Run the Pipeline. | 3.Each of the dimension and measures should have the data. |

## Expected Results

- 1.Pipeline executed Successfully.
- 2.There is no Looker ML Query Error
- 3.Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C2449487. Source section: Deprecated.
