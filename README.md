# VAPT Report Templates

These are the templates I built up while writing my own lab reports. I kept reaching for the same structure (scope first, then findings, then a remediation plan and a retest), so I cleaned them up into a reusable set. They're written to work for **web, network, API and cloud** assessments, and they're the same structure my other portfolio reports use.

![Format](https://img.shields.io/badge/Format-Markdown%20%2B%20CSV-blue) ![Use](https://img.shields.io/badge/Use-Web%20%7C%20Network%20%7C%20API%20%7C%20Cloud-orange) ![License](https://img.shields.io/badge/License-MIT-lightgrey)

## Templates

| Template | Use it for | Stage |
|---|---|---|
| [scope-and-rules-of-engagement-template.md](scope-and-rules-of-engagement-template.md) | Agreeing scope, authorization, and rules before testing | Before testing |
| [vulnerability-report-template.md](vulnerability-report-template.md) | The full technical report with all findings | After testing |
| [executive-summary-template.md](executive-summary-template.md) | A one-to-two page summary for management | After testing |
| [findings-register.csv](findings-register.csv) | Tracking every finding in a spreadsheet | During and after testing |
| [remediation-plan-template.md](remediation-plan-template.md) | Turning findings into owned, dated actions | After reporting |
| [retest-template.md](retest-template.md) | Verifying fixes and closing findings | After remediation |

## Engagement Workflow

```
Scope & RoE ─▶ Testing ─▶ Findings register ─▶ Vulnerability report + Executive summary ─▶ Remediation plan ─▶ Retest
```

## How to Use

1. **Copy** the templates into your engagement folder (never edit the originals).
   ```bash
   git clone https://github.com/hexharsh/vapt-report-templates.git
   mkdir -p ~/engagements/<project-name> && cp vapt-report-templates/*template.md vapt-report-templates/findings-register.csv ~/engagements/<project-name>/
   ```
2. **Replace** every `{{PLACEHOLDER}}` value. Search for remaining ones before delivery:
   ```bash
   grep -rn "{{" ~/engagements/<project-name>/
   ```
3. **Delete** sections marked `<!-- OPTIONAL -->` that do not apply (for example cloud sections in a web test).
4. **Choose the framework mapping** for the assessment type:

| Assessment type | Primary mapping | Common tools |
|---|---|---|
| Web application | OWASP Top 10, OWASP WSTG, CWE | Burp Suite, OWASP ZAP, sqlmap |
| Network / infrastructure | CVE, CVSS, PTES, NIST SP 800-115 | Nmap, Nessus, OpenVAS, Metasploit |
| API | OWASP API Security Top 10 (2023) | Burp Suite, Postman |
| Cloud | CIS Benchmarks, cloud provider security best practices | ScoutSuite, Prowler, provider CLI |

5. **Export** to PDF or DOCX if needed:
   ```bash
   pandoc vulnerability-report-template.md -o report.pdf
   ```

## Severity Scale Used in All Templates

| Severity | CVSS v3.1 | Suggested remediation SLA |
|---|---|---|
| Critical | 9.0 – 10.0 | 7 days |
| High | 7.0 – 8.9 | 30 days |
| Medium | 4.0 – 6.9 | 90 days |
| Low | 0.1 – 3.9 | Next maintenance cycle |
| Informational | 0.0 | Optional |

## Sensitive Data Handling

- Redact credentials, tokens, keys, and personal data in all evidence.
- Use placeholders such as `<TARGET_IP>` in public versions.
- Mark the document classification on every report.

## License

[MIT](LICENSE). Free to use and adapt.
