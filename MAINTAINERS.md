# Maintainers & Governance — Drishti AI

This document defines the maintainers, core responsibilities, and governance model for **Drishti AI**.

---

## 1. Project Maintainers

Drishti AI is maintained by its multidisciplinary founding team. Responsibilities reflect the actual roles documented in [README.md](README.md).

| Name | GitHub | Role & Focus Area |
| :--- | :--- | :--- |
| **Chetan Gavali** | [@chetanngavali](https://github.com/chetanngavali) | **Android Security Tester & Hardware Developer** — Application security testing, RBAC/auth validation, ESP32/VL53L0X smart cane hardware, BLE telemetry, SOS integration, and technical documentation |
| **Suyesh** | [@suyashsonawane29-pixel](https://github.com/suyashsonawane29-pixel) | **Android Developer & Researcher** — Android features, UI workflows, voice commands, accessibility modules, issue investigation, and testing |
| **Vedika Chandratre** | [@Vedika-Prashant-Chandratre](https://github.com/Vedika-Prashant-Chandratre) | **Database Management Specialist & Researcher** — Database schema design, Supabase data structures, authentication/guardian relationship data, integrity & access-control testing |
| **Poonam Sapte** | [@poonamsapte](https://github.com/poonamsapte) | **Web Application Tester & Researcher** — Web functionality testing, defect documentation, authorized security/usability testing, and test reporting |
| **Samyak** | [@Samyak01AI](https://github.com/Samyak01AI) | **Web Developer & Tester** — Web components, responsive interfaces, functional testing, and defect resolution |
| **Pranit** | [@pra77a8](https://github.com/pra77a8) | **Web Application Developer & Tester** — Web features, cross-device compatibility, functional/regression testing, and documentation |

---

## 2. Maintainer Responsibilities

Maintainers are responsible for upholding Drishti AI's engineering principles:

1. **Review & Merge Pull Requests:** Verify code/documentation quality, accessibility impact, security boundaries, and adherence to [CONTRIBUTING.md](CONTRIBUTING.md).
2. **Triage Issues:** Label, prioritize, and respond to bug reports and feature requests submitted through `.github/ISSUE_TEMPLATE/`.
3. **Security & Privacy Oversight:** Ensure no secrets, private credentials, personal phone numbers, or unapproved telemetry leaks enter the repository. Coordinate vulnerability disclosures as defined in [SECURITY.md](SECURITY.md).
4. **Release Management:** Maintain versioning, changelog entries, and release readiness checks according to [RELEASE.md](RELEASE.md).
5. **Engineering Honesty:** Keep feature status labels (`Verified`, `Partially Implemented`, `Planned`, `Blocked`) accurate and backed by empirical verification records in [`docs/testing/`](docs/testing/).

---

## 3. Governance & Decision-Making

- **Consensus-First:** Technical and architectural decisions are discussed via GitHub Issues or Pull Requests and decided by rough consensus among the relevant area maintainers.
- **Security & Safety Veto:** Any change affecting Emergency SOS, Row-Level Security (RLS), guardian pairing cryptography, or on-device privacy guarantees requires explicit review by the security/database maintainer(s) before merging.
- **Code of Conduct:** All maintainers and contributors are expected to follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

---

## 4. Becoming a Maintainer

Active contributors who consistently demonstrate thoughtful code or documentation reviews, follow accessibility and security standards, and support community issues may be nominated as maintainers by existing core maintainers.
