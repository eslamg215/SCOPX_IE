# Step 107 — CI concurrency and timeout hardening

**Date:** 28 November 2026  
**Branch:** `fix/database-runtime-security`  
**Implementation commit:** `2f93e791ffacdb40357524fe20b928ccd345e4b9`

## Changes

Updated `.github/workflows/build-validation.yml`:

- Added a workflow concurrency group scoped to the Git ref.
- Enabled cancellation of superseded in-progress runs for the same ref, reducing duplicate runner usage when both push and pull-request events validate the same branch.
- Added explicit job timeouts:
  - Windows/API workstation build: 35 minutes.
  - Android preview build: 25 minutes.
  - PostgreSQL security smoke tests: 20 minutes.
  - Browser/PWA smoke tests: retained its existing 15-minute timeout.
- Preserved the top-level least-privilege `contents: read` permission.
- Did not add deployment permissions, signing secrets, release publishing, or production jobs.

## Expected behavior

A newer validation run for the same Git ref may cancel an older in-progress run. A timed-out job fails visibly rather than consuming a runner indefinitely. These controls do not change application runtime behavior or enable any clinical capability.

## Validation

The workflow change is committed. GitHub Actions must complete on this commit before this step is marked CI-verified. Review all four job conclusions in the run linked from the repository Actions tab.

## Boundaries

SCOPX remains a non-clinical preview. Physical Android/Windows acceptance, real capture hardware integration, production media security, retention/legal decisions, Step 58 audit-store approval, signed release packaging, and independent security/privacy/clinical/regulatory review remain outstanding. PR #1 stays draft and unmerged.
