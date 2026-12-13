# Validation and release limitations

Final local public-release preparation · 2026-12-13

## Local checks

| Check | Result |
| --- | --- |
| TypeScript | Passed |
| Unit tests | 101 passed across 8 files |
| Playwright | 17 passed using installed Chromium |
| Netlify/root production build | Passed |
| GitHub Pages/project-base build | Passed |
| Static browser verification | Passed for both builds; no JavaScript errors |
| Workflow, privacy, and source-path checks | Passed |
| Full `npm audit` | 0 vulnerabilities |
| Gitleaks current working tree and all available Git refs | 0 findings |
| Patch whitespace check | Passed |

Static verification exercises six instruments, guided scenarios, rejection/timeout/recovery, alarm transitions, device property application, bounded history, responsive width, refresh, report downloads, and absence of external runtime requests. It is browser-simulator evidence, not equipment qualification.

Playwright and static verification can regenerate tracked screenshots and `docs/hosting-build-validation.json`. These generated diffs were restored after review; no visual assets or historical receipts were changed.

## Hosted exposure review

Gitleaks scans found no credential patterns in the 145 accessible Actions logs, retained artifact bundles, two releases, the v0.2.0 static archive text files, or available issue/PR records and comments. OCR and text extraction of 34 unique screenshots and two unique PDF/DOCX editions found no credential, email, phone, or customer/confidential-data markers. Scans are pattern-based and cannot prove that all content is appropriate for public release.

Historical commit and Actions metadata include a non-GitHub contributor mailbox and organization/role attribution. The contact value is withheld from this report; the repository owner should confirm this historical attribution is acceptable before public visibility. See [security review](SECURITY_REVIEW.md).

## What these checks do not establish

- No hosted CI run or deployment was triggered for this local working tree. Existing release/deployment receipts describe their named historical source revisions.
- Current branch protection, Actions permissions, Dependabot alert settings, and secret-scanning settings could not be inspected with the available GitHub integration. Code scanning is disabled; the wiki is enabled but inaccessible.
- The repository remains private, and Netlify headers have not been verified on a deployed site.
- No license was selected. Confirm rights for the source, report content, and assets before publication.
- No automated check can prove absence of undiscovered private information, establish ownership/confidentiality, certify the application for industrial use, or validate live equipment behavior.

See [deployment](DEPLOYMENT.md) for publication paths, [engineering history](ENGINEERING_HISTORY.md) for checkpoint context, and [SECURITY.md](../SECURITY.md) for responsible vulnerability reporting.
