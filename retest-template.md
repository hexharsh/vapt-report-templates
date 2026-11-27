# Retest Report: {{ENGAGEMENT_NAME}}

| Field | Value |
|---|---|
| Original report | {{REPORT_NAME}} v{{VERSION}} ({{DATE}}) |
| Retest date | {{DATE}} |
| Tester | {{NAME}} |
| Assessment type | {{Web / Network / API / Cloud}} |
| Environment / build retested | {{Version, commit, or build ID}} |

## 1. Summary

| Status | Count |
|---|---|
| Fixed (verified) | {{}} |
| Partially fixed | {{}} |
| Not fixed | {{}} |
| Risk accepted | {{}} |
| New issues found | {{}} |

## 2. Retest Results

| Finding ID | Title | Original severity | Retest status | Evidence | Notes |
|---|---|---|---|---|---|
| {{ID-01}} | {{}} | {{}} | {{Fixed / Partially fixed / Not fixed / Accepted}} | {{evidence/retest-ID-01.png}} | {{}} |

## 3. Detail per Finding

<!-- Copy for each finding retested -->

### {{ID-01}}: {{Title}}

- **Original issue:** {{one-line summary}}
- **Fix applied (per owner):** {{}}
- **Retest steps:** {{the same reproduction steps as the original finding}}
- **Result:** {{Fixed / Not fixed}}, with an explanation
- **Evidence:** {{sanitized request/response or screenshot}}

## 4. New Findings <!-- OPTIONAL -->

{{Any new issues identified during retest, using the finding block from vulnerability-report-template.md.}}

## 5. Conclusion

{{Residual risk statement and recommendation (close engagement / further remediation required).}}
