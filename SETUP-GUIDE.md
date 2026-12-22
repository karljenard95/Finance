# LEDGER — PERSONAL FINANCE DASHBOARD
## Transfer, install, and connect your own Google Sheet

This package is designed so multiple people can use the same dashboard website while each person connects a separate Google Sheet and Apps Script deployment. The dashboard does not contain a pre-filled owner's Web App URL.

## What each person needs

- A Google account.
- A Google Sheet that they own or control.
- The `Code.gs` file included in this package.
- The dashboard website URL (or a copy of this project hosted under their own GitHub Pages account).

## Part 1 — Create your private data sheet

1. Sign in to the Google account that should own your finance data.
2. Create a new Google Sheet. Give it a recognizable name, such as `My Ledger Data`.
3. In that sheet, open **Extensions → Apps Script**.
4. In the Apps Script editor, open `Code.gs`, remove the starter code, and paste the complete contents of this package's `Code.gs` file.
5. Save the project. You do not need to create the tabs manually. The backend creates `Transactions`, `SavingsGoals`, and `SavingsContributions` when the dashboard first connects.

## Part 2 — Deploy the backend

1. In Apps Script, select **Deploy → New deployment**.
2. Click the gear / type selector and choose **Web app**.
3. Set **Execute as** to **Me** (the Google account that owns the sheet).
4. Set **Who has access** to **Anyone** for the current static dashboard to call the endpoint directly from a browser.
5. Click **Deploy** and complete Google's authorization prompts.
6. Copy the **Web app URL**. It should look like `https://script.google.com/macros/s/.../exec` and end in `/exec`.
7. Keep this URL private. Anyone who obtains it may be able to access the connected data under the current backend design.

## Part 3 — Connect the dashboard

1. Open the Ledger dashboard website.
2. On first use, the **Connect your own finance sheet** window appears. For an existing connection, click the gear icon in the top bar.
3. Paste your Apps Script **Web app URL** (the `/exec` URL, not the editor URL and not `/dev`).
4. Choose the currency symbol you want displayed.
5. Click **Test & connect**. The dashboard checks that the endpoint returns the expected JSON response, then saves the connection in this browser and reloads.
6. Your dashboard should show **Connected** after the data loads. The first connection creates the three required sheet tabs.

The currency selector changes only the displayed symbol. It does not convert amounts or update stored values.

## Let another person use the same dashboard

1. Share the dashboard website link or give them a copy of this ZIP.
2. Each person must repeat **Part 1** and **Part 2** using their own Google account and their own Google Sheet.
3. Each person opens the shared dashboard link and pastes their own Web App URL in **Connection Settings**.

**Important:** If two people paste the same Web App URL, they are using the same spreadsheet. The dashboard does not create separate user accounts or isolate users on the server. Separate data requires separate Google Sheets and separate Apps Script deployments.

## Use it on another device or browser

The Google Sheet is online, but the Web App URL and display-currency preference are saved in the browser's local storage. On another device/browser, open Connection Settings and paste the same Web App URL again. Your transactions and goals will load from the same Google Sheet.

Custom account names are also stored in that browser, not in the Google Sheet. Add those custom account names again on another device if needed.

## Publish the dashboard with GitHub Pages

If you want to host your own copy:

1. Extract this ZIP.
2. Create a GitHub repository for the dashboard.
3. Upload the **contents** of the `Finance-main` folder to the repository's root (so `index.html` is at the repository root).
4. In the repository, open **Settings → Pages**.
5. Under build/deployment, choose **Deploy from a branch**, select your `main` branch and `/ (root)`, then save.
6. Open the GitHub Pages URL shown on that page. Connect your own Apps Script URL using the gear button.

The dashboard can also be hosted on another static HTTPS host. Keep `index.html`, `manifest.json`, icons, and `service-worker.js` together in the same folder. The PWA install/offline app-shell features require HTTPS (or localhost for development).

## Updating the dashboard later

Replace the hosted project files with the newer package's files while keeping your Apps Script project and Google Sheet as they are, unless a release note specifically says the backend needs an update. The service-worker cache version is increased for this package so browsers can fetch the new app shell.

## Moving from the previous hardcoded-URL version

The portable version no longer embeds the original Web App URL in `index.html`. After replacing the old files, open **Connection Settings** and paste the URL of your existing Apps Script deployment once. You can find it in Apps Script under **Deploy → Manage deployments**. Your existing sheet data and deployment do not need to be recreated.

## Important security and privacy limitation

The included `Code.gs` backend does **not** implement user sign-in, user roles, or an access-control list. The setup above uses an `Anyone` Web App deployment so the static website can call it. This means the endpoint URL is a sensitive access link: anyone who obtains it may be able to read or modify the sheet connected to that deployment. A public dashboard URL does not itself protect the sheet, and hiding the endpoint in browser storage is not server-side security.

- Do not share your Web App URL publicly.
- Do not connect a sheet containing bank login credentials, passwords, identity documents, or other highly sensitive information.
- Do not connect multiple people's records to one shared endpoint unless they intentionally want a shared ledger.
- For real multi-user/private deployment, add server-side authentication and authorization before use. A front-end-only password is not sufficient.

The included `.well-known/assetlinks.json` is specific to the original Android Trusted Web Activity package and signing certificate. If you make your own Android TWA, replace that file with your own package name and SHA-256 certificate fingerprint. If you are only using the website/PWA, you can remove `.well-known/assetlinks.json` from your own copy.

## Troubleshooting

| Problem | What to check |
|---|---|
| URL rejected | Make sure it is the deployed `https://script.google.com/macros/s/.../exec` URL. |
| Connection test returns an error | Confirm the Web App deployment is active, the access setting matches the guide, and the script is authorized. |
| Old version still appears | Close installed tabs/windows, reopen the dashboard, and refresh. The service worker may need to update. |
| Data appears empty | Check that you connected the intended Web App URL and that its Apps Script project is bound to the intended Google Sheet. |
| Other person sees your entries | They are using your Web App URL. Have them deploy their own backend and connect their own URL. |
| Data does not update on another device | Confirm both devices use the same Web App URL. The connection itself is saved separately in each browser. |

## Included files

- `index.html` — dashboard interface, charts, settings, and existing finance workflows.
- `Code.gs` — Google Apps Script backend template; preserves the original endpoint actions and sheet model.
- `manifest.json` — PWA metadata.
- `service-worker.js` — app-shell caching and update handling.
- `icon-*.png`, `favicon.png` — app icons.
- `.well-known/assetlinks.json` — owner-specific Android TWA association (see note above).
