# Security Policy

## Research Prototype Disclaimer

Repositories under the **DISCRYPT** organization contain experimental cryptographic implementations, blockchain measurement tools, and academic proof-of-concept prototypes. Unless explicitly documented in a repository's `README.md`, **these implementations are not audited for production deployment** and should not be used to protect real-world funds or sensitive production data.

## Reporting a Vulnerability

**Do not report security vulnerabilities or cryptographic flaws through public GitHub issues, pull requests, or discussions.**

If you discover a vulnerability in one of our cryptographic prototypes, libraries, or reproducible artifacts, please report it privately:

1. **Email:** Send a detailed report to **[info@discrypt.cat](mailto:info@discrypt.cat)** with the subject line `[SECURITY] <repository-name>: <short summary>`.
2. **GitHub Private Vulnerability Reporting:** If enabled on the affected repository, you may also submit an advisory directly via **Security → Advisories → Report a vulnerability**.

### What to Include

* Affected repository name, commit hash, or release tag
* Cryptographic assumption or component affected (e.g., side-channel leakage, nonce reuse, unsound proof verification, parser crash)
* Minimal proof-of-concept or steps to reproduce
* Potential impact assessment

## Disclosure Timeline

* **Initial Assessment:** Within **7 business days**, including confirmation of reproducibility and severity triage.
* **Remediation & Coordinated Disclosure:** We will work with you to validate a patch and publish a coordinated advisory (and updated Zenodo release if tied to a published paper) once a fix is available.
