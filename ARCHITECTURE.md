# Architecture Overview — Drishti AI

This document provides a concise high-level summary of the **Drishti AI** technical architecture and key engineering decisions. For full diagrams, schemas, and specifications, see [`docs/system-architecture.md`](docs/system-architecture.md) and the modular guides in [`docs/`](docs/).

---

## 1. Four-Tier Distributed Ecosystem

Drishti AI is organized across four decoupled tiers designed for **Accessibility First**, **Offline-First Resilience**, and **Privacy & Security by Design**:

| Tier | Component | Primary Stack | Responsibility |
| :--- | :--- | :--- | :--- |
| **1. Embedded Edge** | Smart Cane | ESP32 / ESP32-CAM, FreeRTOS, VL53L0X ToF Lidar, BLE 4.2 (NUS) | Autonomous 10 Hz obstacle ranging, median filtering, $\le 50\,\text{ms}$ handle haptic/buzzer alerts, and BLE/Wi-Fi telemetry |
| **2. Mobile Client** | Ward Android App | Kotlin 1.9, Jetpack Compose, Material 3, CameraX, ML Kit, Room | On-device OCR/object perception, multilingual voice assistant (EN/HI/MR), hands-free telephony, local calendar alarms, and offline outbox |
| **3. Cloud Backend** | Supabase Platform | PostgreSQL 15, PostgREST, GoTrue Auth, Realtime, Deno Edge Functions | Multi-tenant persistence across 21 tables with 100% RLS, cryptographic guardian pairing RPCs, and `voice-ai` gateway (`gemini-1.5-flash`) |
| **4. Guardian Client** | Parent Dashboard | Jetpack Compose, Google Maps, Supabase Realtime WebSocket | Live GPS/battery status monitoring and Emergency SOS tracking strictly scoped to approved guardians |

---

## 2. Key Engineering Decisions

### 2.1 Autonomous Safety at the Edge
- **Decision:** Run VL53L0X laser ranging and haptic/buzzer alerting on ESP32 Core 1 independent of Bluetooth connectivity.
- **Rationale:** Visually impaired users cannot depend on smartphone pairing, OS scheduling, or network latency for immediate obstacle warnings.

### 2.2 On-Device Perception & Zero-Cloud Privacy
- **Decision:** Execute OCR (ML Kit), object detection, and caller identification (`ContactsContract.PhoneLookup`) strictly on-device.
- **Rationale:** Eliminates cloud latency for core assistive tasks and guarantees personal video streams and contact lists never leave the user's handset.

### 2.3 Offline-First Local Outbox
- **Decision:** Persist emergency SOS sessions, telemetry snapshots, and calendar events to local Room SQLite storage first, then synchronize asynchronously via `ConnectivityManager.NetworkCallback` (with planned migration to `WorkManager`).
- **Rationale:** Safety and scheduling features must remain reliable in tunnels, basements, and low-connectivity areas.

### 2.4 Database-Layer Tenant Isolation (RLS)
- **Decision:** Enforce Row-Level Security (RLS) on 100% of PostgreSQL tables and keep privileged API keys isolated inside Supabase Edge Functions.
- **Rationale:** Prevents unauthorized access or role escalation even if a client token is abused. Pairing codes use salted SHA-256 digests with 10-minute expiry and 5-attempt lockout.

### 2.5 Engineering Honesty for ML Features
- **Decision:** Keep the custom "Hello Drishti" wake-word model marked as **Blocked** until trained on real-world human speech data across diverse Indian accents.
- **Rationale:** Relying on synthetic-only training audio creates unreliable real-world triggers; on-demand activation and ringing auto-listen provide predictable behavior today.

---

## 3. Detailed Documentation Index

- [System Architecture & Sequence Diagrams](docs/system-architecture.md)
- [Android App Architecture](docs/android-app/app-architecture.md)
- [Multilingual Voice Assistant](docs/android-app/voice-assistant.md)
- [Vision, OCR & Hazard Risk Engine](docs/android-app/vision-and-ocr.md)
- [Smart Cane Hardware Overview](docs/hardware/smart-cane-overview.md)
- [Supabase Architecture & Database Schema](docs/backend/supabase-architecture.md)
- [Authentication, Roles & RLS Matrix](docs/backend/authentication-and-roles.md)
- [Offline Synchronization & Conflict Resolution](docs/offline-first/synchronization.md)
- [Testing Strategy & Verification Records](docs/testing/test-strategy.md)
