# Mutual Fund P&L Tracker

A personal, phone-first dashboard for tracking daily mutual fund profit/loss and a US stock portfolio. It runs as a simple web page on GitHub Pages and keeps its data in a Google Sheet.

## Features

**Mutual funds**
- Add, edit and delete daily P&L entries
- Overview by Today / Week / Month / 3M / Year / All, with comparisons and highlights
- Charts for trend, weekdays, drawdown and streaks
- Monthly performance and monthly portfolio snapshots

**US stocks**
- Track total invested and portfolio value over time
- Daily change, drawdown, XIRR and return per deposit
- $ / ₹ toggle with a live exchange rate
- Net worth card combining mutual funds and US stocks

**App**
- Installs on a phone's home screen and works offline
- Optional Face ID / fingerprint lock
- Hide button for numbers and charts

## How it works

```mermaid
flowchart LR
    A[📱 Phone / Browser<br/>GitHub Pages] <--> B[⚙️ Google Apps Script]
    B <--> C[📊 Google Sheet]
    A --> D[💾 Offline cache]
```

## Setup

```mermaid
flowchart TD
    S1[Create a Google Sheet] --> S2[Add Code.gs in Apps Script]
    S2 --> S3[Deploy as a web app]
    S3 --> S4[Paste the web app link into index.html]
    S4 --> S5[Upload the files to GitHub]
    S5 --> S6[Turn on GitHub Pages]
    S6 --> S7[Open the page and add to Home Screen]
```

## Updating

```mermaid
flowchart LR
    U1[Change files] --> U2[Upload to GitHub]
    U2 --> U3[Close and reopen the app]
    U3 --> U4[Check the version in the footer]
```

If you change `Code.gs`, deploy it again as a new version in Apps Script.

## Files

| File | Purpose |
|---|---|
| `index.html` | The app |
| `chart.min.js` | Charts library (Chart.js) |
| `sw.js` | Offline support and updates |
| `manifest.json` and icon files | Home-screen app details |
| `Code.gs` | Google Apps Script backend |

## Built with

HTML, CSS, JavaScript, Chart.js, Google Apps Script, Google Sheets, GitHub Pages.
