# Step 106 — release gate and CI workflow audit

**Review date:** 28 November 2026  
**Branch:** `fix/database-runtime-security`  
**Baseline commit reviewed:** `a7b71c6000aedb38cf181669dd4cdd3436bf5a8e`  
**Baseline validation:** [SCOPX build validation #1015](https://github.com/eslamg215/SCOPX_IE/actions/runs/46166301015) — all four jobs passed.

## Scope

Read-only review of the current GitHub Actions build-validation workflow and the existing preview/physical-acceptance reports. No production environment, deployment credential, signing key, patient data, or clinical route was accessed or changed.

## Workflow controls observed

- Workflow triggers are pull requests targeting `main` and pushes to `main` or `fix/**`.
- Top-level token permission is restricted to `contents: read`.
- The workflow has separate Windows build, Android preview, browser/PWA acceptance, and PostgreSQL security-smoke jobs.
- PostgreSQL tests use a disposable CI service database and a dedicated least-privilege runtime role for API integration tests.
- Android and Windows outputs are preview artifacts; artifact retention is seven days.
- The workflow contains no production deployment or release-publishing job.
- CI verifies package contents and automated tests; it does not run on the user's physical devices.

## Findings and follow-up

1. **Third-party action pinning:** Actions are referenced by version tags (for example, `@v4` and `@v5`), not immutable full commit SHAs. Before any production/release pipeline is introduced, pin each third-party action to a reviewed full commit SHA and retain a version comment.
2. **Preview artifact lifecycle:** The seven-day retention is suitable for short-lived CI previews but not durable release distribution. A separately approved release process should define artifact retention, provenance, signing, checksums, and access controls.
3. **Release signing:** Android is a debug preview; Windows is an unsigned preview. No production signing or store publication is configured. Signing credentials must never be added to this development workflow.
4. **Physical acceptance:** Android installation/offline/persistence and Windows launch/offline/persistence checks remain pending on target devices. Record results against Step 101 before claiming device acceptance.
5. **Clinical and operational blockers:** Real capture drivers, timestamp/drop-frame/reconnect/fault testing, production media storage and key management, malware scanning operations, backup/restore, retention/deletion/legal-hold decisions, and independent security/privacy/clinical/regulatory review remain outstanding.
6. **Step 58 approval gate:** Do not implement the global authentication security-event store until the owner explicitly decides both event retention duration and the role authorized to read/export those events.

## Release gate matrix

| Gate | Current state | Evidence / required action |
|---|---|---|
| Automated CI baseline | Passed | Run #1015, all four jobs successful |
| Preview package structure | Passed for run #1009 | Step 104 report and checksums |
| Android physical acceptance | Pending | Complete Step 101 on a real test device |
| Windows physical acceptance | Pending | Complete Step 101 on a real test computer |
| Immutable action pinning | Follow-up required before release pipeline | Review and pin third-party actions |
| Signed Android/Windows release | Not configured | Separate release engineering and key custody approval |
| Production media/security operations | Not ready | Implement and independently validate required controls |
| Retention/deletion/legal hold | Approval pending | Obtain institutional/legal policy decisions |
| Global auth event store | Blocked by Step 58 | Retention and reader/export role approval |
| Clinical/privacy/regulatory validation | Not completed | Independent qualified review and formal acceptance |

## Safety boundary

SCOPX remains a non-clinical development preview. Use synthetic/demo data only. Do not enter real patient identifiers, reports, images, or recordings. Do not connect live capture hardware, enable clinical media routes, apply draft retention/deletion migrations to production, create production signing credentials in CI, deploy publicly, or merge PR #1 as part of this audit.

## Exit result

Step 106 records the current release gates and workflow observations. It does **not** certify production readiness or clinical safety. The next practical acceptance activity is the physical Android and Windows checklist in Step 101; any failures must be fixed and revalidated before the corresponding gate can be marked passed.
