# Step 110 — Android and Windows Release / Signing Readiness Review

Date: 2026-11-28  
Branch: `fix/database-runtime-security`  
Baseline commit: `c3545ca75c4c9e1cc1dcd7022b24e5e396e029aa`  
CI baseline: [Build validation #1029](https://github.com/eslamg215/SCOPX_IE/actions/runs/46184938264) — all four jobs passed.

## Scope

Read-only inspection of the Android Gradle configuration, Android project notes, and the GitHub Actions build-validation workflow. This step inventories what is present and what is still required for a separately approved signed distribution. It does not create or use signing keys, configure release signing, publish to an app store, sign Windows binaries, or deploy anything.

## Verified current configuration

### Android

- Application ID: `com.scopx.mobile`.
- Current version metadata: `versionCode = 1`, `versionName = "0.1.0"`.
- `minSdk = 26` (Android 8.0); `targetSdk = 35`; `compileSdk = 35`.
- Java/Kotlin bytecode target: 17.
- The app module has no `signingConfigs` or release signing configuration.
- CI runs `assembleDebug` and uploads `app-debug.apk`; the workflow does not build an Android App Bundle (`.aab`) or a signed release APK.
- The project README explicitly describes the APK as a debug preview, not production-signed.

### Windows

- CI publishes a self-contained `win-x64` single-file workstation preview.
- No Authenticode signing, installer/MSIX packaging, release channel, or update mechanism is configured in the reviewed workflow.
- The uploaded Windows output is a short-lived preview artifact (seven-day CI retention), not a durable signed release.

### Shared distribution controls

- The workflow has `contents: read` permission and no release publishing or deployment job.
- Preview artifact retention is seven days.
- Third-party GitHub Actions still use mutable major-version tags; Step 108 records the need to verify and pin immutable upstream SHAs before introducing a production/release workflow.

## Release-readiness matrix

| Requirement | Current state | Required before distribution |
|---|---|---|
| Android debug preview | Built in CI | Physical device acceptance still pending |
| Android release signing | Not configured | Owner-approved key custody, protected signing workflow, signed build verification |
| Google Play package | No AAB/release workflow | Configure and validate release bundle, Play Console ownership and policy review |
| Android versioning | 1 / 0.1.0 | Define version increment and compatibility policy |
| Windows preview | Self-contained unsigned win-x64 | Physical acceptance on supported Windows machines |
| Windows code signing | Not configured | Authenticode certificate procurement, custody, timestamping and signature verification |
| Windows installer/update | Not configured | Decide installer/MSIX format, upgrade/uninstall behavior and update channel |
| Artifact retention | 7 days for CI previews | Approved durable retention, access, provenance and checksum policy |
| Supply-chain pinning | Mutable action tags remain | Verify official upstream full SHAs and pin before release workflow |
| Clinical/production approval | Not granted | Independent security, privacy, clinical safety, regulatory and operational sign-off |

## Safe release engineering sequence

1. Complete Step 101/109 physical acceptance on real Android and Windows test devices using synthetic data only.
2. Decide who owns Android upload-key/app-signing custody and Windows code-signing certificate custody; document access, backup, recovery, rotation and revocation.
3. Establish a protected release workflow separate from this development CI. Never commit keystores, passwords, certificates, or private keys.
4. Use narrowly scoped protected secrets or a managed signing service; restrict who can trigger signing and require reviewed source commits.
5. Pin third-party actions to verified full commit SHAs, pin container images by digest, and define dependency update review.
6. Produce release candidates with immutable version identifiers, checksums, build provenance/SBOM and signature-verification evidence.
7. Test install, upgrade, rollback/uninstall, offline behavior and data preservation on supported devices before any public distribution.
8. Obtain legal, privacy, security, clinical and regulatory approvals appropriate to the intended deployment before enabling clinical use.

## Explicit non-actions and blockers

- No signing secret, certificate, keystore, or production credential was created, requested, read, or stored.
- No release signing configuration, AAB, Windows installer, store upload, public deployment, clinical route, or production media endpoint was activated.
- PR #1 remains open and unmerged.
- Physical Android and Windows acceptance remains pending.
- Real capture hardware integration, production media security/key management, retention/deletion/legal-hold decisions, Step 58 audit-store approval, and independent clinical/privacy/security/regulatory review remain outstanding.
- Use synthetic/demo data only. Do not enter real patient identifiers, reports, images, or recordings into this preview.

## Exit result

Step 110 is complete as a documented configuration and readiness inventory. It is **not** a signed release, app-store submission, Windows production installer, physical acceptance, or clinical/production readiness certification. Release signing must be a separately reviewed and explicitly approved activity.
