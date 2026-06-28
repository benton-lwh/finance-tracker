# Fintrack

A personal finance tracker built as a single HTML file — no frameworks, no build step, no backend. Runs entirely in the browser with optional Google Sheets sync.

![Demo](https://img.shields.io/badge/status-live-brightgreen) ![Built with](https://img.shields.io/badge/built%20with-vanilla%20JS-f0b429)

---

## Features

**Ledger**
Log income, fixed expenses, variable spending, and savings/investments. Each entry has a date, description, category, amount, and optional notes. Click any row to edit. Entries persist in localStorage.

**Categories**
Default set covers the usual (Food, Transport, Utilities, Pets, ETFs, Gifts, etc.) — all editable. Add custom categories with a name, type, and colour. Categories in use are protected from deletion.

**Recurring entries**
Mark any entry as recurring and it auto-populates each new month with one tap. Manage all recurring entries from the Recurring tab.

**Spending indicators**
Category-level spend bars on the Ledger sidebar flag categories as Normal, Moderate, or High based on their share of total expenses. Savings rate tracks against a 20% target.

**Trends**
Six-month bar chart of income vs expenses vs savings. Donut breakdown of this month's expenses by category. Savings rate trend line with a 20% target reference.

**4-1-2-1 Plan**
A structured monthly allocation framework:
- **40%** Needs — fixed and essential expenses
- **10%** Wants — lifestyle and discretionary spending
- **20%** Invest — ETFs and long-term investments
- **10%** Savings — short-term savings and sinking funds

Each bucket shows actual vs target with a status indicator. Set your monthly take-home and the targets calculate automatically.

**Goals**
Set specific monthly targets per category — expense caps, savings targets, or income targets. Each goal plots actuals vs target over the last 6 months.

**Google Sheets sync**
Connect to your own Google Sheet via a personal Apps Script web app. Syncs three tabs automatically: Entries (full ledger), Summaries (12-month overview), and Plan (buckets and goals). Data goes directly from your browser to your own sheet — nothing passes through any third-party server.

**Mobile-friendly**
Responsive layout down to 375px. Bottom tab navigation on mobile. Entry form and tables adapt to single-column on small screens.

---

## Tech stack

| Layer | Choice |
|---|---|
| Language | Vanilla JS (ES2020) |
| Charts | [Chart.js 4.4](https://www.chartjs.org/) via CDN |
| Fonts | Inter + DM Mono via Google Fonts |
| Storage | localStorage (browser-side) |
| Sync | Google Apps Script (user-configured) |
| Hosting | GitHub Pages |

No npm. No build tools. One file.

---

## Getting started

### Run locally
Just open `index.html` in any modern browser. Everything works offline except Google Sheets sync.

### Deploy to GitHub Pages
1. Fork or clone this repo
2. Go to **Settings → Pages → Branch: main → Save**
3. Live at `https://yourusername.github.io/fintrack` within ~60 seconds

### Connect Google Sheets (optional)
1. Create a new Google Sheet at [sheets.new](https://sheets.new)
2. Go to **Extensions → Apps Script**, delete the default code, and paste the script from the in-app Sheets tab
3. Click **Deploy → New deployment → Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
4. Copy the Web App URL and paste it into the Sheets tab in the app
5. Click **Sync now** — three tabs are created automatically

After setup, the app auto-syncs 4 seconds after any change.

---

## Project structure

```
fintrack/
└── index.html      # Entire app — HTML, CSS, and JS in one file
└── README.md
```

---

## Screenshots

> Add your own screenshots here after deploying.

---

## Customisation

All colours are CSS custom properties at the top of the `<style>` block — swap the palette in one place. Categories, bucket ratios, and default goals are defined as plain JS arrays near the top of the `<script>` block and are easy to adjust.

---

## About this project

Built as a BA-led vibe coding project — requirements were defined, iterated, and refined conversationally with AI, then shaped into a working prototype. The goal was to demonstrate that strong requirements thinking and product sense translate directly into shipped software, with or without a traditional dev background.

As a Business Analyst, the focus was on clarifying what the product needed to do before touching any code: defining the data model, the budget framework (4-1-2-1), the sync architecture, and the UX flow. AI was used as the build partner to execute against those requirements — the same way a BA would work with a development team.

---

## License

MIT — use it, fork it, build on it.

---

© 2026 Benton Lim. All rights reserved.
