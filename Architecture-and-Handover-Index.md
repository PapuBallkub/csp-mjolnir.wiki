# Architecture & Handover Index

This page serves as the master index for **project evaluators**, **security reviewers**, and **incoming maintainers**, connecting the high-level repository guides with all **88 versioned Markdown documents** stored in [`docs/`](https://github.com/PapuBallkub/csp-mjolnir/tree/main/docs).

> **Single Source of Truth Rule:** Architectural specs, database schemas, and ADRs live inside Git under `docs/` so they evolve atomically with code in every PR. This Wiki provides onboarding, external setup guides, and handbooks that point down to `docs/`.

---

## 1. Core Architecture & Requirements (`docs/` Root & `overview/`)

| Document | Scope & Highlights | Link |
| :--- | :--- | :--- |
| **Docs Front Door** | Guided reading order for newcomers | [`docs/README.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/README.md) |
| **Software Design Document (v1.1)** | Full SDD covering C4 views, all 50 REST routes, auth flows, analytics, and SRS RTM | [`docs/design-document.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/design-document.md) |
| **Requirements (SRS v0.3 Summary)** | Public summary of `FR-01`–`FR-24`, `NFR-01`–`NFR-17`, access classes, and proposal crosswalk | [`docs/requirements.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/requirements.md) |
| **Project Map** | Line-by-line index of every file in `client/`, `server/`, and `docs/` + ADR registry (`0001–0044`) | [`docs/project-map.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/project-map.md) |
| **System & Feature Overviews** | High-level system architecture, Express feature slices, public visibility gate, and analysis logic | [`docs/overview/`](https://github.com/PapuBallkub/csp-mjolnir/tree/main/docs/overview) |
| **Domain Glossary** | Thai procurement terminology (ราคากลาง, Circular ว 214, e-GP announcement codes) | [`docs/glossary.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/glossary.md) |
| **Deployment Checklist** | Pre-release production checklist (`NODE_ENV`, cookies, ClamAV, SMTP, `TRUST_PROXY_HOPS`) | [`docs/deployment-checklist.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/deployment-checklist.md) |

---

## 2. Database Design (`8` Schema Docs covering `14` Mongoose Models)

Central ER diagram & ownership matrix: [`docs/overview/data-model.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/overview/data-model.md)

| Schema Document | Collections Covered |
| :--- | :--- |
| [`tor-schema.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/database/tor-schema.md) | `tors` (`Tor`: raw feed fields, package hashes, OCR text, status, amendments) |
| [`tor-insight-schema.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/database/tor-insight-schema.md) | `torinsights`, `torinsightversions` (`TorInsight` normalized facts & rollback snapshots) |
| [`user-schema.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/database/user-schema.md) | `users` (`User`: auth credentials, role, capability profile, watchlist, consent) |
| [`email-token-schema.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/database/email-token-schema.md) | `emailtokens` (`EmailToken`: SHA-256 verification & reset tokens with TTL) |
| [`notification-schema.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/database/notification-schema.md) | `notifications` (`Notification`: immutable alert snapshots & email dispatch state) |
| [`technology-schema.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/database/technology-schema.md) | `technologies` (`Technology`: canonical vocabulary, aliases & user requests) |
| [`title-screen-schema.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/database/title-screen-schema.md) | `titlescreens` (`TitleScreen`: Gemini batch IT scope verdict cache) |
| [`pipeline-run-schema.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/database/pipeline-run-schema.md) | `pipelineruns`, `pipelinelocks`, `pipelinefailures`, `feedpolls`, `ingestionlogs`, `requeststreaks` |

---

## 3. Feature Specifications, Data Sources & ADRs

- **Feature Specifications (`docs/features/` — `8` docs):** TOR Detail UI ([`tor-detail-page.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/features/tor-detail-page.md)), Reality Check & Lock-Spec Overview ([`reality-check-and-benchmarking.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/features/reality-check-and-benchmarking.md)), Comparable Projects ([`comparable-projects-matching.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/features/comparable-projects-matching.md)), Price Benchmarks ([`price-benchmark-calculations.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/features/price-benchmark-calculations.md)), Lock-Spec Rules ([`lock-spec-risk-detection.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/features/lock-spec-risk-detection.md)), Watchlist Changes ([`watchlist-changes.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/features/watchlist-changes.md)), Notifications & Alerts ([`notifications-and-alerts.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/features/notifications-and-alerts.md)), and Pipeline Administration ([`pipeline-administration.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/features/pipeline-administration.md)).
- **Data Sources (`docs/data-sources/` — `4` docs):** [`data_flow_architecture.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/data-sources/data_flow_architecture.md), [`process3_gprocurement.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/data-sources/process3_gprocurement.md), [`process5_gprocurement.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/data-sources/process5_gprocurement.md), [`data_go_th.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/data-sources/data_go_th.md).
- **Architecture Decision Records (`docs/decisions/` — `44` ADRs + `3` Design Plans):** Full table with summaries in [`docs/project-map.md#docsdecisions`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/project-map.md#docsdecisions). Key recent ADRs include `0039` (peppered bcrypt), `0040` (ClamAV scanning), `0041` (email verification before account creation), `0042` (password policy/reset), `0043` (structured security logs), and `0044` (10× price scale guardrails).

---

## 4. Security Architecture & Verification (`docs/security/` & CI)

| Control Area | Verification Evidence | Link |
| :--- | :--- | :--- |
| **OWASP ASVS v5.0 Chapter 3** | Frontend security headers, CSP, `__Host-` cookie hardening | [`v03-web-frontend-security.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/security/v03-web-frontend-security.md) |
| **OWASP ASVS Chapter 7** | 24h JWT cookie sessions, PKCE OAuth state, `tokenVersion` revocation | [`v07-session-management.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/security/v07-session-management.md) |
| **OWASP ASVS Chapter 13** | Paced requests (`≤ 1 req/sec`), connection pooling, secrets isolation | [`v13-configuration-and-secrets.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/security/v13-configuration-and-secrets.md) |
| **OWASP ASVS Chapter 14** | 5-tier data classification, `no-store` headers, versioned retention | [`v14-data-protection.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/security/v14-data-protection.md) |
| **OWASP ASVS Chapter 15** | SBOM, decoupled AI worker processes, input validation & escaping | [`v15-secure-coding-and-architecture.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/security/v15-secure-coding-and-architecture.md) |
| **OWASP ASVS Chapter 16** | Multi-layer security logging (`securityEvent`), PII hashing, fail-secure errors | [`v16-security-logging-and-error-handling.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/security/v16-security-logging-and-error-handling.md) |
| **SAST (GitHub CodeQL)** | Automated static taint tracking in CI | [`sast-codeql-guide.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/security/sast-codeql-guide.md) |
| **DAST (OWASP ZAP)** | Automated baseline vulnerability scanning workflow | [`dast-zap-guide.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/security/dast-zap-guide.md) |

---

## 5. Automated QA & Handover Inventory

- **Automated Test Suites (`90` suites total):**
  - `client/test/`: **14 suites**, **102 / 102 passing** (`npm --prefix client test`) + ESLint (`npm --prefix client run lint`)
  - `server/test/`: **76 suites**, **765 passing** / **777 total** (`12` conditional Google OAuth skips when `GOOGLE_*` env vars are unset; `0` failures)
- **Operational Tooling:** `17` CLI scripts in `server/scripts/` · Docker Compose stack + ClamAV profile · PR checklist ([`.github/pull_request_template.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/.github/pull_request_template.md)) · Coding & AI agent rules ([`AGENTS.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/AGENTS.md), [`CONTRIBUTING.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/CONTRIBUTING.md)).
