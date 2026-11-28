# Step 104 — Latest green build package verification

**Review date:** 28 November 2026  
**Branch:** `fix/database-runtime-security`  
**Commit:** `299b8c0c26cee6ca1069cd167495c2425330cee2`  
**Workflow run:** [SCOPX build validation #1009](https://github.com/eslamg215/SCOPX_IE/actions/runs/46162705631)

## CI result

Run #1009 completed successfully. All four jobs concluded `success`:

- Browser acceptance tests for the offline web demo.
- Android debug APK build, endpoint-policy unit tests, and APK asset-integrity verification.
- API and Windows workstation build, authentication/cryptography regression tests, and Windows package completeness.
- PostgreSQL migrations, grants, RLS smoke tests, and API integration tests using the least-privilege runtime role.

## Artifact verification

Both artifacts were downloaded from run #1009 (not reused from the earlier run #1006) and inspected locally.

| Artifact | Artifact ID | Size | Verification |
|---|---:|---:|---|
| Android debug preview ZIP | `15270252434` | 2,961,756 bytes | Contains `app-debug.apk` |
| Windows x64 preview ZIP | `15270631490` | 47,236,827 bytes | Contains workstation executable, PDB, and bundled web demo |

The extracted APK is 3,261,879 bytes. Its ZIP structure contains the seven expected bundled entries under `assets/scopx/`: install/test guide, JavaScript, SVG icon, HTML, web manifest, CSS, and service worker.

The Windows ZIP contains:
- `SCOPX.Workstation.exe`
- `SCOPX.Workstation.pdb`
- `DemoWeb/index.html`
- `DemoWeb/app.js`
- `DemoWeb/INSTALL-AND-TEST.md`
- `DemoWeb/assets/icon.svg`
- `DemoWeb/manifest.webmanifest`
- `DemoWeb/styles.css`
- `DemoWeb/sw.js`

## SHA-256 checksums

- Android artifact ZIP: `b72da4511c7818f705a047b807c9d2ce9562385a364d1ee61ba35af0b68794cf`
- Windows artifact ZIP: `ef5d5484b7ce1a7c66faf6602725e7cb47fc96ebcf5c7ee01bad722aaded8ee1`
- Extracted Android APK: `4d88fbc4fb9caf27701ff1df8d11648bdad4ae06c2dbad4831ae10b4ab03f02b`

## Interpretation and remaining acceptance

This verifies CI success and package structure for the specified commit. It does not verify installation or runtime behavior on the user's physical devices, nor clinical safety.

The Android artifact is a debug preview APK, not a store-ready signed release. The Windows artifact is an unsigned preview ZIP, not a signed installer.

Physical Android and Windows acceptance remains outstanding. Use synthetic data only. Production deployment, real patient data, clinical media endpoints, and real capture hardware remain out of scope and disabled. Retention/deletion/legal-hold decisions, the Step 58 authentication-event approval gate, production media security, and independent security/privacy/clinical/regulatory review remain blockers.

PR #1 remains draft and unmerged.
