---
schema_version: 1
id: TC-1777
title: Transaction - Attributes under HTTP section
product: Advanced Analytics
feature: The Major Data Collections Transaction events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2460587
  jira: []
---

## Objective

Transaction - Attributes under HTTP section

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | Make sure each of the dimensions has data and not query error |
| 2 | 2.Open the Explorer | — |
| 3 | 3.Go to Transaction Events | — |
| 4 | 4.Check the HTTP related dimensions | — |
| 5 | a. application_session_id | — |
| 6 | b. domain | — |
| 7 | c. http_method | — |
| 8 | d. http_status_code | — |
| 9 | e. port f. protocol | — |
| 10 | g. referer | — |
| 11 | h. request_hostname | — |
| 12 | i. request_query_string | — |
| 13 | j. response_content_header | — |
| 14 | k. url | — |
| 15 | l. user_agent | — |
| 16 | Click Run | — |

## Expected Results

- Make sure each of the dimensions has data and not query error

## Notes

Migrated from TestRail C2460587. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Transaction events.
