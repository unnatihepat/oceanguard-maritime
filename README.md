# OceanGuard — Public Website, Private Workspaces

OceanGuard is a static, responsive maritime-logistics learning prototype. Anyone can open the published website, while each visitor's shipment workspace is stored separately in that visitor's own browser using `localStorage`.

## Architecture

- **Frontend:** HTML, CSS and vanilla JavaScript in `index.html`.
- **Hosting:** Any static host, including GitHub Pages, Netlify or Cloudflare Pages.
- **Storage:** Browser `localStorage`, under the key `og_private_shipments_v2`.
- **Workspace model:** No accounts and no shared database. Each browser profile/device has its own local dataset. Visitors do not receive another visitor's records from the website.
- **Server/API:** No application server, database, login service, carrier API, AIS feed or customs integration is included.

### Important privacy limits

This is **local browser storage, not encrypted account storage**. Data can be visible to someone who uses the same unlocked browser profile, and it may be deleted if browser site data is cleared. It does not automatically sync between devices or browsers. The static website source itself is public. Do not enter confidential customer, commercial or personal shipment information. Users can export a JSON backup and restore it in another browser.

## Features

- Shipment overview with status distribution and delay summary
- Add, edit and delete shipment records
- Editable ETD, ETA and actual arrival dates; delay days and basic In transit/Delayed status recalculate on page load and when records are saved
- Search and status filtering
- CSV export of shipment records
- JSON backup and restore for a private workspace
- Reset local workspace to the sample dataset
- Invoice vs packing-list field comparison for product description, box count and gross weight
- USD demurrage/detention estimate using user-entered dates, free time, daily tariff and other fees
- Import-readiness checklist and weighted score
- Rule-based action suggestions
- Responsive desktop and mobile layout

## Run locally

1. Download and extract the project.
2. Open `index.html` in a modern browser.
3. Use the **Add shipment** button to create your own record.
4. Edit or delete records from the shipment register.
5. Use **Backup JSON** to save your local workspace and **Restore backup** to load it later.

No build tools or package installation are required.

## Publish publicly with GitHub Pages

1. Create a new public GitHub repository, for example `oceanguard`.
2. Upload `index.html` to the repository root (you may also upload this README).
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish the site. The public URL will be shown in Settings → Pages, usually `https://YOUR-USERNAME.github.io/oceanguard/`.
7. Open that URL in a private/incognito window and test adding a record. Confirm that it is not visible in a different browser profile.

Anyone can access the website URL. The public repository means the app's code is visible to visitors, but their local browser records are not uploaded to GitHub.

## Currency and calculation notes

- Cost outputs are in **USD ($)**.
- The default daily rate is an illustrative input, not a real carrier tariff or currency conversion.
- The estimator is a simplified calculation. Actual tariffs may include tiered rates, weekends/holidays, equipment type, contractual terms and local rules.

## Important functional limitations

- Shipment records are user-entered or simulated; there is no live carrier, port community system, AIS, customs or tracking-provider connection.
- ETA/delay values are simple date calculations, not predictive analytics.
- The document checker compares manually entered structured fields. It does not read PDFs, verify authenticity or determine regulatory compliance.
- Readiness is a checklist completion score, not a customs clearance approval.
- Action suggestions are rule-based prompts, not legal, customs or carrier advice.
- The local workspace is private from other website visitors by default, but not protected against access by another person using the same browser profile/device.

## Portfolio attribution

A student learning prototype based on common container-visibility and import-operations workflows. AI-assisted development may be acknowledged where applicable. Describe only the features you have tested and understand.
