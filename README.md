# Mutual Fund P&L Tracker

A personal, phone-first dashboard for tracking daily mutual fund profit/loss and a US stock portfolio. It is a static web page (GitHub Pages) that reads and writes a private Google Sheet through a Google Apps Script web app. No server, no database, no build step.

## Features

**Mutual funds**
- Add, edit and delete daily P&L entries (positive or negative, with a ± button for phone keypads)
- Overview with period chips (Today / Week / Month / 3M / Year / All), comparison with the previous period, year-end pace and auto-written highlights
- Analysis tab: P&L trend chart, day-of-week averages, best/worst days, max drawdown, streaks
- Months tab: monthly performance grid and a monthly portfolio snapshot (total, profit, XIRR, comment) with a reminder pop-up at the start of each month
- Tap any day for a day card: rank, comparison with average, running totals

**US stocks**
- Two kinds of entries: total invested, and portfolio value on a date
- Daily change % adjusted for money you add, drawdown, XIRR, return on each deposit, highlights
- $ / ₹ toggle using a live USD→INR rate
- Net worth card combining mutual funds and US stocks in ₹

**App**
- Installable as an app on a phone's home screen (PWA), works offline from the last synced data
- Optional Face ID / fingerprint lock (screen lock only)
- Hide button that covers every amount and fades the charts
- Fast on phones: light glass styling, charts drawn on demand, no redraw when data is unchanged

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JavaScript) |
| `chart.min.js` | Chart.js 4.4.1, self-hosted so charts load without a third-party site |
| `sw.js` | Service worker for offline use and updates |
| `manifest.json`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Home-screen app details |
| `Code.gs` | Google Apps Script backend (paste into Apps Script, not served by GitHub Pages) |
| `*.txt` copies | Plain-text copies of `index.html`, `Code.gs` and `sw.js` for viewing on a phone. They are not used by the app and can be deleted. |

## Google Sheet layout

One spreadsheet with three tabs:

| Tab | Columns | Used for |
|---|---|---|
| `Sheet1` | Date, P&L | Daily mutual fund P&L |
| `US` | Date, Type, Amount | US entries. Type is `invested` or `value`. Created automatically on first use. |
| `Sheet2` | Month, Total, Profit, XIRR, Comment | Monthly snapshots |

## Setup

### 1. Backend (Google Apps Script)
1. Open your Google Sheet, then **Extensions → Apps Script**.
2. Paste the contents of `Code.gs`.
3. Change `SECRET_KEY` at the top to a long random string. Do not share it or commit your real key to a public repo.
4. **Deploy → New deployment → Web app**. Execute as **Me**, access **Anyone**. Copy the web app URL.
5. After any later change to `Code.gs`: **Deploy → Manage deployments → ✏️ → New version → Deploy**. Saving alone does not update the live version.

### 2. Front end (GitHub Pages)
1. Put all the app files in the root of the repo (see the table above).
2. In `index.html`, set `API_URL` to your Apps Script web app URL.
3. **Settings → Pages**: deploy from the main branch, root folder.
4. Open the page, enter your secret key once, and you are in. On iPhone use **Share → Add to Home Screen**.

### Updating the app
Upload the changed files, then close and reopen the app. The footer shows the version, so you can confirm the new one loaded. If a service worker keeps an old copy, bump `CACHE` in `sw.js` (for example `mf-pnl-v5` to `mf-pnl-v6`).

## Security notes

This is a personal tool with simple protection. Know its limits:
- The secret key is the only thing protecting your sheet. Make it long and random.
- The key is entered on each device and stored in that browser's local storage. Anyone who unlocks your phone and opens the app can see your data.
- Reads send the key in the request URL. Writes send it in the request body.
- The Face ID / fingerprint lock and the hide button are screen privacy only. They do not encrypt anything.
- Edit and delete only change a row if it still matches what the app last saw, so stale edits cannot overwrite newer data.
- "Reset this device" on the lock screen clears the key, lock and cached data from that browser.

## Known limits
- The live USD→INR rate needs internet. It is cached for 6 hours and falls back to $ until it loads.
- US growth figures treat money you add as deposits, not growth, and return per deposit is an estimate.
- Biometric lock depends on the phone's browser support (WebAuthn). It was not verified on every device.

## Tech
Vanilla HTML/CSS/JavaScript, Chart.js 4.4.1, Google Apps Script, Google Sheets, GitHub Pages. No frameworks, no build tools.
