## Overview

This guide explains how to configure Google OAuth 2.0 credentials for the GIPDP application using the Google Cloud Console. These credentials are required to integrate Google authentication with the application's backend.

> **Note:** The Google Cloud Console interface and configuration process may change over time. The instructions and screenshots provided in this guide may not reflect future interface updates. If the interface differs, refer to the [official Google OAuth 2.0 documentation](https://developers.google.com/identity/protocols/oauth2/web-server).

## Prerequisites

- A Google account.
- Access to the Google Cloud Console.
- The application's expected OAuth callback URL.

## Procedure
### Step 1: Open the Google Cloud Console
Navigate to the [Google Cloud Console](https://console.cloud.google.com/) and sign in with your Google account.

### Step 2: Create a Google Cloud project

1. In the navigation bar, select **Select a project**.
> <img width="950" height="128" alt="google_key2.1" src="https://github.com/user-attachments/assets/99a3cf5a-b3f4-493d-bdb5-2e9c477c5128" /> <br>
2. Click **New Project**.
> <img width="789" height="464" alt="google_key2.2" src="https://github.com/user-attachments/assets/6b961668-cead-4d17-8708-34590e1441a3" /> <br>
3. Enter a project name and click **Create**.
> <img width="789" height="464" alt="google_key2.3" src="https://github.com/user-attachments/assets/6b961668-cead-4d17-8708-34590e1441a3" /> <br>

### Step 3: Select the project
Open the project selector and select the newly created project. Verify that the correct project is active before proceeding.
> <img width="1000" height="98" alt="google_key3.1" src="https://github.com/user-attachments/assets/6289a0d1-c82a-4fd5-9a46-bef3d18e268b" /> <br>
> <img width="700" height="555" alt="google_key3.2" src="https://github.com/user-attachments/assets/ac7d9100-86af-45f0-8cd5-9bb7d8b2a6c7" /> <br>

### Step 4: Configure the OAuth consent screen

1. Open the navigation menu.
2. Navigate to **Google Auth Platform** or the equivalent OAuth configuration section. Depending on the console interface, this may appear under **APIs & Services**.
> <img width="584" height="868" alt="google_key4.2" src="https://github.com/user-attachments/assets/12aa6ed3-8eee-481f-a3c9-cdca7ffb1c45" /> <br>
3. If prompted, click **Get Started**.
> <img width="1000" height="606" alt="google_key4.3" src="https://github.com/user-attachments/assets/42302037-796d-48a0-9c05-9812d8a73dde" /> <br>

### Step 5: Configure the application information

Enter the required application details:

- **App name:** The name displayed to users during authentication.
- **User support email:** The email address users can contact for assistance.

Choose the Audience option and Click **Next** to continue. 
> <img width="841" height="449" alt="google_key5" src="https://github.com/user-attachments/assets/20aa95af-0c28-46e5-924d-5f16f6917709" /> <br>

### Step 6: Configure the audience

Select the appropriate audience for the application.

For this setup, select **External** if the application is intended for users outside your Google Workspace organization. If the application is restricted to users within your organization, select the appropriate internal audience instead.

Click **Next**.

> <img width="768" height="542" alt="google_key6" src="https://github.com/user-attachments/assets/2a3fe80e-604b-4e48-9f6f-061a487ec079" /> <br>

### Step 7: Configure contact information

Enter the required contact email address for Google to use regarding the application's OAuth configuration.

Click **Next**.

> <img width="708" height="260" alt="google_key7" src="https://github.com/user-attachments/assets/f062209e-6672-452d-b284-0d54140703ff" /> <br>

### Step 8: Review and complete the configuration

Review the applicable Google API Services User Data Policy and other displayed requirements. Accept the terms where required, then complete the setup.
> <img width="758" height="285" alt="google_key10" src="https://github.com/user-attachments/assets/22f8a1bc-2e63-4d30-94e9-b6a818ff708b" /> <br>

### Step 9: Configure test users (if applicable)

If the application is in Testing/ Developing status, add the Google accounts that need to test the authentication flow.

For applications intended for public use, refer to the **Preparing Google OAuth for Public Release** section to review the publishing status and any applicable verification requirements.

### Step 10: Open the credentials page

Navigate to the project's **Credentials** or **Clients** page, depending on the current console interface.
<img width="580" height="885" alt="google_key10" src="https://github.com/user-attachments/assets/74bc1297-9755-4ee7-b389-f44e17c77c18" /> <br>

### Step 11: Create an OAuth client

1. Click **Create Credentials** or **Create Client**.
2. Select **OAuth client ID** if prompted.
> <img width="802" height="523" alt="google_key11 1" src="https://github.com/user-attachments/assets/cdd5f7b2-6ff6-4e2c-9cd4-e7e40618c481" /> <br>

3. Set the application type to **Web application**.
4. Enter your project name as the client name.
> <img width="722" height="459" alt="google_key11.3" src="https://github.com/user-attachments/assets/1f2ebef5-9007-4c66-994e-7bc3d6f6a838" /> <br>

### Step 12: Configure the authorized redirect URI

Under **Authorized redirect URIs**, click **Add URI** and enter the following value:

`http://localhost:8000/api/auth/google/callback`

> **Note:** This URI must match the callback URL configured in the application's backend. The backend must also expose the corresponding callback route on the specified port. For local development, `localhost` may use HTTP. A deployed application should use its appropriate HTTPS callback URL.


> <img width="633" height="268" alt="google_key12" src="https://github.com/user-attachments/assets/3e4952db-d4bf-4915-a2a4-eba6421d62de" /> <br>

### Step 13: Create the OAuth client

Click **Create** to generate the OAuth client credentials.
> <img width="587" height="89" alt="google_key13" src="https://github.com/user-attachments/assets/e55c000d-65fd-4160-8b10-7e5775d2ca20" /> <br>

### Step 14: Configure the environment variables

Copy the **Client ID** and **Client Secret** and add them to `server/.env` (see [server/.env.example](https://github.com/PapuBallkub/csp-mjolnir/blob/main/server/.env.example)):

```dotenv
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
GOOGLE_REDIRECT_URI=http://localhost:8000/api/auth/google/callback
```

> <img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/de08addb-3760-4c8e-bc86-ee9216a5034d" /> <br>

Replace the placeholder values with the credentials generated by Google. Do not include quotation marks unless required by your environment configuration.

> **Security note:** The Client Secret must remain confidential. Do not commit it to version control, publish it in a repository, or expose it in frontend code. Ensure that `server/.env` is excluded from Git tracking.

### Step 15: Verify the configuration

1. Restart the backend server so it reloads `server/.env`:
   ```bash
   cd server
   npm run dev
   ```
2. Open the frontend at **`http://localhost:3000/auth`** (do not use `127.0.0.1:3000` — see below) and click **Sign in with Google**.
   - Visiting `http://localhost:8000/api/auth/google` directly should respond with HTTP `302 Found` redirecting to `https://accounts.google.com/...` instead of `503 Service Unavailable`.
   - After granting consent, Google redirects to `/api/auth/google/callback`, links or creates your user by verified email (`ADR 0005`), sets the `mjolnir_session` HTTP-only cookie, and lands on `/search`.
3. Optionally run the backend OAuth test suite to verify the flow against your configured environment:
   ```bash
   cd server
   node --test test/auth-google.test.js
   ```

If verification fails, check the following:

- **`503` on `/api/auth/google`:** Verify that all three variables (`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `GOOGLE_REDIRECT_URI`) are non-empty in `server/.env` and restart the server.
- **`Error 400: redirect_uri_mismatch`:** Confirm that the URI in Google Cloud Console (Step 12) matches `GOOGLE_REDIRECT_URI` verbatim (`http://localhost:8000/api/auth/google/callback` for local development).
- **`Error 403: access_denied` (Testing mode):** While the OAuth consent screen is in **Testing** status, add your Google account under **Test users** (Step 9).
- **Appears signed out immediately after redirect:** Open the app on **`http://localhost:3000`**, not `http://127.0.0.1:3000`. `127.0.0.1` vs. `localhost` is cross-site for `SameSite=Lax` cookies.