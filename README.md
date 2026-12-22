# Ledger — Personal Finance Dashboard

A web app (PWA) and Android app that stores your data in your own Google Sheet.

## Connect your sheet
See [SETUP-GUIDE.md](SETUP-GUIDE.md).

## Release the APK
1. In this repository: **Settings → Secrets and variables → Actions → New repository secret**.
   Add `KEYSTORE_BASE64` and `KEYSTORE_PASSWORD`.
2. Open **Actions → Build and release APK → Run workflow**.
3. Download the APK from **Releases**.

Later pushes to `main` that change the app publish a new release automatically.
Keep a backup of your signing key: without it, installed apps cannot be updated.

## Updating an existing backend
Paste the new `Code.gs` into Apps Script, then **Deploy → Manage deployments → Edit →
Version: New version → Deploy**. The URL stays the same.

Optional password: **Project Settings → Script properties**, add `ACCESS_KEY`
(use a long random value), then enter it in the app's Connection Settings.
