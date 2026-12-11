# Security Policy

## Supported Versions

The latest release on the `main` branch is the only supported version.
Security patches are applied to `main` and released as new versions.

## Reporting a Vulnerability

Report security vulnerabilities privately via GitHub Security Advisories:

1. Go to the [Security tab](https://github.com/ahliweb/awcms-micro-sman2pangkalanbun/security)
2. Click **Report a vulnerability**
3. Describe the issue with steps to reproduce

You should receive an initial response within **48 hours** and a status update within **5 business days**.

Please do not file public issues for security vulnerabilities.

## Scope

This policy covers the SMAN 2 Pangkalan Bun school website, its CMS configuration, Cloudflare Workers deployment, and all associated infrastructure code.

### In scope

- Authentication and authorization bypasses
- Data exposure or leaks
- Server-side request forgery (SSRF)
- Injection vulnerabilities (SQL, XSS, etc.)
- Insecure direct object references

### Out of scope

- Issues in third-party dependencies (report to upstream instead)
- Theoretical vulnerabilities without a working proof of concept
- Social engineering or phishing attacks

## Automated security checks

Pull requests and pushes to `main` run the `ci-keamanan` workflow (check `keamanan / sast-rahasia-dependensi`):

- **Secrets:** gitleaks scans the commit range of the PR or push (values are redacted in logs).
- **SAST:** OpenGrep `v2.1.0` (checksum-pinned) with a committed copy of 212 `opengrep-rules` rules (203 JavaScript/TypeScript and 9 GitHub Actions workflow rules) plus local rules in `tools/ci/sast/rules/lokal/`. The check fails on `ERROR` findings that are not in the baseline; the baseline only shrinks and new entries need a written reason and human review.
- **Per-ecosystem checks (L1, `tools/ci/l1/`):** OSV-Scanner offline on `pnpm-lock.yaml`, zizmor and actionlint on the workflows, hadolint on the `Dockerfile`, and ShellCheck on shell scripts. Tool binaries are pinned by version and SHA256.

CodeQL is not used. Workflow analysis is covered by pattern-matching workflow rules, whose depth is not equivalent to CodeQL data-flow analysis. This follows the internal cross-portfolio standard (DL-098, DL-122). Results are not uploaded to GitHub code scanning.

