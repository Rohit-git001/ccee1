# ⬡ CCEE — Cryptographic Contract Execution Engine

> **Immutable obligation registry with SHA-256 proof-of-breach and auto-generated legal PDF notices.**  
> 100% client-side. No server. No Node.js. Open `index.html` and go.

---

```
 ██████╗ ██████╗███████╗███████╗
██╔════╝██╔════╝██╔════╝██╔════╝
██║     ██║     █████╗  █████╗  
██║     ██║     ██╔══╝  ██╔══╝  
╚██████╗╚██████╗███████╗███████╗
 ╚═════╝ ╚═════╝╚══════╝╚══════╝
Cryptographic Contract Execution Engine v4.1.0
```

---

## ✦ Overview

CCEE is a **single-file, zero-dependency browser application** that lets you commit, track, and enforce financial contracts with cryptographic integrity. Every contract is fingerprinted with a **SHA-256 hash** at the moment of commitment. When a contract's due date and time passes, it automatically flips to **Breached** status — and a legally-styled **PDF breach notice** can be downloaded instantly, containing the full hash proof.

Built for demo, portfolio, and educational purposes. Looks serious. Works seriously.

---

## ✦ Screenshots

| Dashboard | Breach Notice PDF |
|-----------|-------------------|
| Dark techy UI with live countdown timers | Gold-accented PDF with SHA-256 proof block |

---

## ✦ Features

| Feature | Details |
|---|---|
| 🔐 **SHA-256 Hashing** | Every contract is hashed via native `SubtleCrypto` — no libraries |
| 📋 **Contract Registry** | Full dashboard table with Obligor, Obligee, Amount, Due Date + Time |
| ⏱ **Live Countdown** | Committed contracts show a live `Xm Ys` countdown to breach |
| ⚠️ **Auto Breach Detection** | Status flips automatically when the due datetime passes |
| 📄 **PDF Breach Notices** | One-click download of a legal-style breach notice with hash proof |
| 💾 **localStorage Persistence** | Contracts survive page refreshes |
| 🕐 **12hr Time Input** | Due time picker with live AM/PM preview |
| 🔄 **Auto-refresh** | Dashboard re-evaluates all statuses every 10 seconds |
| 🌐 **Zero Dependencies** | Only external resource: jsPDF from cdnjs CDN |

---

## ✦ Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/ccee.git

# 2. Open the file — that's it
open index.html
```

Or just **download `index.html`** and double-click it. No npm, no build step, no server required.

> ⚠️ SHA-256 (`SubtleCrypto`) requires a **secure context**.  
> If hashing fails when opening as a local file, serve it over localhost:
> ```bash
> npx serve .
> # or
> python3 -m http.server 8080
> ```

---

## ✦ How It Works

### 1. Committing a Contract

Fill in the form fields and click **Commit to Ledger**:

- **Obligor** — the paying party
- **Obligee** — the receiving party  
- **Amount** — USD obligation
- **Due Date** — calendar date picker
- **Due Time** — time picker with live 12hr AM/PM preview
- **Subject** — brief description of the obligation

On commit, CCEE:
1. Generates a unique contract ID (`Date.now()` in base-36)
2. Constructs a canonical payload string: `id|payer|payee|amount|date|time|subject|timestamp`
3. Computes `SHA-256` of that payload via `window.crypto.subtle.digest`
4. Stores the contract object in `localStorage`

### 2. Status Logic

| Status | Condition |
|--------|-----------|
| `Committed` | Due datetime has not yet passed |
| `Executed` | Manually marked as fulfilled via the Execute button |
| `Breached` | Current time has passed `dueDate + dueTime` |

Status is re-evaluated on every render (every 10 seconds automatically, or on any user action).

### 3. Breach PDF

When a contract is **Breached**, its hash becomes a clickable link and a **↓ PDF** button appears. Clicking either generates a `jsPDF` document containing:

- Case reference number
- Parties (Obligor / Obligee)
- Obligation summary and amount
- Exact due date and time
- Legal findings paragraph
- Full SHA-256 hash proof block
- Commitment timestamp

The PDF is saved as `CCEE_Breach_Notice_<ID>.pdf`.

---

## ✦ File Structure

```
ccee/
└── index.html    ← entire application (HTML + CSS + JS, ~600 lines)
```

That's it. One file.

---

## ✦ Tech Stack

| Layer | Technology |
|-------|-----------|
| UI | Vanilla HTML5 + CSS3 |
| Fonts | [Cinzel](https://fonts.google.com/specimen/Cinzel) + [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono) via Google Fonts |
| Hashing | `window.crypto.subtle.digest('SHA-256', ...)` — native browser API |
| PDF | [jsPDF 2.5.1](https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js) via cdnjs |
| Storage | `window.localStorage` |
| Framework | None |

---

## ✦ Contract Payload Format

The string hashed for each contract:

```
{id}|{payer}|{payee}|{amount}|{dueDate}|{dueTime}|{subject}|{timestamp}
```

**Example:**
```
M2HKXR1A|Acme Corp|John Doe|15000|2026-03-01|14:30|Software development services|2025-12-01T09:00:00.000Z
```

SHA-256 of the above produces a deterministic 64-character hex string that acts as the contract's immutable fingerprint.

---

## ✦ Testing Breach Detection

To test the full breach + PDF flow in under 2 minutes:

1. Set **Due Date** to today's date
2. Set **Due Time** to 1–2 minutes from now (check the live 12hr preview)
3. Fill in the other fields and click **Commit to Ledger**
4. Watch the countdown in the dashboard (`⏱ 1m 30s`)
5. After the time passes, the next 10-second auto-refresh flips it to **⚠ Breached**
6. Click the hash or **↓ PDF** button to download the breach notice

---

## ✦ Customisation

| What | Where in `index.html` |
|------|----------------------|
| Color palette | `:root` CSS variables at the top of `<style>` |
| Auto-refresh interval | `setInterval(renderTable, 10000)` — change `10000` (ms) |
| Default time fallback | `var timeVal = ... || '23:59'` in `commitContract()` |
| PDF legal text | `pdfSection(...)` calls in `downloadBreachPDF()` |
| Ticker messages | `var TICKER_ITEMS = [...]` array |
| localStorage key | `var STORAGE_KEY = 'ccee_v3'` — increment to reset all stored data |

---

## ✦ Browser Compatibility

| Browser | Status |
|---------|--------|
| Chrome 80+ | ✅ Full support |
| Firefox 75+ | ✅ Full support |
| Safari 14+ | ✅ Full support |
| Edge 80+ | ✅ Full support |

`SubtleCrypto` is available in all modern browsers. Requires HTTPS or localhost for secure context.

---

## ✦ Disclaimer

This project is for **demonstration and educational purposes only**. It does not constitute legal advice. Generated breach notices are not legally binding documents. Consult qualified legal counsel for actual contract enforcement.

---

## ✦ License

MIT — do whatever you want with it.

---

<div align="center">

**CCEE &nbsp;·&nbsp; Cryptographic Contract Execution Engine**  
*Built with zero dependencies. Runs anywhere. Looks immutable.*

</div>
