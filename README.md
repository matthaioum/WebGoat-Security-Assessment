# WebGoat Security Assessment — CodeQL Static Analysis

**Course:** Computer Security and Data Protection
**Semester:** 4th
**Student:** Marinos Matthaiou — inf2023004
**Date:** May 2025

## About This Repository

This repository contains my individual security assessment report for [OWASP WebGoat](https://github.com/WebGoat/WebGoat), a deliberately insecure Java web application maintained by OWASP and used for learning about common web application vulnerabilities.

**Note:** WebGoat itself is not my work — it's an open-source project by OWASP. For this assignment, I cloned the official repository, enabled GitHub's Code Scanning (CodeQL analysis) on it, and produced the vulnerability report below based on the findings.

## What Was Done

1. Cloned the official [WebGoat/WebGoat](https://github.com/WebGoat/WebGoat) repository
2. Enabled Code Scanning via the GitHub Security tab, using the CodeQL analysis workflow
3. Reviewed and documented the identified critical and high-severity vulnerabilities
4. For each vulnerability: identified the CWE classification, explained the exploitation scenario, and proposed a concrete code-level fix

## Vulnerabilities Identified

| Severity | Vulnerability | CWE | Location |
|----------|---------------|-----|----------|
| Critical | XML External Entity Injection (XXE) | CWE-611 | `src/xxe/CommentsCache.java:79` |
| Critical | Server-Side Request Forgery (SSRF) | CWE-918 | `src/ssrf/SSRFTask2.java:36` |
| Critical | Insecure Deserialization | CWE-502 | `src/vulnerablecomponents/VulnerableComponentsLess.java:42`, `src/deserialization/InsecureDeserializationTask.java:45` |
| High | SQL Injection | CWE-89 | `src/mitigation/Servers.java:51` |
| High | SQL Injection | CWE-89 | `src/introduction/SqlInjectionLesson8.java:62` |

Full details — including code snippets, exploitation scenarios, and remediation for each — are in [`Report.pdf`](Report.pdf).

## Key Takeaways

- Static analysis tools like CodeQL can surface serious, exploitable vulnerabilities (SQL injection, XXE, insecure deserialization) that are easy to introduce without secure coding practices.
- Most of these issues have straightforward, well-established fixes: parameterized queries (`PreparedStatement`) for SQL injection, disabling external entity resolution for XXE, and object input filtering for insecure deserialization.
- Security review should be integrated throughout the development lifecycle, not just applied retroactively.

## Tools

- [OWASP WebGoat](https://github.com/WebGoat/WebGoat) — target application
- GitHub Code Scanning / CodeQL — static analysis engine
