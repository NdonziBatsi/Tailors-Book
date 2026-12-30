# Order Book

A free, offline web app for a tailor: clients and measurements, orders and stages, payments, invoices, expenses and receipts, fabric stock, earnings and profit, WhatsApp messages, receipts and job cards, and scanning handwritten record pages with Google Gemini.

## How it works

- **No server, no accounts.** Everything is stored on the phone in the browser's storage (IndexedDB). Nothing in this repository contains client data.
- **Works offline** once opened. Scanning needs internet.
- **Install** from Chrome: menu → *Add to Home screen* (or *Install app* in Settings).
- **Backups:** Settings → *Save backup* creates one `.json` file with all records and photos. Keep it in Google Drive or send it to yourself on WhatsApp. *Restore from backup* merges it back in, keeping whichever copy of each record is newer.
- **Scanning** uses Google's Gemini API free tier. Get a key at <https://aistudio.google.com/apikey> and paste it in Settings. The key is stored only on the phone and is never included in backups. The model defaults to `gemini-flash-latest` and can be changed in Settings.

## Invoices

- Numbered automatically (`INV-0001` by default; prefix and next number are set in Settings).
- Create one from an order (it shares that order's payments and sets the order's price to the invoice total), or on its own for alterations and other work.
- Line items, discount and optional tax. Status is worked out for you: Draft, Sent, Part paid, Overdue, Paid or Cancelled.
- Share as a PDF or image straight to WhatsApp, with a ready-written message. The PDF maker (jsPDF from cdnjs) downloads the first time it's used online and is then cached for offline use.
- Payment details set in Settings are printed on every unpaid invoice.

## Expenses and receipts

- Money → Expenses & receipts, or Scan → Receipt: photograph a till slip and Gemini fills in the shop, date, amount, category, payment method and items. She checks it before saving; the photo is kept with the expense.
- Fabric receipts can add the metres straight to fabric stock, with the cost per metre worked out.
- Spending by category, money in, and profit for this month, last month, this year or all time.
- **Export** gives a CSV of every payment in and expense out for the period, with totals, for Excel, Google Sheets or a bookkeeper.

## Android app

The same `index.html` is packaged as an Android app with [Capacitor](https://capacitorjs.com). GitHub Actions (`.github/workflows/android.yml`) builds it on every push that changes the app, signs it, and publishes it as the latest release:

<https://github.com/NdonziBatsi/tailors-book/releases/latest/download/order-book.apk>

Signing needs two repository secrets: `ANDROID_KEYSTORE_B64` (the keystore, base64) and `ANDROID_KEYSTORE_PASSWORD`. Without them the workflow makes a debug build, which can't be updated in place. Keep the keystore safe: every future update must be signed with the same key.

The app keeps its own records, separate from the browser version. To move across, save a backup in one and restore it in the other.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `sw.js` | Offline cache. Bump `VERSION` after changing files |
| `manifest.webmanifest`, `icon*` | Install name and icons |
| `package.json`, `capacitor.config.json`, `assets/` | Android app packaging and icon sources |

## Hosting

Served by GitHub Pages from the `main` branch root. Any static host works.
