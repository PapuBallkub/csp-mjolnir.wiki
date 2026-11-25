# GIPDP — Government IT Procurement Discovery Platform Wiki

Welcome to the official Wiki for **GIPDP** (*csp-mjolnir*): an AI-powered platform that collects Thai government software/IT procurement notices from **e-GP** and **data.go.th**, normalizes dense TOR PDFs into plain-language Thai summaries, and surfaces **Price Reality Checks**, **Circular ว 214 Lock-Spec Risk** signals, **Amendment Diffs**, and **Capability Matchmaking** for Thai SMEs and freelance developers.

> **Third-Party Discovery Disclaimer:** GIPDP is an independent discovery and analysis tool — not a bidding assistant and never legal advice. All official procurement announcements, document downloads, and bid submissions take place on the Comptroller General's Department e-GP portal ([gprocurement.go.th](https://www.gprocurement.go.th)).

---

## Start Here — Choose Your Role

| If you are… | Start with |
| :--- | :--- |
| **Evaluating or grading the project** | [[Architecture & Handover Index|Architecture-and-Handover-Index]] for the complete doc map (`88` files), SDD (`v1.1`), SRS (`v0.3`), QA test counts, and OWASP ASVS / CI security coverage |
| **Setting up a local dev environment** | [[Local Development Setup|Local-Development-Setup]] for prerequisites, `.env` secrets, MongoDB options, seeding, and tests |
| **Deploying or maintaining in production** | [[Docker & Production Deployment|Docker-and-Production-Deployment]] and [[Admin & Pipeline Handbook|Admin-and-Pipeline-Handbook]] |
| **Using GIPDP as a bidder or watchdog** | [[User Guide|User-Guide]] for searching, reading TOR analyses, Watchdog trends, profile matching, and watchlists |
| **Hitting a setup or runtime issue** | [[Troubleshooting & FAQ|Troubleshooting-and-FAQ]] for `127.0.0.1` cookie issues, secret errors, ClamAV, e-GP hours, and OAuth setup |

---

## Official Project Documents

- **Project Proposal:** [GIPDP: Proposal (Public version)](https://docs.google.com/document/d/1nRMOItXJm4VZ1EJ0Nu1shFtxKOYxEg8Wcycthi2_reU/edit?usp=sharing)
- **Software Requirements Specification (SRS):** [GIPDP: SRS-Document (Public version)](https://docs.google.com/document/d/1AiM2UuU1W7gtMu2Yofg83VQa5BCglzhStSGIZ_dXuJU/edit?usp=sharing)
- **Security Architecture Document:** [GIPDP: Security Architecture Document (Public version)](https://docs.google.com/document/d/1GrAZh55EL8BiyGoK7kc41aeCy8JPzaLMOuAUCFLEzBE/edit?usp=sharing)

---

## External Service Setup Guides

| Service | When You Need It | Guide |
| :--- | :--- | :--- |
| **Google OAuth 2.0** | Enabling **Sign in with Google** (`/api/auth/google`) | [[Setting Up Google OAuth 2.0 Credentials|Setting-Up-Google-OAuth-2.0-Credentials]] |
| **Gmail SMTP** | Dispatching confirmation emails, password resets, and alert digests (`FR-14`, `FR-18`, `ADR-0041`) | [[Setting Up Gmail SMTP|Setting-Up-Gmail-SMTP]] |
| **Google Cloud & Vertex AI Gemini** | Running AI title screening (`npm run screen`), extraction (`npm run extract`), or admin re-extraction | [[Setting Up Google Cloud & Vertex AI Gemini|Setting-Up-Google-Cloud-&-Vertex-AI-Gemini]] |

*(None of these three integrations is required just to boot the web server and browse existing TOR records locally.)*

---

## Platform Snapshot

| Dimension | Verified Baseline |
| :--- | :--- |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 (`client/`) |
| **Backend** | Node.js 22+, Express 5, Mongoose 9, **50** active REST endpoints, **14** MongoDB collections (`server/`) |
| **AI & Ingestion Pipeline** | e-GP RSS (`process3`), `data.go.th` (`CGDContract`), Tesseract OCR, ClamAV, Vertex AI Gemini (`gemini-3.7-flash`) |
| **Security & CI/CD** | OWASP ASVS v5.0 (Ch. 3, 7, 13, 14, 15, 16), CodeQL SAST (`fullstack-ci-setup.yml`), OWASP ZAP DAST (`dast-zap.yml`) |
| **Automated Tests** | **14** frontend suites (`102` passing) · **76** backend suites (`765 passing`, `12` skipped without `GOOGLE_*`, `0` failed) |
| **Versioned Docs (`docs/`)** | **88** Markdown files: 8 root guides, 5 overviews, 4 data-source specs, 8 DB schemas, 8 feature specs, 44 ADRs, 3 design plans, 8 security docs |
