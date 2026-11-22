GIPDP uses **Google Gemini (`@google/genai`) on Vertex AI** for the AI extraction pipeline (`npm run screen`, `npm run extract`, and admin re-extraction).

Instead of storing static API keys in `.env`, the project uses **Google Cloud Application Default Credentials (ADC)** via the `gcloud` CLI locally (and an attached service account in production).

> **Note:** The web server (`npm run dev`) boots and serves existing TOR records without this setup. You only need this if you are running the AI screening/extraction pipeline or re-extracting TORs from the Admin Review screen.

---

## Step 1: Google Cloud Project Setup (One-Time, by Project Owner)

If you are setting up a new Google Cloud project (or granting access to a teammate on the team project):

1. Open the [Google Cloud Console](https://console.cloud.google.com/).
2. Create or select your project and copy its **Project ID** (e.g., `gipdp-mjolnir-123456` — use the **Project ID**, not the Display Name).
3. Make sure **Billing** is linked to the project.
4. Enable the **Vertex AI API**:
   - Go to **APIs & Services → Library** (or **Vertex AI** in the sidebar).
   - Search for **Vertex AI API** (`aiplatform.googleapis.com`) and click **Enable**.
5. Grant teammates access under **IAM & Admin → IAM**:
   - Add each teammate's Google account with the **`Vertex AI User`** (`roles/aiplatform.user`) role.

---

## Step 2: Install the Google Cloud CLI (`gcloud`)

If you do not have `gcloud` installed on your machine yet:

- **Windows (via winget):**
  ```powershell
  winget install Google.CloudSDK
  ```
- **macOS (via Homebrew):**
  ```bash
  brew install --cask google-cloud-sdk
  ```
- **Installer / Linux:** Follow the [official Google Cloud SDK installation guide](https://cloud.google.com/sdk/docs/install).

After installing, **restart your terminal** and verify it works:
```bash
gcloud --version
```

---

## Step 3: Sign In with Application Default Credentials (Once per Machine)

Run these three commands in your terminal to sign in with your Google account and generate local Application Default Credentials (ADC):

```bash
# 1. Sign in to Google Cloud CLI
gcloud auth login

# 2. Set the active Google Cloud Project ID
gcloud config set project <YOUR_GOOGLE_CLOUD_PROJECT_ID>

# 3. Create Application Default Credentials for the Node.js @google/genai SDK
gcloud auth application-default login
```

*(When prompted in your browser, sign in with the Google account that has the **Vertex AI User** role on the project.)*

---

## Step 4: Configure `server/.env`

Open `server/.env` and set the following variables:

```env
GOOGLE_CLOUD_PROJECT=<YOUR_GOOGLE_CLOUD_PROJECT_ID>
GOOGLE_CLOUD_LOCATION=global
GEMINI_MODEL=gemini-3.7-flash
```

| Variable | Description |
| :--- | :--- |
| `GOOGLE_CLOUD_PROJECT` | Your Google Cloud **Project ID** (not the display name). |
| `GOOGLE_CLOUD_LOCATION` | Keep as `global` (`gemini-3.7-flash` is served on the `global` endpoint, not `asia-southeast1`). |
| `GEMINI_MODEL` | Pinned model version (`gemini-3.7-flash`). Avoid `-latest` aliases so extraction results stay reproducible. |

---

## Step 5: Verify Your Setup

From the `server/` directory, run the built-in health check script:

```bash
cd server
npm run gemini:check
```

### Expected Output
The script sends one tiny structured test prompt (`ตอบคำว่า OK`) to Vertex AI and then counts tokens on a TOR in your database:

```text
Project <your-project-id> · region global · model gemini-3.7-flash

1. Test request: {"reply":"OK"} in 850 ms
   tokens: input 14, output 5, thinking 0
```

### Troubleshooting Common Errors
- **`Missing GOOGLE_CLOUD_PROJECT and GEMINI_MODEL in server/.env`**: Make sure both variables are filled in `server/.env`.
- **`Could not load the default credentials`**: Run `gcloud auth application-default login` again.
- **`403 PERMISSION_DENIED`**: Your Google account is missing the **Vertex AI User** (`roles/aiplatform.user`) role on the project, or the **Vertex AI API** is not enabled, or billing is not linked.
- **`404 NOT_FOUND`**: Verify that `GOOGLE_CLOUD_LOCATION=global` and `GEMINI_MODEL=gemini-3.7-flash` are spelled properly in `server/.env`.