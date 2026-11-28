# Step 108 — CI Supply-Chain and Dependency Review

Date: 2026-11-28
Branch: `fix/database-runtime-security`

## Scope

Reviewed `.github/workflows/build-validation.yml` at the current branch head after Step 107. This is a static configuration review; it is not an independent security audit.

## Findings

- Workflow permissions are explicitly restricted to `contents: read`.
- Pull-request and push executions share a branch-based concurrency group and cancel superseded runs.
- Each job has a finite timeout (Windows/API 35 minutes, Android 25 minutes, browser 15 minutes, PostgreSQL 20 minutes).
- The workflow builds unsigned Android and Windows preview artifacts only; it contains no release signing or production deployment step.
- Third-party GitHub Actions are referenced by mutable major-version tags (`actions/checkout@v4`, `actions/setup-dotnet@v4`, `actions/setup-java@v4`, `actions/setup-python@v5`, `actions/upload-artifact@v4`, `android-actions/setup-android@v3`, `gradle/actions/setup-gradle@v4`). These are not immutable supply-chain pins.
- Some build dependencies are versioned (Java 17, Gradle 8.9, .NET 10 SDK, Python 3.12 for the browser test, Playwright 1.55.0, PostgreSQL 17 Alpine); other tools use floating patch/minor selectors such as .NET `10.0.x` and Python `3.x`.

## Decision and safe boundary

Do not guess action commit SHAs. Before a production/release workflow is introduced, verify each action's full commit SHA against its official upstream release and review the SHA update process. Also pin container images by digest and define a dependency update policy. This step records the verified inventory and the remaining hardening requirement; it does not claim immutable pinning is complete.

No production deployment, release signing, clinical route activation, or PR merge was performed. Continue to use synthetic data only. The preview builds remain unsigned and are not clinical/production releases.

## Validation

The workflow configuration was inspected on the current branch. CI validation of this documentation commit is required before this step is marked complete. A green CI run validates build/test compatibility, not the security of external action supply chains.
