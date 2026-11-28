# Step 112 — Pin Third-Party GitHub Actions to Reviewed Commits

Date: 2026-11-28  
Branch: `fix/database-runtime-security`  
Workflow: `.github/workflows/build-validation.yml`  
Commit: `fdc662e636768fde5cdafb61621c34fcdfe53059`

## Scope and method

Replaced mutable major-version references in the build-validation workflow with full 40-character commit SHAs. Each SHA was resolved from the corresponding action repository's official Git ref for the version tag used by the workflow. The Gradle v4 tag is annotated; its signed tag metadata reported `verified: true` and resolved through v4.4.3 to the pinned commit.

This is a targeted pinning improvement, not a full software-supply-chain audit. It does not prove that every dependency is vulnerability-free or that the build is reproducible.

## Pins applied

| Action | Upstream tag resolved | Pinned commit |
|---|---|---|
| `actions/checkout` | `v4` | `11d5960a326750d5838078e36cf38b85af677262` |
| `actions/setup-dotnet` | `v4` | `67a3573c9a986a3f9c594539f4ab511d57bb3ce9` |
| `actions/setup-java` | `v4` | `cf277c60eb25467037889841efdb72551f06f6c3` |
| `actions/setup-python` | `v5` | `a26af69be951a213d495a4c3e4e4022e16d87065` |
| `actions/upload-artifact` | `v4` | `ea165f8d65b6e75b540449e92b4886f43607fa02` |
| `android-actions/setup-android` | `v3` | `9fc6c4e9069bf8d3d10b2204b1fb8f6ef7065407` |
| `gradle/actions/setup-gradle` | `v4` / `v4.4.3` | `ed408507eac070d1f99cc633dbcf757c94c7933a` |

## Upstream references

- [actions/checkout v4 tag](https://github.com/actions/checkout/tree/11d5960a326750d5838078e36cf38b85af677262)
- [actions/setup-dotnet v4 tag](https://github.com/actions/setup-dotnet/tree/67a3573c9a986a3f9c594539f4ab511d57bb3ce9)
- [actions/setup-java v4 tag](https://github.com/actions/setup-java/tree/cf277c60eb25467037889841efdb72551f06f6c3)
- [actions/setup-python v5 tag](https://github.com/actions/setup-python/tree/a26af69be951a213d495a4c3e4e4022e16d87065)
- [actions/upload-artifact v4 tag](https://github.com/actions/upload-artifact/tree/ea165f8d65b6e75b540449e92b4886f43607fa02)
- [android-actions/setup-android v3 tag](https://github.com/android-actions/setup-android/tree/9fc6c4e9069bf8d3d10b2204b1fb8f6ef7065407)
- [gradle/actions v4.4.3 signed tag commit](https://github.com/gradle/actions/tree/ed408507eac070d1f99cc633dbcf757c94c7933a)

## Remaining supply-chain work

- The PostgreSQL service image is still referenced by a mutable tag `postgres:17-alpine`; a reviewed immutable image digest remains a follow-up.
- Build SDK selectors such as .NET `10.0.x` and Python `3.x` intentionally float within their selected release lines; define a controlled update cadence or exact patch pinning policy for release builds.
- Gradle and Maven dependencies should have dependency locking/checksum verification and an automated vulnerability review policy before release use.
- Revisit action pins through an explicit update process: review upstream release notes, resolve the official tag, inspect the commit, update the SHA and comment together, then run the full CI matrix.
- This workflow still creates unsigned preview artifacts only. Do not add release signing or deployment credentials to it.

## Safety boundary

No secrets, signing keys, patient data, deployment permissions, clinical routes, or production resources were accessed or changed. PR #1 remains open and unmerged. SCOPX remains a synthetic-data-only, non-clinical preview pending physical acceptance and independent security, privacy, clinical and regulatory review.

## Exit result

The seven third-party action references previously identified in Step 108 are now pinned to full commit SHAs in the development validation workflow. CI validation of this commit is required before Step 112 can be marked complete.
