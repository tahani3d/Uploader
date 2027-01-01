# Uploader

A Persian RTL multi-marketplace publishing workspace (PWA).

## Current foundation
- Add marketplace profiles and fee rules (percentage, fixed, combined, or unknown).
- Select multiple files; each becomes a project.
- Store project metadata and file blobs in browser IndexedDB.
- Edit project title, description and desired net revenue.
- Calculate the listing price needed to reach the desired net amount:
  - percentage fee: price = net / (1 - rate)
  - fixed fee: price = net + fixed fee
  - combined: price = (net + fixed fee) / (1 - rate)
- Marketplace launch links and metadata copy helper.
- Responsive RTL layout and installable PWA shell.

## Important integration boundary
The current version does not claim to upload to marketplaces automatically. Each marketplace needs a verified official API, OAuth/token flow, upload constraints and listing endpoint. Add a dedicated adapter only after confirming those requirements. For sites without a supported API, the app opens the marketplace and assists with prepared metadata; the user completes the upload there.

## Data and privacy
Files and project data are stored locally in the current browser profile using IndexedDB/localStorage. They are not uploaded to GitHub Pages. Clearing browser data or switching devices can remove access to locally stored files. Keep original backups.

## GitHub Pages
The workflow in `.github/workflows/pages.yml` deploys the static app to GitHub Pages when pushed to `main`. Enable Pages with **GitHub Actions** as the build/deployment source in repository settings if it is not already enabled.
