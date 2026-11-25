# Local Development Setup

This guide walks through setting up **GIPDP** (*csp-mjolnir*) locally for active development, seeding sample data, promoting an admin account, and running the test suite.

---

## 1. Prerequisites

| Tool | Minimum Version | Purpose |
| :--- | :--- | :--- |
| **Node.js & npm** | Node 22+ | Runs the Express backend (`server/`), Next.js frontend (`client/`), and `node --test` suites |
| **MongoDB** | MongoDB 8 (via Docker or local install) | Primary database (`mjolnir` DB pinned by `server/src/common/db/connect.js`) |
| **Docker & Docker Compose** | Current Desktop / Engine | Recommended for running the `mongo:8` container (`docker-compose.override.yml`) |
| **Optional: `gcloud` CLI** | Latest | Required only if running Gemini AI pipeline scripts (`npm run screen`, `npm run extract`) |

---

## 2. Clone & Copy Environment Templates

```bash
git clone https://github.com/PapuBallkub/csp-mjolnir.git
cd csp-mjolnir

cp server/.env.example server/.env
cp client/.env.example client/.env.local
```

> **Windows (`cmd.exe`):** Use `copy server\.env.example server\.env` and `copy client\.env.example client\.env.local`. Never commit `.env` or `.env.local` — both are gitignored.

---

## 3. Required Backend Secrets & Database Configuration (`server/.env`)

The server **refuses to boot** if `MONGO_URI`, `JWT_SECRET`, or `PASSWORD_PEPPER` is missing, or if either cryptographic secret is under **32 bytes** ([`server/src/common/config/env.js`](https://github.com/PapuBallkub/csp-mjolnir/blob/main/server/src/common/config/env.js)).

### Generate Required Secrets

Run these Node commands to generate your local keys:

```bash
# 1. Generate JWT_SECRET (72 characters)
node -e "console.log(crypto.randomUUID() + crypto.randomUUID())"

# 2. Generate PASSWORD_PEPPER (44 characters)
node -e "console.log(crypto.randomBytes(32).toString('base64'))"
```

> **Warning (`PASSWORD_PEPPER`):** Every password hash is pre-hashed with HMAC-SHA384 using `PASSWORD_PEPPER` before bcrypt (`ADR-0039`). Changing or losing `PASSWORD_PEPPER` invalidates all existing password accounts on that database (Google sign-in accounts are unaffected). Keep the same pepper once users exist.

### Core `server/.env` Settings

```env
PORT=8000
CORS_ORIGIN=http://localhost:3000
TRUST_PROXY_HOPS=0
JWT_SECRET=<your-generated-jwt-secret>
PASSWORD_PEPPER=<your-generated-password-pepper>

# Option 1 (Default): Local MongoDB via Docker or native service
MONGO_URI=mongodb://localhost:27017

# Option 2: Shared MongoDB Atlas cluster (requires IP allowlist)
# MONGO_URI=mongodb+srv://<user>:<password>@<cluster-url>/?retryWrites=true&w=majority
```

### Optional Integrations

The backend boots and serves TORs without any external credentials. Configure these only when needed:

- **Google OAuth 2.0** (`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`): [[Setting Up Google OAuth 2.0 Credentials|Setting-Up-Google-OAuth-2.0-Credentials]]
- **Gmail SMTP** (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `EMAIL_FROM`): [[Setting Up Gmail SMTP|Setting-Up-Gmail-SMTP]] *(When unset locally, confirmation and password-reset links print directly to the terminal under `[auth] Development only, no SMTP`.)*
- **Vertex AI Gemini** (`GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION`, `GEMINI_MODEL`): [[Setting Up Google Cloud & Vertex AI Gemini|Setting-Up-Google-Cloud-&-Vertex-AI-Gemini]]
- **Pilot Mode (`SHOW_UNREVIEWED_INSIGHTS`)**: Defaults to `true` outside production so newly extracted TORs and demo data appear during development.

---

## 4. Frontend Configuration (`client/.env.local`)

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

> **Important:** Always open the frontend at **`http://localhost:3000`**, never `http://127.0.0.1:3000`. Because `NEXT_PUBLIC_API_URL` targets `localhost:8000`, `127.0.0.1` vs. `localhost` is treated as cross-site for `SameSite=Lax` cookies, causing the browser to drop your session cookie after sign-in.

---

## 5. Start MongoDB, Backend & Frontend

### Terminal 1 — Start MongoDB (if using Local MongoDB)

```bash
docker compose up -d mongo
```

### Terminal 2 — Install & Run Backend API (`:8000`)

```bash
cd server
npm install
npm run dev
```

Verify the backend health endpoint: [http://localhost:8000/health](http://localhost:8000/health).

### Terminal 3 — Seed Sample Data & Run Frontend (`:3000`)

If using a fresh local database, seed the technology vocabulary and sample TOR records first:

```bash
cd server
npm run technologies:seed
npm run seed
```

Then start the Next.js frontend:

```bash
cd client
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

---

## 6. Creating & Promoting Your First Admin User

There is **no self-service signup for admin accounts** (`NFR-10`, `ADR-0011`). To create an admin for `/admin` and `/admin/review/[id]`:

1. Register a standard account via [http://localhost:3000/auth](http://localhost:3000/auth).
2. Confirm the email address:
   - If SMTP is configured, click the link in your inbox.
   - If SMTP is unset locally, copy the confirmation link printed in the backend terminal (`[auth] Development only, no SMTP`) and finish confirming on `/auth/verify`.
3. Promote the user role via CLI from `server/`:
   ```bash
   npm run role -- your_email@example.com admin
   ```
4. Sign out and sign back in (or refresh `/api/auth/me`) to use `/admin`.

---

## 7. Running Tests & Linting

```bash
# Backend tests (76 suites / 777 tests; requires local MongoDB running on localhost:27017)
npm --prefix server test

# Frontend tests (14 suites / 102 passing) and ESLint
npm --prefix client test
npm --prefix client run lint
```

- Tests that write data use isolated `mjolnir_test*` databases; only `smoke.test.js` reads the default database without writing.
- Without `GOOGLE_*` variables configured, the 12 Google OAuth integration cases in `server/test/auth-google.test.js` are skipped cleanly (`0` failures).
