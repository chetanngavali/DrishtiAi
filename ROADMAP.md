# Roadmap — Drishti AI

This roadmap outlines completed, ongoing, and planned milestones for **Drishti AI**. Statuses follow the project's strict engineering honesty policy: only capabilities backed by documented verification are marked as completed.

---

## ✅ Completed Milestones

### `v0.1.0` — Project Inception *(2026-08-01)*
- Initial project vision, accessibility-first principles, and native Kotlin + Jetpack Compose setup.

### `v0.9.0` — Core Prototype *(2026-09-15)*
- CameraX preview and Google ML Kit on-device text recognition with spoken TTS feedback.
- Initial ESP32 smart cane prototype with single-zone handle vibration alert.
- Initial Supabase authentication setup and base profile schemas.
- Emergency SOS button with 5-second countdown timer.

### `v1.0.0-rc1` — Release Candidate 1 *(2026-10-26)*
- **Two-Sided Live Telemetry:** End-to-end GPS/device status streaming from Android ward device to Supabase PostgreSQL and parent dashboard live map.
- **Voice-Driven Calendar & Event Scheduling:** Multi-turn conversational event creation, natural language time parsing, Room persistence, exact `AlarmManager` wakeups, and boot restoration.
- **Hands-Free Telephony & Call Control:** Incoming call detection, zero-cloud local caller ID (`ContactsContract.PhoneLookup`), ringing auto-listen mode, and voice call controls across English, Hindi, and Marathi.
- **Indoor-to-Outdoor Visual Egress:** Optical doorway/portal tracking with estimated monocular depth and handoff to Google Maps walking navigation.
- **Offline Outbox Synchronization:** Room relational outbox with `ConnectivityManager.NetworkCallback` automatic flush on reconnection.
- **Cryptographic Guardian Pairing & RLS:** Salted SHA-256 6-character pairing codes, 10-minute expiry, 5-attempt lockout, ward revocation sovereignty, and 100% Row-Level Security enforcement across 21 tables.
- **Documentation Suite:** 26 modular guides covering Android, hardware, backend, offline-first sync, safety, and testing under [`docs/`](docs/).

---

## 🔄 Ongoing & Active Work

- **Open-Source Readiness & Governance:** Standardizing contributor workflows, issue/PR templates, CI documentation checks, release policies, and architectural decision records.
- **Release Candidate Stabilization:** Addressing feedback from RC-1 testing and preparing for the general `v1.0.0` stable release.

---

## 🗺️ Planned Milestones

- **Background Sync Hardening (`WorkManager`):** Migrate the standalone network listener in `SosSyncManager.kt` to Android `WorkManager` for more resilient background retry and scheduling across OEM battery optimizations.
- **Public Android/Firmware CI:** Once the full Android/Gradle and ESP32 firmware source trees are integrated into the public repository, enable automated build, unit test (`./gradlew testDebugUnitTest`), and static analysis workflows in GitHub Actions.
- **Accessibility & Multilingual Expansion:** Expand TalkBack verification and refine offline voice command coverage across English, Hindi, and Marathi based on community feedback.

---

## 🚧 Blocked Items

- **Custom Wake-Word Engine ("Hello Drishti"):** Currently **blocked** pending collection of a real-world human speech dataset across diverse Indian accents. The existing `hello_drishti_float.tflite` model was trained solely on synthetic Edge-TTS audio (0 human samples) and is not approved for production release. In the interim, voice commands operate via on-demand microphone activation and ringing auto-listen mode.

---

## How to Contribute

Interested in helping with an item on this roadmap? Review [CONTRIBUTING.md](CONTRIBUTING.md) and open or comment on an issue using the [Feature Request template](.github/ISSUE_TEMPLATE/feature_request.md).
