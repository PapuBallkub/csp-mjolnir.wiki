# Admin & Pipeline Handbook

This handbook covers day-to-day platform operations for maintainers: the **`/admin` dashboard**, the **human-in-the-loop review workspace (`/admin/review/[id]`)**, and **pipeline CLI runbooks**.

> **Access Model (`NFR-10`, `ADR-0011`):** Every `/api/admin/*` route requires `requireAuth` + `requireRole('admin')`. All state-changing admin actions emit structured `admin.action` audit logs (`ADR-0043`). Promote admins via CLI only: `npm --prefix server run role -- <email> admin`.

---

## 1. Admin Dashboard (`/admin` — `FR-22`, `FR-24`)

Built for high-density operational monitoring (`client/app/(app)/admin/page.tsx`):

- **Feed Health & Telemetry (`IngestionLog`):** Live status (`ok`, `degraded`, `failed`), latency, consecutive e-GP error streaks (`RequestStreak`), and on-demand health checks (`POST /api/admin/health-check`) or manual ingestion triggers (`POST /api/admin/ingest`).
- **Pipeline Funnel & Tasks:** Tracks `Tor` progression (`fetched` → `downloaded` → `ocr_preview` → `ocr_done`) across nightly priority waves (`ADR-0030`).
- **Failure Recovery (`PipelineFailure`):**
  - **Retry / Retry All:** Clears failure state and re-queues stuck downloads, OCR, or extractions (`runNow: true` supported for immediate single-item retry).
  - **Skip / Dismiss:** Advances past permanently unrecoverable steps or clears non-actionable alerts.
- **Record Lifecycle Inspector & Manual Add:** Inspect any 11-digit `projectId` across `Tor`, `TorInsight`, `TitleScreen`, and `PipelineFailure` (`GET /api/admin/pipeline/record/:projectId`), or manually ingest a missing e-GP notice (`POST /api/admin/pipeline/add`).
- **Technology Vocabulary Curation:** Confirm, edit, merge, or reject user-requested skills/certifications (`GET/POST/PATCH/DELETE /api/admin/technologies`).
- **Admin-Initiated Password Reset:** Trigger a 1-hour reset email to a user address without the admin ever seeing the token (`POST /api/admin/users/password-reset`, `ADR-0042`).

---

## 2. Review & Rollback Workspace (`/admin/review/[id]` — `FR-23`, `NFR-07`, `NFR-17`)

Extractions scoring below **80% confidence** (or failing grounding/sanity checks) are automatically quarantined (`reviewStatus: 'pending'`) and withheld from `/search` and `/api/tors` (`NFR-17`).

Inside `/admin/review/[id]`, administrators can:
1. Inspect the extracted fields across 10 modular sections alongside the original scanned PDF preview (`PdfPreviewModal`) and field-level source quotes.
2. **Edit & Approve:** Correct misread budgets, ราคากลาง, deadlines, categories (ordered primary-first, `ADR-0034`), or tech stacks and publish to the public catalog (`PATCH /api/admin/review/:projectId`).
3. **Reclassify:** Mark misclassified non-IT tenders as out-of-scope (`NFR-16`) without wasting future extraction passes.
4. **Re-extract:** Re-run Vertex AI Gemini extraction (`POST /api/admin/review/:projectId/re-extract`, rate-limited under `adminCostly`).
5. **Version History & Rollback (`NFR-07`, `ADR-0031`):** Every amendment or manual edit archives a snapshot in `torinsightversions`. Roll back to any prior snapshot in one click (`POST /api/admin/review/:projectId/rollback`).

---

## 3. Pipeline CLI Commands (`server/`)

Full architecture and command flags are documented in [`docs/pipeline-guide.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/pipeline-guide.md) and [`docs/pipeline.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/pipeline.md). Common operational commands (run from `server/`):

| Task | Command | Safe Read-Only? |
| :--- | :--- | :--- |
| Check ingestion & queue report | `npm run report` | Yes |
| Verify Vertex AI Gemini credentials | `npm run gemini:check` | Minimal test prompt |
| Verify ClamAV virus scanner daemon | `npm run ingest:scan -- --self-test` | Yes |
| Fetch e-GP RSS feed | `npm run ingest:fetch -- --source process3` | Writes `Tor` / `IngestionLog` |
| Batch-screen titles (40/prompt) | `npm run screen` | Writes `TitleScreen`, spends Gemini quota |
| Download packages & run Thai+EN OCR | `npm run ingest:download && npm run ingest:ocr` | Downloads files, scans via ClamAV |
| Run AI structured extraction | `npm run extract` | Writes `TorInsight`, spends Gemini quota |
| Refresh comparable benchmarks (all TORs) | `npm run comparable -- --all --save` | Writes `TorInsight.analytics` |
| Dispatch notification digests (`--send` to email) | `npm run notify` / `npm run notify:send` | `--send` emails opted-in users |
| Roll back an amendment snapshot | `npm run rollback -- --id <projectId>` | Writes `TorInsight` |

> **Database Safety Rule (`AGENTS.md`):** Before running any mutating script or migration, verify `MONGO_URI` in `server/.env` so you do not accidentally write to or overwrite shared Atlas records.

---

## 4. `server/scripts/` Inventory (17 Operational Scripts)

All 17 scripts in [`server/scripts/`](https://github.com/PapuBallkub/csp-mjolnir/tree/main/server/scripts):
- **Seeding & Roles:** `seed.js`, `seed-technologies.js`, `seed-comparable-test.js`, `generate-insights-seed.js`, `grant-role.js`, `backfill-roles.js`
- **Pipeline & Scheduling:** `run-schedule.js`, `pipeline-report.js`, `fetch-egp-agencies.js`, `check-gemini.js`, `find-comparable.js`, `rollback.js`
- **Notifications:** `notify.js`, `test-notify.js`
- **Maintenance & Data Migrations:** `build-common-passwords.js`, `migrate-categories.js`, `remove-datago-records.js`
