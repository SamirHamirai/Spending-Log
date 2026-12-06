# SpendLog

Personal expense, income, saving and bucket-list tracker. One page, no server, no build step.

Your data stays in your own browser (localStorage). Nothing is sent anywhere.

## Put it online with GitHub Pages

1. Create a new repository on GitHub (for example `SpendLog`).
2. Upload every file in this folder to the repository root: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`.
3. Go to **Settings > Pages**. Under **Build and deployment** choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. After a minute the app is live at `https://<your-username>.github.io/<repo-name>/`.

## Install on your phone

Open the link in Chrome (Android) or Safari (iOS), then use **Add to Home Screen**. The app then opens full screen and works offline.

## Updating

Replace `index.html` in the repository and commit. The app checks for the new version whenever you are online.

## Backup

Data lives only in the browser it was entered in. Clearing site data or switching phones loses it, so use **Export** in *Backup and import* now and then. Export covers entries and the starting balance, not the Bucket list.
