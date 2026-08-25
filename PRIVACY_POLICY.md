# Privacy Policy — ReceiptLens

**Last updated: 21 July 2026**

ReceiptLens ("the app") is a receipt scanning application published by CODNET. This policy
explains, in plain language, what the app does with your information.

## Summary

**ReceiptLens does not collect, transmit, or share any personal data.** Everything the app
produces stays on your device. The app does not hold the Android `INTERNET` permission, so it is
technically incapable of sending your data anywhere.

## Information we collect

**None.** We do not collect, receive, store on our servers, or have any access to:

- your receipts, receipt photos, or their contents
- merchant names, product names, prices, dates, or totals extracted from your receipts
- your identity, contacts, location, device identifiers, or advertising ID
- usage analytics, crash reports, or diagnostics

We operate no servers or backend for this app, and no account or sign-in exists.

## Information stored on your device

The app stores the following locally, in its private application storage, accessible only to the
app itself:

| Data | Purpose | Retention |
|---|---|---|
| Receipt photos you capture or import | Re-reading a receipt later | Until you delete them, or immediately after text extraction if you turn off "Keep receipt images" |
| Extracted receipt data (merchant, date, total, products, prices, quantities) | The core function of the app | Until you delete the receipt |
| Your verification marks (bought / not recognized / review later) | Tracking what you have checked | Until you delete the receipt |
| Your edits to merchant names and search terms | Improving future scans on your device only | Until you clear app data |
| Settings (language, theme, currency, market, image retention) | Remembering your preferences | Until you clear app data |

Uninstalling the app permanently deletes all of it. Cloud backup is disabled
(`android:allowBackup="false"`), so this data is not copied to Google Drive or any other backup.

## Permissions

- **Camera** — used only while you are scanning a receipt, to photograph it. Photos are saved in
  the app's private storage, never to your shared gallery. The permission is requested only when
  you start the scanning flow, and the app remains fully usable without it (via gallery import).

The app requests **no other permissions**. It does not request internet access, storage access,
location, contacts, or any identifier.

To import an existing photo, the app uses the Android system photo picker, which grants access to
only the specific image you select and requires no storage permission.

## Text recognition (OCR)

Text recognition runs entirely on your device using Google ML Kit's bundled, offline recognition
model. Your receipt images are never uploaded for processing.

## Product image search

When you tap "View product images", the app opens **your browser** with a Google Images search for
the product name. This is a normal web link — the app does not embed, read, scrape, or receive any
results.

Once your browser opens, you are using Google Search, which is governed by
**Google's own Privacy Policy** (https://policies.google.com/privacy), not by this one. The search
query contains the product name, the merchant name (if detected), and the market term shown in
Settings. You can review and edit that query before it is sent.

## Sharing and export

Sharing a receipt summary or exporting JSON is always initiated by you, and the destination is
whichever app you pick from the Android share sheet. We receive nothing.

## Children

The app is not directed to children and collects no data from anyone, including children.

## Your choices

- Turn off "Keep receipt images" so photos are deleted immediately after text extraction.
- Delete all stored images at any time (Settings → Your privacy).
- Delete an individual receipt, or delete all receipts and images at once.
- Uninstall the app to remove every trace of its data from your device.

## Changes to this policy

If this policy changes, the updated version will be published at the same address and the "Last
updated" date above will change. Because the app collects nothing, we do not expect material
changes.

## Contact

Questions about this policy: **kingnassim40@gmail.com**
