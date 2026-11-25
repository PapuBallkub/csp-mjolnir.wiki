# Docker & Production Deployment

GIPDP ships with Dockerfiles for both services (`client/Dockerfile`, `server/Dockerfile`), a base production Compose stack (`docker-compose.yml`), and an automatic local development override (`docker-compose.override.yml`).

> **Mandatory Pre-Deploy Reference:** Before any production release, walk through every item in [`docs/deployment-checklist.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/deployment-checklist.md) — most production issues (cookies, build-time client URLs, ClamAV, pilot mode) fail silently if misconfigured.

---

## 1. Compose Files & Profiles

| Command | Behavior | Database & Data Storage |
| :--- | :--- | :--- |
| `docker compose up -d --build` | Loads `docker-compose.yml` + `docker-compose.override.yml` | Runs `mongo:8` container (`mongo-data` volume), binds `./server/data` to `/app/data`, sets `NODE_ENV=development` and `MONGO_URI=mongodb://mongo:27017` |
| `docker compose --profile scan up -d --build` | Same stack + **ClamAV daemon (`clamav`)** | Enables malware scanning on downloaded TOR packages (`CLAMD_HOST=clamav`, port `3310`, internal network only) |
| `docker compose -f docker-compose.yml up -d --build` | **Production stack only** (skips local override) | Uses `server/.env` (`MONGO_URI` pointing to Atlas), `NODE_ENV=production` from images, named `server-data` volume |

---

## 2. Container Architecture & Key Networking Rules

```text
Browser ──(http://localhost:3000)──► client container (Next.js 16)
   │                                    │
   │  browser API calls                 │ SSR API calls (TOR detail page)
   │  NEXT_PUBLIC_API_URL               │ API_INTERNAL_URL=http://server:8000
   ▼                                    ▼
  server container (Express 5 API, :8000) ◄──► clamav:3310 (--profile scan)
   │
   └──► MongoDB (mongo:27017 in dev override, or MongoDB Atlas in prod)
```

### Critical Client Build vs. Runtime Variable Rule

- **`NEXT_PUBLIC_API_URL`** is **inlined into client JavaScript at image build time** (`client/Dockerfile`). Changing it in `.env` without rebuilding (`--build`) has **no effect**.
- **`API_INTERNAL_URL`** is read **at runtime** by Next.js Server Components (such as `/tor/[id]`). Inside Docker Compose, `localhost:8000` inside `client` points to the `client` container itself, so `docker-compose.yml` sets `API_INTERNAL_URL=http://server:8000`.

---

## 3. Running Commands Inside Docker

When running tests, seeds, or pipeline jobs inside the containerized `server` service:

```bash
# Run backend test suite
docker compose exec server npm test

# Seed technology vocabulary and sample data
docker compose exec server npm run technologies:seed
docker compose exec server npm run seed

# Verify ClamAV virus scanner connectivity (when running with --profile scan)
docker compose exec server npm run ingest:scan -- --self-test

# Refresh price reality check benchmarks across all TORs
docker compose exec server npm run comparable -- --all --save
```

---

## 4. Production Deployment Essentials

Always verify these non-negotiable settings from [`docs/deployment-checklist.md`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/docs/deployment-checklist.md):

1. **`NODE_ENV=production`:** Enforced in `server/Dockerfile` and `client/Dockerfile`. Enables HSTS, `__Host-mjolnir_session` (`Secure` + `HttpOnly` + `SameSite=Lax`), hides internal 500 error details, disables Mongoose `autoIndex` on boot, and disables pilot mode (`SHOW_UNREVIEWED_INSIGHTS` defaults to `false`).
2. **Same-Site Deployment for Cookies (`NFR-11`):** Session cookies use `SameSite=Lax`. Deploy the frontend and backend under the same registrable domain (e.g., `app.example.com` + `api.example.com`) or behind a unified reverse proxy routing `/api/*`. Unrelated public suffixes (e.g., `*.vercel.app` + `*.run.app`) will drop session cookies on API fetches.
3. **Production Secrets (`NFR-09`, `ADR-0039`):** Replace any dev/CI `JWT_SECRET` and `PASSWORD_PEPPER` with freshly generated 32+ byte secrets in your secret manager. Back up `PASSWORD_PEPPER` alongside `MONGO_URI` and never rotate it once user accounts exist.
4. **Reverse Proxy Hop Count (`TRUST_PROXY_HOPS`):** Set `TRUST_PROXY_HOPS` to the exact integer count of trusted proxies in front of Express (e.g., `1` behind Nginx/Cloudflare) — never `"true"`, which lets callers spoof `X-Forwarded-For` to bypass rate limits.
5. **ClamAV Daemon (`ADR-0040`):** Requires 3–4 GiB RAM (`clamav/clamav:1.4_base-debian`). In production, ingestion and admin re-downloads refuse to keep unscanned files if `CLAMD_HOST` is unset or unreachable. Do not expose port `3310` publicly.
6. **Production SMTP (`ADR-0041`, `ADR-0042`):** Without `SMTP_USER` and `SMTP_PASS`, email-password registration (`/api/auth/register`) and password reset return `503` in production (Google Sign-In continues working). Set `EMAIL_FROM` to match your authenticated sender domain.
