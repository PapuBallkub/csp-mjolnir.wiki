Analyzed env.js:L1-107
Analyzed .env.example:L1-120
Analyzed package.json:L1-68
Analyzed test-notify.js:L1-108

Here is the Gmail SMTP setup guide following the same structure and style:

---

Last verified: 26 October 2026

### Overview
This guide explains how to configure Gmail SMTP credentials (using a Google App Password) for the GIPDP application. These credentials are required to dispatch email notifications—such as profile match digests, watchlist status/amendment alerts, and account confirmation or password reset links—from the application's backend.

**Note:** The Google Account settings interface and security configuration process may change over time. The instructions provided in this guide may not reflect future interface updates. If the interface differs, refer to the [official Google App Passwords documentation](https://support.google.com/accounts/answer/185833).

### Prerequisites
- A Google account (Gmail or Google Workspace).
- Access to a phone or security key to enable 2-Step Verification.
- Access to the application's `server/.env` configuration file.

### Procedure

#### Step 1: Open Google Account Management
Navigate to your [Google Account settings](https://myaccount.google.com/) and sign in with the Google account that will send notifications for the application.
<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/4375cdbe-0051-4fa0-89a3-2f8f8beb0b93" />

#### Step 2: Navigate to the Security section
- In the left navigation menu, select **Security**.
- Scroll down to the **How you sign in to Google** section.
<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/7c50d8f6-194c-453a-af60-fedf1f86c31d" />

#### Step 3: Verify or enable 2-Step Verification
- Locate **2-Step Verification** under **How you sign in to Google**.
- Verify that 2-Step Verification is set to **On**.
- If it is turned off, click **2-Step Verification**, select **Turn on 2-Step Verification**, and follow the on-screen instructions to complete the setup.

**Note:** Google requires 2-Step Verification to be enabled before you can generate an App Password. Standard account passwords cannot be used for third-party SMTP authentication.

#### Step 4: Open the App Passwords configuration page
- Navigate directly to the [Google App Passwords page](https://myaccount.google.com/apppasswords), or use the search bar at the top of your Google Account settings to search for **App passwords**.
- If prompted, re-enter your Google account password or complete the 2-Step Verification challenge to continue.
<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/f67edc8b-35c6-4916-8590-981b02bc6713" />


**Note:** If you are using a Google Workspace account and cannot access App Passwords, your organization administrator may have disabled less secure app access or App Passwords in the Google Admin Console.

#### Step 5: Create a new App Password
- In the **App name** field, enter a descriptive name for the application (for example, `GIPDP Backend SMTP`).
- Click **Create**.
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/8833fecc-34be-4694-ac22-4ca10b87287b" />


#### Step 6: Retrieve the generated App Password
- A dialog box will appear displaying **Generated app password** as a 16-character code grouped into four blocks of four letters (for example, `abcd efgh ijkl mnop`).
- Copy the 16-character password immediately. Once you click **Done**, Google will not display this password again.
- Click **Done** to close the dialog.
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/5b60ef4c-f558-4a7f-a935-c5948d7ad871" />

#### Step 7: Configure the environment variables
Open the application's `.env` file in the `csp-main\server` directory ([server/.env.example](file:///c:/Users/USER/OneDrive/%E0%B9%80%E0%B8%94%E0%B8%AA%E0%B8%81%E0%B9%8C%E0%B8%97%E0%B9%87%E0%B8%AD%E0%B8%9B/csp-main/server/.env.example#L104-L120)) and configure the SMTP variables as expected by the application ([env.js](file:///c:/Users/USER/OneDrive/%E0%B9%80%E0%B8%94%E0%B8%AA%E0%B8%81%E0%B9%8C%E0%B8%97%E0%B9%87%E0%B8%AD%E0%B8%9B/csp-main/server/src/common/config/env.js#L92-L98)):

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_USER=your_account@gmail.com
SMTP_PASS=your_16_character_app_password
EMAIL_FROM="GIPDP Procurement Alerts <your_account@gmail.com>"
```

- Replace `your_account@gmail.com` with your Gmail address.
- Replace `your_16_character_app_password` with the 16-character App Password generated in Step 6 (spaces are optional and can be omitted).
- Ensure the email address inside `<...>` in `EMAIL_FROM` matches `SMTP_USER`, as Gmail SMTP requires the sender address to match the authenticated account.

**Security note:** The `SMTP_PASS` App Password grants direct email-sending access to your Google account and must remain confidential. Do not commit it to version control, publish it in a repository, or expose it in frontend code. Ensure that the `server/.env` file is excluded from Git tracking. If a credential is compromised, revoke it immediately from the [Google App Passwords page](https://myaccount.google.com/apppasswords).

#### Step 8: Verify the configuration
- Confirm that the application can read the configured environment variables (`SMTP_USER` and `SMTP_PASS` must both be set for `isEmailConfigured` to be enabled).
- Test the email dispatch flow by registering a new account with email confirmation, or by running the notification test script from the `csp-main\server` directory:
  ```bash
  npm run test:notify -- your_recipient_email@gmail.com
  ```
- If email delivery fails, verify that 2-Step Verification is still active on the Google account, confirm that `SMTP_PASS` uses the 16-character App Password rather than your regular Google password, and check that port `465` (SSL/TLS) is not blocked by your local firewall or network.