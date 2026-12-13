# Security Policy

## Reporting a Vulnerability

Do not report suspected vulnerabilities in public GitHub issues or pull requests.

Use [GitHub's private vulnerability reporting](https://github.com/CloudWizardBoricua/cobalt-instrument-studio/security/advisories) for this repository. Include a clear reproduction, affected files or components, expected impact, and the software revision tested. Remove credentials and sensitive data from reports and attachments.

## Supported Scope

Cobalt Instrument Studio is a browser-only engineering demonstration. It has no production hardware interface, authenticated backend, database, or safety-control function.

Security reports are relevant for application input handling, browser storage, build and deployment configuration, release automation, and accidental secret exposure. Live PLC/field-equipment safety issues are outside the implemented scope.

## Response Expectations

Reports are reviewed on a best-effort basis. No response time or bounty is guaranteed. A report does not authorize publishing credentials, modifying repository history, changing releases, or changing repository visibility.

Before public distribution, dependencies and workflow permissions should be reviewed and representative secrets, build artifacts, screenshots, logs, and generated reports should be scanned.
