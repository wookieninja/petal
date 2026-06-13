# PETAL — Participant Expense & Travel Auto-Ledger

A private, offline tool for clinical-trial participants to track travel reimbursement. Logs mileage, lodging, meals, parking, tolls, and airfare against your study's daily limits, flags amounts not covered, attaches receipt photos, and exports a submission-ready report. **No trackers; all data stays on your device.**

## What it does

- Tracks per-day **mileage** (manual or odometer, with From/To route) plus **meals, hotel/housing, parking, tolls, local transportation, and airfare**.
- Each category has an **adjustable daily limit**; anything over a limit is flagged and totaled as **"not covered"** (your documented out-of-pocket shortfall).
- **Multi-night hotel stays** split a folio across nights so the per-night limit applies correctly.
- **Receipt photos / scans / PDFs** attach to each line, with **auto per-category receipt numbers** (M-001, H-001, P-001…) and a prompt to write the number on the paper receipt.
- **Multiple trips**, each with patient name, dates, trial, and sponsor.
- **Save / Load to file** for permanent, device-independent backups.
- Exports a **PDF report** (trip details, daily summary, category-vs-limit table, itemized detail with receipt images) and **CSV** files.

## Privacy

PETAL is a single self-contained HTML file with **no server and no account**. It makes **no network requests**, contains **no trackers or analytics**, and stores everything **locally on the device** (browser storage, plus any files you choose to save). Each user's data is independent and never leaves their device unless they deliberately share a saved file.

## Using it

Open the page in a browser. For automatic saving and reliable camera capture, host it (see below) and use your browser's **Add to Home Screen** so it runs from a proper web address rather than directly from Downloads. Tap **How to use** inside the app for a full guide.

> Your data lives in the browser on one device and is **not** synced to the cloud. Use **Save trip to file** regularly — that file is your permanent backup and works on any device.

## Hosting (free)

This is a static site, so it runs on free static hosts such as **GitHub Pages**. Put `index.html` in a public repository, enable **Settings → Pages → Deploy from a branch (main / root)**, and your link will be `https://YOUR-USERNAME.github.io/REPO/`. GitHub provides free HTTPS automatically.

## License

Copyright (C) 2026 Anthony Luczak.

Licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. You may use, study, share, and modify this software freely. If you distribute it or run a modified version as a network service, you must make your source available under the same license. See the `LICENSE` file for the full text.
