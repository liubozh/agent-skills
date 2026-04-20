# Security Policy

## Supported versions

Only the latest minor release receives security fixes.

| Version | Supported |
|---------|-----------|
| 0.1.x   | ✅        |
| < 0.1   | ❌        |

## Reporting a vulnerability

**Do not file public GitHub issues for security problems.**

Preferred channel:

1. Use GitHub's [Private Vulnerability Reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability)
   on this repository (Security tab → Report a vulnerability).
2. Or email the maintainer at the address listed on the GitHub profile
   [@liubozh](https://github.com/liubozh).

Please include:

- Affected skill (`skills/<name>`) and file/line if applicable.
- A clear description of the issue and a minimal reproduction.
- Impact assessment (data exposure, RCE, auth bypass, etc.).
- Any suggested mitigation.

You should receive an acknowledgement within **5 business days**.
A fix or mitigation timeline will be communicated after triage.

## Scope

This repository ships **documentation and example code** that agents read and
adapt. The most likely security-relevant issues are:

- Insecure example code that, if copied verbatim, would weaken a downstream
  application (e.g. missing input validation, unsafe defaults, leaked secrets
  through logs).
- Hardcoded credentials or real customer data accidentally committed.
- Misleading guidance that recommends an insecure architecture.

Vulnerabilities in upstream SDKs (`tos`, `httpx`, etc.) or in Volcengine
services themselves are **out of scope** — please report those to the
respective vendors.

## Handling secrets

- Never commit real `AK/SK`, `auth_key`, bucket names tied to private data,
  or domains that map to production infrastructure.
- Examples must use obvious placeholders (`your-ak`, `your-sk`,
  `cdn.yourdomain.com`).
- If a real secret is ever committed, rotate it **immediately** at the
  provider, then open a private report so the git history can be rewritten.
