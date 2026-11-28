# Step 111 — Preview Artifact Integrity and Distribution Evidence

Date: 2026-11-28  
Branch: `fix/database-runtime-security`  
Source commit: `4011ea5c3c21d4af2312584b36a9d160e06ab80e`  
CI run: [Build validation #1031](https://github.com/eslamg215/SCOPX_IE/actions/runs/46185822373) — all four jobs passed.

## Scope

Downloaded the two artifacts produced by the successful CI run, inspected their ZIP contents, extracted the Android APK, and calculated SHA-256 hashes locally. This verifies artifact structure and establishes integrity identifiers for this exact preview build. It is not a malware scan, independent reproducible-build attestation, signature validation, or physical-device test.

## Artifact inventory

| Artifact | GitHub artifact ID | Size | Result |
|---|---:|---:|---|
| `SCOPX.Android-debug-preview` | `15279861359` | 2,961,763 bytes | Downloaded and inspected |
| `SCOPX.Workstation-win-x64-preview` | `15279955724` | 47,236,814 bytes | Downloaded and inspected |

### Android APK

- Extracted file: `app-debug.apk`.
- APK size: 3,261,879 bytes.
- SHA-256: `fc7a34e0dc00da9f9dfdb9bafe33bc8ed383f11cb9bb7f1615a01acc9bf978ae`.
- ZIP structure opened successfully; 429 entries inspected.
- Confirmed seven bundled files under `assets/scopx/`: app.js, index.html, styles.css, manifest.webmanifest, sw.js, assets/icon.svg, and INSTALL-AND-TEST.md.

### Windows preview package

- ZIP size: 47,236,814 bytes.
- SHA-256: `88d5238d3a7117426b2a0d02ff5779f835c1d1076e490060fe598d0b13a06544`.
- ZIP structure opened successfully.
- Confirmed `SCOPX.Workstation.exe` and all six required offline demo assets: index.html, app.js, styles.css, manifest.webmanifest, sw.js, and assets/icon.svg.

## Distribution and verification guidance

- Treat these hashes as identifiers for the exact files from CI run #1031. Recalculate SHA-256 after downloading to verify the transfer.
- Download artifacts only from the linked successful GitHub Actions run and check the artifact name and source commit.
- GitHub Actions preview artifacts currently have seven-day retention; they are temporary and are not a durable distribution channel.
- The Android APK is an unsigned debug preview. The Windows executable/package is unsigned. Neither is a production release.
- Do not use these previews with real patient information, clinical images, or live capture hardware.

## Exit result

The two CI artifacts were successfully downloaded and their expected package contents were verified. This closes the artifact-structure and checksum-evidence task for run #1031 only.

Physical Android and Windows acceptance remains pending. No signing keys, production credentials, public release, app-store upload, deployment, clinical route activation, or PR merge was performed.
