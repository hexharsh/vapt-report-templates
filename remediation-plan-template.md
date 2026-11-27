# Remediation Plan: {{ENGAGEMENT_NAME}}

| Field | Value |
|---|---|
| Source report | {{REPORT_NAME}} v{{VERSION}} |
| Plan owner | {{NAME / TEAM}} |
| Created | {{DATE}} |
| Retest target date | {{DATE}} |

## 1. SLA by Severity

| Severity | Remediation deadline from report date |
|---|---|
| Critical | {{7}} days |
| High | {{30}} days |
| Medium | {{90}} days |
| Low | {{Next maintenance cycle}} |

## 2. Action Plan

| Finding ID | Title | Severity | Remediation action | Owner | Due date | Status | Notes |
|---|---|---|---|---|---|---|---|
| {{ID-01}} | {{}} | {{}} | {{}} | {{}} | {{}} | {{Not started / In progress / Fixed / Risk accepted}} | {{}} |

## 3. Grouped Fixes

Root-cause fixes that close several findings at once:

| Fix | Findings closed | Type (code / config / patch / process) | Owner |
|---|---|---|---|
| {{e.g., Central authorization middleware}} | {{ID-02, ID-03}} | {{Code}} | {{}} |

## 4. Interim Mitigations

For findings that cannot be fixed before their deadline:

| Finding ID | Temporary control | Expiry |
|---|---|---|
| {{}} | {{e.g., WAF rule, IP restriction, disable feature}} | {{}} |

## 5. Risk Acceptance <!-- OPTIONAL -->

| Finding ID | Reason | Accepted by | Review date |
|---|---|---|---|
| {{}} | {{}} | {{}} | {{}} |

## 6. Verification

- [ ] Fix deployed to {{environment}}
- [ ] Internal verification by owner
- [ ] Independent retest scheduled (see retest-template.md)
