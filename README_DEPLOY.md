# Khata Ledger — GitHub Pages package

This package contains the single-page Khata Ledger app, an installable web-app manifest, icons, and an offline service worker.

## Important: protect the existing records first

The downloaded HTML file and the GitHub Pages website are different browser origins. The website cannot automatically read records saved by the downloaded `file://` copy.

1. On the phone, open the **old downloaded HTML file** in Chrome.
2. Open **Report / Backup** and choose **Export JSON backup**.
3. Keep that JSON file somewhere safe. Do not delete the old HTML or its browser data yet.
4. Deploy this package to GitHub Pages and open its HTTPS address.
5. In the new app, open **Report / Backup**, select the JSON backup, and confirm the import.
6. Check customer names, balances, transactions, and reminder history before relying on the new app.
7. Export a fresh backup after confirming the import.

If the old file no longer shows the records, do not overwrite or clear anything. The old file's browser storage may not be available to the new website; use any JSON backup you already have.

## Publish on GitHub Pages

1. Create a GitHub repository (or use an existing repository dedicated to this app).
2. Upload **all** files and folders from this package. `index.html` must be in the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Open the HTTPS URL shown in Settings → Pages on the Android phone.
6. In Chrome, use **⋮ → Add to Home screen** (or **Install app**, if shown).

## Storage and offline use

- Customer records are stored locally in IndexedDB on that device and browser. A localStorage copy is also kept as a fallback/migration aid.
- The first visit needs internet access so the app and service worker can load. After the service worker has installed successfully, the app shell can open offline.
- Records do not sync to GitHub or another phone. GitHub Pages hosts only the app files; it does not receive customer records.
- Clearing Chrome site data, resetting the phone, or uninstalling/clearing browser data can remove locally stored records. Export JSON backups regularly and keep a copy outside the phone.
- Call uses the phone dialler (`tel:`). WhatsApp reminders open a pre-filled message for the user to review and send manually. These actions still require the relevant phone/network service.

## Updating the app

When replacing app files, update the cache name in `sw.js` (for example, `khata-ledger-shell-v2`) so installed browsers fetch the new app shell. Keep the same GitHub Pages repository and URL so the app's IndexedDB data remains on the same origin.
