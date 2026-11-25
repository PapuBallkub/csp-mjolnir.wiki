# Troubleshooting & FAQ

Quick solutions for common issues encountered during local setup, testing, pipeline runs, and deployment.

---

## Authentication, Cookies & Secrets

### Q: Sign-in succeeds (`200 OK`), but I appear signed out immediately on the next page.
- **Cause:** You opened the frontend at **`http://127.0.0.1:3000`** while `NEXT_PUBLIC_API_URL` points to `http://localhost:8000`. Browsers treat `127.0.0.1` and `localhost` as cross-site and drop `SameSite=Lax` cookies silently.
- **Fix:** Always access the app at **`http://localhost:3000`**. In production, ensure client and API share a registrable domain or origin ([`docs/deployment-checklist.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/deployment-checklist.md)).

### Q: Server refuses to start with a `JWT_SECRET` or `PASSWORD_PEPPER` error.
- **Cause:** `server/src/common/config/env.js` intentionally crashes on startup if `MONGO_URI`, `JWT_SECRET`, or `PASSWORD_PEPPER` is missing, or if either secret is shorter than **32 bytes** (no fallback secret exists in code).
- **Fix:** Generate valid secrets using the Node commands in [[Local Development Setup|Local-Development-Setup]] (`crypto.randomUUID() + crypto.randomUUID()` and `crypto.randomBytes(32).toString('base64')`).

### Q: Users can no longer sign in with email/password after I regenerated `PASSWORD_PEPPER`.
- **Cause:** Every user's password hash incorporates `PASSWORD_PEPPER` (`HMAC-SHA384` before bcrypt, `ADR-0039`). Changing or losing `PASSWORD_PEPPER` breaks verification for all existing password accounts (Google Sign-In accounts still work).
- **Fix:** Restore the original `PASSWORD_PEPPER` value, or have affected users reset their passwords via `/auth/forgot`.

### Q: Sign-up says "check your email", but I haven't configured Gmail SMTP locally.
- **Expected local behavior:** When `SMTP_USER` and `SMTP_PASS` are unset in development (`NODE_ENV !== 'production'`), the backend logs the exact `/auth/verify#token=...` confirmation URL directly in the backend terminal on a line starting `[auth] Development only, no SMTP`.
- **In production:** SMTP is mandatory for email/password sign-up (`ADR-0041`) and password reset (`ADR-0042`); without it, those endpoints return `503`. Configure Gmail SMTP via [[Setting Up Gmail SMTP|Setting-Up-Gmail-SMTP]].

---

## Database & Docker

### Q: Backend fails to connect to MongoDB Atlas.
- **Fix:** Add your current public IP address to the Atlas Network Access allowlist, or switch `MONGO_URI=mongodb://localhost:27017` in `server/.env` and start the local container (`docker compose up -d mongo`).

### Q: MongoDB 8 container crashes on startup on newer Linux / WSL2 / Docker Desktop kernels.
- **Context:** `docker-compose.override.yml` already sets `GLIBC_TUNABLES=glibc.pthread.rseq=1` on the `mongo` service to resolve MongoDB 8 TCMalloc startup issues on Linux kernel 6.19+. Make sure Docker loads the override file (do not bypass it in local dev).

### Q: TOR detail page (`/tor/[id]`) shows an error in Docker even though `/search` works.
- **Cause:** `/search` fetches from the browser (`NEXT_PUBLIC_API_URL=http://localhost:8000`), whereas `/tor/[id]` fetches from Next.js Server Components using `API_INTERNAL_URL`. Inside a Docker container, `localhost` refers to the `client` container itself.
- **Fix:** Verify `API_INTERNAL_URL=http://server:8000` is set at runtime for the `client` container in `docker-compose.yml`.

### Q: Changing `NEXT_PUBLIC_API_URL` had no effect in Docker.
- **Cause:** Next.js embeds `NEXT_PUBLIC_*` environment variables at **build time** (`client/Dockerfile`).
- **Fix:** Rebuild the client image (`docker compose up -d --build client`).

---

## Pipeline, e-GP & ClamAV

### Q: Fetching from e-GP fails or returns empty during Thai business hours.
- **Cause:** Official e-GP RSS endpoints (`process3.gprocurement.go.th`) only serve ingestion windows during off-peak hours (**`17:01–08:29` Bangkok time**; closed `08:30–17:00`). Additionally, all government requests are rate-paced at `≤ 1 req/sec` (`NFR-03`, `request-pacer.js`).
- **Fix:** Wait until the open feed window or inspect `/admin` telemetry (`RequestStreak` and `IngestionLog`).

### Q: Download / admin "Add Record" refuses to download PDFs.
- **Cause:** ClamAV virus scanning (`ADR-0040`) is required in production (and when `CLAMD_HOST` is configured). If `clamd` is not running or `CLAMD_HOST` is unreachable, downloads fail closed rather than storing unscanned files.
- **Fix:** Start ClamAV with `docker compose --profile scan up -d clamav` (requires 3–4 GiB RAM) and set `CLAMD_HOST=127.0.0.1` for native Node runs, or test with `npm --prefix server run ingest:scan -- --self-test`.

---

## Automated Tests

### Q: Why do 12 tests show as `skipped` when I run `npm --prefix server test`?
- **Cause:** In `server/test/auth-google.test.js`, 12 Google OAuth integration tests skip conditionally when `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_REDIRECT_URI` are unset in `server/.env` (normal out-of-the-box run: `765 passing`, `0 failing`, `12 skipped`).
- **Fix:** Follow [[Setting Up Google OAuth 2.0 Credentials|Setting-Up-Google-OAuth-2.0-Credentials]] if you want those 12 tests to execute live.
