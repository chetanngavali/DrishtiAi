# Release Process & Versioning Policy — Drishti AI

This document defines how **Drishti AI** versions, prepares, verifies, and publishes releases.

---

## 1. Versioning Policy

Drishti AI follows [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) (`MAJOR.MINOR.PATCH[-PRERELEASE]`):

- **MAJOR (`X.0.0`):** Breaking changes to public database schemas, BLE GATT telemetry protocols, or core safety/authentication contracts.
- **MINOR (`1.X.0`):** Backward-compatible new features (e.g., new voice commands, hardware sensors, or caregiver capabilities).
- **PATCH (`1.0.X`):** Backward-compatible bug fixes, accessibility improvements, security patches, and documentation updates.
- **Pre-release (`1.0.0-rc1`):** Release candidates undergoing verification prior to a stable tag.

All notable changes are recorded in [CHANGELOG.md](CHANGELOG.md) using the [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) format.

---

## 2. Release Checklist

Before tagging any release, maintainers must verify:

1. **Changelog Updated:** Move unreleased changes into a dated version heading in [CHANGELOG.md](CHANGELOG.md).
2. **Documentation & Status Accuracy:** Confirm feature status labels in [README.md](README.md) and [ROADMAP.md](ROADMAP.md) match actual verification evidence in [`docs/testing/`](docs/testing/).
3. **Security & Secret Audit:** Confirm zero API keys, signing keystores (`*.jks`), `service_role` tokens, or private user data exist in the diff.
4. **Database & RLS Check (if applicable):** Verify every table includes Row-Level Security policies and migrations are documented.
5. **CI Checks Green:** Confirm all checks in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) pass on the release commit.
6. **Hardware/Device Verification (for app/firmware releases):** Record test pass counts and target device details accurately without fabricating results.

---

## 3. Publishing a Release

1. Ensure the `main` branch contains the approved release commit.
2. Create an annotated Git tag matching the version in `CHANGELOG.md`:
   ```bash
   git tag -a v1.0.0 -m "Release v1.0.0"
   git push origin v1.0.0
   ```
3. Draft a GitHub Release referencing the tag and copy the corresponding release notes from `CHANGELOG.md`.
4. Note any known limitations or blocked features (e.g., synthetic wake-word status) transparently in the release notes.

---

## 4. Security Hotfixes

For urgent security vulnerabilities reported under [SECURITY.md](SECURITY.md), maintainers issue a dedicated patch release (`1.0.X`) targeting remediation within 14 business days and coordinate disclosure after the patch is published.
