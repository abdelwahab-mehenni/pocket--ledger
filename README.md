# Pocket Ledger public website

This repository hosts the public Pocket Ledger website through GitHub Pages.

## Website files

- `index.html`
- `privacy.html`
- `terms.html`
- `styles.css`

## Before publishing

Replace every `[YOUR CONTACT EMAIL]` occurrence in `privacy.html` and `terms.html`.

## Publish on GitHub Pages

1. Open `https://github.com/abdelwahab-mehenni/pocket--ledger`.
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/ (root)`**, then save.
5. The public URLs will follow this repository name:

- `https://abdelwahab-mehenni.github.io/pocket--ledger/`
- `https://abdelwahab-mehenni.github.io/pocket--ledger/privacy.html`
- `https://abdelwahab-mehenni.github.io/pocket--ledger/terms.html`

## Google OAuth Branding

Enter the homepage and policy URLs above in Google Auth Platform → Branding. Add `abdelwahab-mehenni.github.io` as the Authorized Domain if required and complete ownership verification through Google Search Console if prompted.

## Google Drive scope

The Android app requests:

```text
https://www.googleapis.com/auth/drive.file
```

Android package:

```text
com.abdelwahabmehenni.pocketledger
```

Do not commit OAuth secrets or API keys to this website.
