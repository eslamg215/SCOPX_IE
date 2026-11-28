# Step 107 — CI concurrency and timeout hardening

**Date:** 28 November 2026  
**Branch:** `fix/database-runtime-security`  
**Initial implementation commit:** `2f93e791ffacdb40357524fe20b928ccd345e4b9`  
**Concurrency-key correction commit:** `5d55ac4de94ed642f862e58af4c8482145c1fe5e`

## Changes

Updated `.github/workflows/build-validation.yml`:

- Added a workflow concurrency group keyed by the source branch: pull requests use `github.event.pull_request.head.ref`, while pushes use `github.ref`. This lets push and pull-request events for the same branch share a concurrency group.
- Enabled cancellation of superseded in-progress runs for that source branch.
- Added explicit job timeouts:
  - Windows/API workstation build: 35 minutes.
  - Android preview build: 25 minutes.
  - PostgreSQL security smoke tests: 20 minutes.
  - Browser/PWA smoke tests: retained its existing 15-minute timeout.
- Preserved the top-level least-privilege `contents: read` permission.
- Did not add deployment permissions, signing secrets, release publishing, or production jobs.

## Expected behavior

A newer validation run for the same source branch may cancel an older in-progress run, including a run triggered by the other event type. A timed-out job fails visibly rather than consuming a runner indefinitely. These controls do not change application runtime behavior or enable any clinical capability.

## Validation

The workflow changes are committed. GitHub Actions must complete on the latest commit before this step is marked CI-verified. Review all four job conclusions in the latest run linked from the repository Actions tab. Superseded runs ending as cancelled are expected; only the newest run for the final commit is the acceptance result.

## Boundaries

SCOPX remains a non-clinical preview. Physical Android/Windows acceptance, real capture hardware integration, production media security, retention/legal decisions, Step 58 audit-store approval, signed release packaging, and independent security/privacy/clinical/regulatory review remain outstanding. PR #1 stays draft and unmerged.
