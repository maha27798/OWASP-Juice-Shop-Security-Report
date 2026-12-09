# Web Application Security Assessment: OWASP Juice Shop

**Tester:** Maha Fatima | **Date:** [date] | **Target:** Local OWASP Juice Shop v[version] (http://localhost:3000)
**Environment:** Intentionally vulnerable training app on my own machine. Lab use only.

## 1. Executive summary
[2-3 sentences: what was tested, how many findings, the most serious one.]

## 2. Scope and methodology
- Scope: [what you tested]
- Tools: OWASP ZAP v[x], Browser DevTools, [Burp Suite if used]
- Approach: reconnaissance (ZAP Spider), automated scan, manual testing

## 3. Findings summary

| ID | Finding | Severity | CVSS | Affected URL |
|----|---------|----------|------|--------------|
| F-01 | SQL Injection in login | Critical | [x.x] | /rest/user/login |
| F-02 | [finding] | [..] | [..] | [..] |

## 4. Detailed findings

### F-01: SQL Injection in login form
- **Severity / CVSS:** [..]
- **Affected URL:** [..]
- **Description:** [what is wrong]
- **Steps to reproduce:** 1. [..] 2. [..] 3. [..]
- **Evidence:** ![screenshot](screenshots/f01-sqli.png)
- **Impact:** [what an attacker could do]
- **Remediation:** Use parameterized queries; validate input server-side.

[repeat for each finding]

## 5. Tests that did not succeed
- [payload/test]: [result and likely reason]

## 6. Recommendations
[prioritized list]

## 7. Limitations
Automated scan was unauthenticated; [other limits].
