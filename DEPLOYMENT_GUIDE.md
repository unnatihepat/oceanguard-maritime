# Publish OceanGuard with GitHub Pages

## Before publishing
- Test the website in Chrome or Edge.
- Add a test shipment, edit its ETA, and confirm the delay value updates after saving/reloading.
- Export a CSV and a JSON backup; test restoring the JSON backup.
- Test the document checker and USD cost estimator.
- Remember: use sample information only. The site has no login or encrypted server-side database.

## GitHub Pages steps
1. Sign in to GitHub and create a **public** repository named `oceanguard`.
2. Upload `index.html` to the repository root. Upload `README.md` and this guide if desired.
3. Open **Settings → Pages**.
4. Set **Source** to **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then save.
6. Wait for deployment. GitHub will display the published URL in the Pages settings.
7. Test the published URL in two different browser profiles. Add a shipment in profile A; it should not appear in profile B.

## Privacy model
The deployed HTML/JavaScript is public. Shipment records are stored in each visitor's browser `localStorage` and are not sent to GitHub Pages. Browser data is not encrypted and is not synced between devices. Avoid sensitive real-world shipment data.
