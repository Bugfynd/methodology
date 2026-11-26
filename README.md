# Bugfynd — Testing Methodology

How we plan, test, rate and report every security engagement.

## 🔄 Our process

| Step | What happens | You receive |
|---|---|---|
| **1. Scoping call** | We understand your application, users and goals | A clear quote and timeline |
| **2. Agreement** | NDA, written scope and rules of engagement are signed | Written authorization |
| **3. Reconnaissance** | We map every page, endpoint, role and data flow | — |
| **4. Testing** | Manual testing backed by tools, following OWASP guides | Same-day alerts for critical issues |
| **5. Reporting** | Every finding verified, scored and explained | Full PDF report |
| **6. Walkthrough** | We explain the findings to your team | Q&A call |
| **7. Free retest** | We confirm your fixes work | Updated report with retest status |

## 🧪 What we test

### 🌐 Web Applications — [OWASP WSTG](https://owasp.org/www-project-web-security-testing-guide/) & [OWASP Top 10](https://owasp.org/www-project-top-ten/)
Authentication, session management, access control, input validation and injection, business logic, file uploads, client-side issues, configuration and error handling.

### 🔌 APIs — [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/)
Object and function level authorization (BOLA/BFLA), authentication and tokens, excessive data exposure, mass assignment, rate limits, SSRF, misconfiguration and GraphQL-specific issues.

### 🖥️ Thick Clients
Local storage and config files, hard-coded secrets, DLL hijacking, memory analysis, binary protections, traffic interception and the server-side APIs behind the app.

### 🧾 Source Code Review — [CWE](https://cwe.mitre.org/) & [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
Manual review of high-risk code paths, supported by SAST, with findings mapped to CWE and fix examples in your language.

## 📊 How we rate severity

We score every finding with **[CVSS 3.1](https://www.first.org/cvss/v3.1/specification-document)**.

| Severity | CVSS score | Meaning |
|---|---|---|
| 🔴 Critical | 9.0 – 10.0 | Fix immediately — easy to exploit, serious damage |
| 🟠 High | 7.0 – 8.9 | Fix urgently |
| 🟡 Medium | 4.0 – 6.9 | Fix in the next release |
| 🔵 Low | 0.1 – 3.9 | Fix when convenient |
| ⚪ Informational | 0.0 | Good-practice advice |

## 🔒 How we handle your data

- Testing only within the **signed scope** and agreed time windows
- Test accounts only — we avoid real customer data wherever possible
- Reports shared only with your named contacts
- Test data and evidence deleted after the engagement on request

---

✉️ contact@bugfynd.com · 📞 India +91-81420 75404 · Canada +1-647-558-5080 · 📍 Hyderabad, Telangana · Visakhapatnam, Andhra Pradesh
