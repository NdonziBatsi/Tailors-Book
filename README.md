# Order Book

A free, offline web app for a tailor: clients and measurements, orders and stages, payments, invoices, expenses and receipts, fabric stock, earnings and profit, WhatsApp messages, receipts and job cards, and scanning handwritten record pages with Google Gemini.

## How it works

- **Cloud storage with Firebase.** She signs in with email and password; records are kept in Firestore under `users/{her id}/` and sync to every device she signs in on. Nothing in this repository contains client data.
- **Works offline.** Firestore keeps a copy on the device and syncs changes when the connection returns. The first sign-in, and scanning, need internet.
- **Moving from the phone-only version:** after signing in on a device that has older records saved locally, the app offers to move them into the account.
- **Install** from Chrome: menu → *Add to Home screen* (or *Install app* in Settings).
- **Backups (optional extra copy):** Settings → *Save backup* creates one `.json` file with all records and photos. Keep it in Google Drive or send it to yourself on WhatsApp. *Restore from backup* merges it back in, keeping whichever copy of each record is newer.
- **Scanning** uses Google's Gemini API free tier. A shared key is read from the Firestore document `config/app` (field `geminiKey`), which only signed-in accounts can read and nobody can change from the app. A user can still add her own key in Settings, which takes priority. Keys are never in the app's code or in backups. The model defaults to `gemini-flash-latest` and can be changed in Settings.

## Firebase setup

1. In the Firebase console, add a **Web app** to the project and copy its config into `firebase-config.js`.
2. **Authentication → Sign-in method:** enable **Email/Password**. Under **Settings → Authorised domains**, add `ndonzibatsi.github.io`.
3. **Firestore Database:** create it in production mode, then paste `firestore.rules` into the **Rules** tab and publish. The rules let each signed-in person read and write only their own records.

Photos, receipts and the logo are stored in Firestore as compressed images (each under 1 MB), so Firebase Storage isn't needed and everything fits the free Spark plan. The Firebase SDK (13.4.0, compat builds) is kept in `vendor/` so the app starts offline.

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

The app and the web version share the same records once she signs in with the same account.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `sw.js` | Offline cache. Bump `VERSION` after changing files |
| `firebase-config.js` | The Firebase web app settings |
| `firestore.rules` | Security rules to paste into Firestore |
| `vendor/` | Firebase SDK |
| `manifest.webmanifest`, `icon*` | Install name and icons |
| `package.json`, `capacitor.config.json`, `assets/` | Android app packaging and icon sources |

## Hosting

Served by GitHub Pages from the `main` branch root. Any static host works.
