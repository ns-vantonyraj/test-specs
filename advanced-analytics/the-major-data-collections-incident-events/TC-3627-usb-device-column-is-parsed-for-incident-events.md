---
schema_version: 1
id: TC-3627
title: usb_device column is parsed for incident events
product: Advanced Analytics
feature: The Major Data Collections Incident Events
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: deprecated
not_automatable_reason: TestRail marks this case not automatable (custom_automatable=0); the original
  reason was not recorded.
deprecated:
  reason: 'duplicate of TC-3620'
  since: '2026-12-15'
  superseded_by: TC-3620
automation:
  test_refs: []
traceability:
  covers:
  - C51096796
  jira: []
---

## Objective

usb_device column is parsed for incident events

## Preconditions

- An incident event carrying usb_device is present in dlp_incident_new.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest the incident event carrying usb_device. | usb_device is populated (not NULL) on the incident row. |
| 2 | Query dlp_incident_new for usb_device. | — |

## Expected Results

- usb_device is populated (not NULL) on the incident row.

## Notes

Migrated from TestRail C51096796. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
