# Scope and Rules of Engagement

| Field | Value |
|---|---|
| Engagement name | {{ENGAGEMENT_NAME}} |
| Client / Owner | {{CLIENT_OR_OWNER}} |
| Assessment type | {{Web / Network / API / Cloud / Combination}} |
| Document version | {{VERSION}} |
| Date | {{DATE}} |
| Classification | {{Confidential / Internal / Public-sanitized}} |

## 1. Authorization

Testing is authorized by **{{AUTHORIZER_NAME, TITLE}}** on **{{DATE}}**. No testing begins until this document is signed. Signed authorization reference: {{REFERENCE}}.

## 2. Objectives

- {{e.g., Identify exploitable vulnerabilities in the customer portal}}
- {{e.g., Validate network segmentation between zones}}

## 3. Scope

### 3.1 In Scope

| Type | Asset | Environment | Notes |
|---|---|---|---|
| Web | {{URL}} | {{Prod / Staging / Lab}} | {{Auth roles provided}} |
| Network | {{IP range / hostname}} | {{}} | {{}} |
| API | {{Base URL + spec}} | {{}} | {{}} |
| Cloud <!-- OPTIONAL --> | {{Account/subscription/project ID}} | {{}} | {{Read-only role?}} |

### 3.2 Out of Scope

- {{e.g., Third-party SaaS, payment provider}}
- {{e.g., Denial-of-service testing}}
- {{e.g., Social engineering, physical access}}

## 4. Testing Approach

| Item | Value |
|---|---|
| Test perspective | {{Black-box / Grey-box / White-box}} |
| Test accounts provided | {{Roles and count; no passwords in this document}} |
| Methodology | {{OWASP WSTG / PTES / NIST SP 800-115 / OWASP API Top 10 / CIS}} |
| Exploitation allowed | {{Yes, non-destructive only / Validation only / No}} |
| Automated scanning | {{Allowed with rate limit X req/s}} |

## 5. Rules

1. Testing occurs only within the window below and against in-scope assets.
2. No destructive actions, data deletion, or DoS.
3. Data accessed during testing is not copied beyond what is needed as evidence.
4. Critical findings are reported immediately to the emergency contact.
5. All evidence is stored encrypted and deleted {{N}} days after delivery.

## 6. Testing Window

| Start | End | Time zone | Blackout periods |
|---|---|---|---|
| {{}} | {{}} | {{}} | {{}} |

## 7. Contacts

| Role | Name | Contact method |
|---|---|---|
| Engagement lead | {{}} | {{}} |
| Client technical contact | {{}} | {{}} |
| Emergency / stop-test contact | {{}} | {{}} |

## 8. Tester Source IPs

{{List public source IPs testers will use, so the client can whitelist or identify traffic.}}

## 9. Sign-off

| Name | Role | Signature | Date |
|---|---|---|---|
| {{}} | Client authorizer | | |
| {{}} | Lead tester | | |
