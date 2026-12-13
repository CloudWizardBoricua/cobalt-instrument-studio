# Engineering history

This note preserves major implementation decisions and representative test checkpoints without duplicating release receipts or old planning documents. The [changelog](../CHANGELOG.md) covers user-visible changes; exact CI, deployment, and package evidence remains in the retained JSON receipts and [deployment guide](DEPLOYMENT.md).

## Architecture decisions

- Keep the demo browser-only and deterministic. A single session owns simulation, accepted telemetry, diagnostics, and device-page state.
- Treat telemetry acceptance as a separate boundary: version the envelope, reject malformed or implausible deliveries, and retain the last accepted readings and their age on rejection.
- Keep display configuration presentation-only. Device labels, bindings, and ranges do not alter simulation values or alarm thresholds.
- Keep all measurements explicitly simulated. No live equipment adapter, backend, operator authentication, durable historian, or safety-control function is implemented.
- Record future industrial-PC requirements separately in the [proposed HMI architecture](HMI_ARCHITECTURE.md) and [roadmap](ROADMAP.md); these are proposals, not product capabilities.

## Verification checkpoints

| Checkpoint | Evidence |
| --- | --- |
| v0.1.0 initial simulator | 32 unit tests and 7 browser tests; see the retained baseline receipts in `docs/`. |
| PR #1 telemetry and delivery hardening, merge `453ea4a` | 92 unit tests and 12 browser tests; [DevOps handoff](DEVOPS_HANDOFF.md) retains the source-bound PR and artifact records. |
| v0.2.0 device pages and evidence workflow, merge `5e7615a` | 100 unit tests and 17 browser tests, followed by verified Pages/Netlify builds and a five-asset Release; see [release evidence](DEPLOYMENT.md). |
| Current local public-release preparation, 2026-12-13 | 101 unit tests, 17 browser tests, typecheck, both static builds, static-browser checks, and dependency audit passed. See [current validation](DEMO_VALIDATION.md). These are local results, not a hosted CI run or deployment. |

Historical counts describe their named checkpoints only. They are not claims about later code, live equipment, or production safety.
