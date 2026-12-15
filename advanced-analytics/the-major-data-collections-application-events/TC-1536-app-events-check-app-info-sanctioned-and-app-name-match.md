---
schema_version: 1
id: TC-1536
title: App Events - Check app info sanctioned and app name match to the app info db
product: Advanced Analytics
feature: The Major Data Collections Application Events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_app_tests.py
    name: TestRavenEndToEnd::test_app_appinfo_join
traceability:
  covers:
  - C2298584
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.026
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

App Events - Check app info sanctioned and app name match to the app info db

## Preconditions

- Generate the data with the app name does not match to the current app name e.g. (AWS Lambda)
- Make sure app info pipeline works properly

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Check the BQ appinfo table fixed and current app name is not match | Looker Application Event App Name should match to the current app name of appinfo |
| 2 | Check the  sanctioned eql to yes | sanctioned value = yes |
| 3 | Looker query | — |

## Expected Results

- Looker Application Event App Name should match to the current app name of appinfo
- sanctioned value = yes

## Notes

Migrated from TestRail C2298584. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events.
