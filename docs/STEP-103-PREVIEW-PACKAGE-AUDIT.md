# Step 103 — Preview package audit and CI checkpoint

**Review date:** 28 November 2026  
**Branch:** `fix/database-runtime-security`  
**Reviewed commit:** `9cba101bd0647ad329010851d1d5c65d878f4719`  
**Workflow:** [SCOPX build validation — run #1006](https://github.com/eslamg215/SCOPX_IE/actions/runs/46024553449)

## Automated validation result

All four workflow jobs completed successfully:

1. PostgreSQL migrations, grants, RLS smoke tests, and API integration tests using the least-privilege runtime role.
2. Browser acceptance tests for the offline PWA demo.
3. API and Windows workstation build, authentication/cryptography regression tests, and Windows package completeness checks.
4. Android debug APK build, endpoint-policy unit tests, and APK asset-integrity verification.

## Downloaded artifact inspection

Artifacts were downloaded from run #1006 and inspected as ZIP archives.

| Package | Artifact | Verified contents |
|---|---|---|
| Android | `SCOPX.Android-debug-preview` | Contains `app-debug.apk`; APK ZIP contains all six canonical demo assets under `assets/scopx/`: HTML, CSS, JavaScript, manifest, service worker, and icon. |
| Windows | `SCOPX.Workstation-win-x64-preview` | Contains `SCOPX.Workstation.exe`, PDB, and the complete `DemoWeb/` runtime set: HTML, CSS, JavaScript, manifest, service worker, icon, and install/test instructions. |

Artifact IDs:
- Android: `15210393605`
- Windows: `15210568513`

Both artifacts were unexpired at review time. GitHub Actions artifacts are temporary downloads and may expire; retrieve the latest successful run artifact if these are no longer available.

## What this audit does and does not prove

- The CI jobs and package-structure checks passed for the reviewed commit.
- The Android package is a **debug preview APK**, not a Play Store release or production-signed build.
- The Windows package is an unsigned preview ZIP containing the workstation executable; it is not a signed installer.
- ZIP/APK inspection confirms expected files are present. It does not prove installation, device compatibility, runtime behavior on the user's hardware, or clinical safety.
- Physical Android and Windows acceptance remains pending and must be performed by the user on the target devices using synthetic data only.

## Remaining release blockers

- Complete the physical acceptance checklist in [Step 101](STEP-101-POST-BUILD-PHYSICAL-ACCEPTANCE.md).
- Validate actual endoscopy capture hardware, drivers, frame timestamps, dropped-frame handling, reconnect behavior, codecs, and fault recovery.
- Complete production media storage, encryption/key management, malware scanning operations, secure backup/restore, and streaming controls.
- Obtain institutional/legal decisions for retention, deletion, and legal holds.
- Decide the retention period and authorized reader/export role before implementing the global authentication security-event store (see the pending Step 58 approval gate).
- Complete independent security, privacy, clinical, and regulatory review.

## Safety boundary

Development preview only. Use synthetic data. Do not enter real patient identifiers, reports, images, or recordings. Clinical media endpoints and report-signing endpoints remain unmapped; no real capture hardware or production deployment is enabled. Pull request #1 remains draft and unmerged.
