# Documentation

The root [README](../README.md) is the project overview and launch guide. Use this index for implementation contracts, operational guidance, future proposals, and retained evidence.

## Current implementation

- [Telemetry contract](TELEMETRY_CONTRACT.md): accepted-sample validation, rejection, freshness, and deterministic replay.
- [Tests](../tests/README.md): maintained unit and browser suite map.
- [Asset guide](assets/README.md): screenshots, authored diagrams, and capture limitations.
- [Usability notes](DEMO_USABILITY.md): observed demo flows and accessibility considerations.

## Delivery and security

- [Deployment](DEPLOYMENT.md): hosting bases, public asset paths, releases, and historical deployment limits.
- [Validation](DEMO_VALIDATION.md): current local verification and what it does not establish.
- [Security review](SECURITY_REVIEW.md) and [reporting policy](../SECURITY.md).
- [Release notes](RELEASE_NOTES.md) and [DevOps handoff](DEVOPS_HANDOFF.md): retained v0.2.0 publication evidence.

## Proposed future work

The [HMI architecture](HMI_ARCHITECTURE.md) and [roadmap](ROADMAP.md) describe unimplemented industrial-PC and equipment integration proposals. They are not product capabilities.

## Retained evidence

The engineering PDF/DOCX and named JSON receipts record specific historical checkpoints. See [engineering history](ENGINEERING_HISTORY.md) for the major design decisions and representative test results. A receipt proves only the run or source revision it names; it does not establish current hosted deployment, equipment qualification, or safety.

The report binaries are sourced from this directory and copied by `scripts/sync-reports.mjs` into `public/reports/` before builds. Keep their stable names and reviewed bytes unless report regeneration is explicitly intended.
