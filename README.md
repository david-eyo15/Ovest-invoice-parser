# OVEST — AI-Assisted Invoice Parser & Expense Tracker (Demo Build)

A single-file, offline-first tool for turning messy WhatsApp-style maintenance/expense messages from a trucking fleet into clean, reviewed, exportable invoice records — no backend, no database, no install.

Built for a real trucking fleet operation as part of an AI-systems consulting engagement. **This is a sanitized public demo build**, published to showcase the product for a Cardtonic submission.

## What it does

- **Parse** — paste a raw WhatsApp-style expense message (truck number, item, amount) and the app extracts structured line items automatically, either with a local rule-based parser or Claude (AI mode, using your own API key).
- **Queue** — every parsed entry lands in a flashcard-style review queue. Approve, edit, or reject each one before it touches the ledger — no auto-committing unverified data.
- **Ledger** — approved entries roll up into a running, filterable transaction ledger, broken out by fleet/region.
- **Export** — approved-only entries export to a formatted Excel workbook (per-region sheets, computed margin/cost/total columns, invoice header) ready to send.

Along the way it handles the messy real-world stuff: multi-truck line items, duplicate-message detection, old→new plate number swaps, ambiguous entries (like fuel) that need a human judgment call, and a configurable no-margin category list for pass-through costs (government fines, permits, insurance, etc.) versus marked-up repair/parts costs.

## Tech

- Single HTML file — HTML/CSS/vanilla JS, no build step, no framework.
- No backend, no server-side storage — everything runs client-side in the browser.
- Works as a lightweight PWA — open the file and go.
- Optional AI mode calls the Claude API directly from the browser using a user-supplied API key (never hardcoded, never transmitted anywhere else).
- Excel export via SheetJS.

## About this repo

This is a **sanitized demo build**. The fleet roster (truck-to-plate-number mapping), bank/account/contact details, and any references to real staff have been replaced with fabricated placeholder data. The parsing engine, margin logic, no-margin category rules, AI-mode integration, and UI/UX are unmodified from the production version — this is the real product, running on fake data.

The original production file (with real client data) is not part of this repository and never will be.

## Try it

Open `ovest-demo.html` directly in a browser. No dependencies to install.
