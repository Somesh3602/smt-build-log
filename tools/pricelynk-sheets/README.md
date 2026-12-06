# PriceLynk on Google Sheets

My rebuild of PriceLynk (prices, staff tag printer, admin portal) on Apps Script with Google Sheets as the database. The original Firebase version keeps running untouched as a safety net.

Full story so far: [main build log](../../README.md#price-tags-and-pricelynk).

**Stack:** Google Apps Script, Google Sheets, HTML pages on Netlify, Epson TM-T82X thermal printer, Cin7 Core API.

## Changelog

| Date | What changed | Problem → fix |
| --- | --- | --- |
| 1 Dec 2026 | Stock Transfer page sped up: product list cached on the phone once, entries saved locally and synced in batches; restyled to match the admin portal | Saving each scan to the server was too slow on the floor → local-first with background sync |
| Late Nov 2026 | Stock Transfer page: scan or search, qty + expiry + batch, PDF/CSV/WhatsApp share, Open → Sent → Received, stored in the Sheet so every store sees it, offline queue | Old transfer form kept history on one device only → moved it to the shared Sheet |
| Late Nov 2026 | Meeting report: one CSV per outlet with only the net price changes since the last meeting, ≥10% jumps flagged | Prices changed and changed back were showing up → collapse to latest price |
| Late Nov 2026 | Print tracking: staff printer shows only tags not yet printed at the current price; admin shows tags to print per outlet | Printing by date missed or repeated tags |
| Late Nov 2026 | SKU as the product key; multiple customers with separate data; safety hold if a sync would reprice >10% of products | Products sharing barcodes were being lost under Firebase → switched to SKU. Live Cin7 price fetch returns $0 for calculated prices → kept the email import |
| Late Nov 2026 | Admin portal redesigned in a "Shelf Tag" style | — |

"Server unreachable" errors came from creating a new deployment each time instead of updating the existing one that the pages link to. Fix: always Manage deployments → Edit → New version.

## Files

Source files go in [`src/`](src/). Keys, sheet IDs and customer data are removed before upload.
