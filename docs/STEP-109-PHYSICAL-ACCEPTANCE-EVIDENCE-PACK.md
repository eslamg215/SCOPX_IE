# Step 109 — Physical Preview Acceptance Evidence Pack

Date: 2026-11-28
Branch: `fix/database-runtime-security`

## Purpose

Make the already-defined Step 101 Android and Windows checks reproducible and easy to report. This document does not mark any physical device as tested.

## Required evidence (synthetic data only)

For each device, record:
- Device model and OS version.
- Artifact workflow run number and artifact name.
- Install/extraction result and first-launch result.
- Offline launch result with airplane mode/network disabled.
- Synthetic record persistence after closing and reopening.
- Image import result (Android only where supported).
- JSON backup/export result and whether the exported file can be opened.
- Exact error text and the action immediately before it.
- Date/time of test and tester initials (no patient or personal identifiers).

## Result vocabulary

Use only:
- `PASS`: observed successfully on the physical device.
- `FAIL`: attempted and failed; attach sanitized error details.
- `BLOCKED`: could not attempt due to a prerequisite.
- `NOT TESTED`: no physical attempt made.

A CI green result must never be copied into a physical-device result.

## Android test record

| Check | Result | Evidence / sanitized notes |
|---|---|---|
| Install debug preview APK | NOT TESTED | |
| First launch and offline demo | NOT TESTED | |
| Navigate demo sections | NOT TESTED | |
| Synthetic record persists after restart | NOT TESTED | |
| Supported image import | NOT TESTED | |
| JSON backup/export | NOT TESTED | |
| Airplane-mode use and reload | NOT TESTED | |

## Windows test record

| Check | Result | Evidence / sanitized notes |
|---|---|---|
| Extract complete x64 package | NOT TESTED | |
| Launch `SCOPX.Workstation.exe` | NOT TESTED | |
| Open Offline Demo and navigate | NOT TESTED | |
| Synthetic record persists after restart | NOT TESTED | |
| Local backup/export | NOT TESTED | |
| Network-disabled offline use | NOT TESTED | |

## Failure handling

1. Do not use real patient information, identifiers, clinical media, or production credentials.
2. Preserve the exact artifact and workflow run number used.
3. Record sanitized error text and reproduction steps.
4. Open a focused fix on the same working branch; do not silently change the result to PASS.
5. Re-run CI after code changes, then repeat the failed physical check.

## Exit criteria

Physical acceptance remains **PENDING** until a real Android device and a real Windows computer have been tested and the table above is updated with observed results. This report is a test protocol only, not evidence of successful physical operation.

## Release boundary

The preview is unsigned and non-clinical. No real capture hardware, clinical media endpoints, production deployment, or clinical workflow is authorized by this document. PR #1 remains unmerged unless separately approved.
