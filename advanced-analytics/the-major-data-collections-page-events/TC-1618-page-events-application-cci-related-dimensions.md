---
schema_version: 1
id: TC-1618
title: Page events - Application CCI related Dimensions
product: Advanced Analytics
feature: The Major Data Collections Page Events
component: looker-events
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
  - C2410346
  jira: []
---

## Objective

Page events - Application CCI related Dimensions

## Preconditions

- Ingest the test event via the data-qe
- Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | There is no Looker ML Query Error |
| 2 | Open the Explorer | Each of the dimension should have the data. |
| 3 | Go to Page Event | — |
| 4 | Check the Application CCI related dimensions | — |
| 5 | a. Access Log | — |
| 6 | b. Access Other Apps | — |
| 7 | c. Action Based Authentication | — |
| 8 | d. AI risk regulations and compliance | — |
| 9 | e. Allow Classify Data | — |
| 10 | f. Allow Download Data | — |
| 11 | g. Allow Proxy | — |
| 12 | h. Anonymous Sharing | — |
| 13 | i. Application Deprecated (Yes/No) | — |
| 14 | j. Application Description | — |
| 15 | k. Application Not SaaS (Yes/No) | — |
| 16 | l. Application Type | — |
| 17 | m. Audit Logs | — |
| 18 | n. Backup User Data | — |
| 19 | o. Business Risk | — |
| 20 | p. CC Signup | — |
| 21 | q. CCI Application Category | — |
| 22 | r. Compliance Certification | — |
| 23 | s. Contacts Data | — |
| 24 | t. Cookies 3rd Party | — |
| 25 | u. CSP Hosting Providers | — |
| 26 | v. Custom Tags | — |
| 27 | w. Customer data for learning | — |
| 28 | x. Data sharing with GenAI vendor | — |
| 29 | y. Datacenter Certification | — |
| 30 | z. Device Based Access | — |
| 31 | aa. Disable GenAI | — |
| 32 | ab. Dispersed Datacenter | — |
| 33 | ac. Domains | — |
| 34 | ad. Encrypt At Rest | — |
| 35 | ae. Encrypt in Transit | — |
| 36 | af. Encrypt Tenant Managed Key | — |
| 37 | ag. Erase Customer Data | — |
| 38 | ah. File capacity | — |
| 39 | ai. File Sharing | — |
| 40 | aj. GDPR Level | — |
| 41 | ak. GenAI usage policy | — |
| 42 | al. Hosting Location | — |
| 43 | am. Is Week Cipher | — |
| 44 | an. Multi Fact Authentication | — |
| 45 | ao. Multi Tenancy Support | — |
| 46 | ap. Published DR Plan | — |
| 47 | aq. Recent Breach | — |
| 48 | ar. Role Based Access | — |
| 49 | as. Sanctioned (Yes / No) | — |
| 50 | at. Secure Pass Policy | — |
| 51 | au. Security assessment of GenAI vendor | — |
| 52 | av. Security Headers | — |
| 53 | aw. Sharing Personal Info 3rd Party | — |
| 54 | ax. Source IP Enforcement | — |
| 55 | ay. SPF | — |
| 56 | az. SSO | — |
| 57 | ba. Status Report | — |
| 58 | bb. System Operation | — |
| 59 | bc. Tenant isolation or private instances for GenAI | — |
| 60 | bd. Treat Classify Data | — |
| 61 | be. Treat Classify Data | — |
| 62 | bf. Upgrade Notification | — |
| 63 | bg. User Audit Logs | — |
| 64 | bh. Uses GenAI | — |
| 65 | bi. Vulnerability Exploit | — |
| 66 | bj. Week Algorithm Keysize | — |
| 67 | bk. Week Cipher Suites | — |
| 68 | bl. Who Owns Data | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension should have the data.

## Notes

Migrated from TestRail C2410346. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
