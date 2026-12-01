# Security Policy

ConductScience Foundation takes the security of our open-source packages, scoring pipelines, and browser tools seriously.

## Supported Versions

Security fixes are applied to the latest minor release on the default branch (`main`) of each active repository in https://github.com/ConductScience-Foundation.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, report vulnerabilities using either of these channels:

1. **GitHub Private Vulnerability Reporting (Preferred):** Use the **Security -> Advisories -> Report a vulnerability** button on the affected repository.
2. **Email:** Send details to `foundation@conductscience.com` with the subject line `[SECURITY] <repository-name>: <short summary>`.

Please include:

- Repository name and version or commit SHA
- Clear steps to reproduce or a minimal proof of concept
- Expected impact (for example: path traversal, arbitrary code execution, contract integrity bypass, or credential exposure)
- Any suggested remediation if known

## Response Timeline

- **Acknowledgement:** Within 48 hours of receipt.
- **Triage and assessment:** Within 5 business days.
- **Remediation and disclosure:** We coordinate a patch, release tag, and credit (if desired) prior to public disclosure.

## Scope Notes

- Out-of-scope: theoretical issues without a reproducible path, social engineering, or third-party hosted services not controlled by ConductScience Foundation.
- For vulnerabilities in commercial ConductScience properties (https://conductscience.com or https://sharescore.org), please still use `foundation@conductscience.com` so the report routes directly to the ConductScience engineering team.
