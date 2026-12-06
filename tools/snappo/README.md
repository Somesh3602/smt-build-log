# SnapPO — invoice to draft purchase order

*Snap the invoice. Get the purchase order.*

Reads a supplier invoice (photo or PDF), matches every line to our products and creates a **draft** PO in Cin7. A manager still authorises every PO.

**Stack:** Google Apps Script (Code.gs + Index.html), Google Sheet for mappings and history, Cin7 Core API, Claude API for reading invoices.

## How it matches products

Best match first: learned mappings from my past corrections → supplier codes → barcode → SKU → fuzzy name match, each with a confidence score I review before creating the PO.

## How I built it

1. **v1 — Node.js / Express app** with the full matching engine. Worked, but needed a server to run.
2. **v2 — rebuilt in Apps Script** so it runs inside our Google account with nothing to host. This is the version in use.
3. Tested with a real messy invoice: crossed-out lines and handwritten quantity changes.
4. Recorded a 90-second demo with a made-up supplier and generic product names (it stops at Preview, no real PO).

## Changelog

| Date | What changed | Problem → fix |
| --- | --- | --- |
| 4 Dec 2026 | Demo video for clients (voiceover + music versions) | — |
| 4 Dec 2026 | Totals now match the supplier's | My own calculation of an invoice total didn't match the app → found rounding bugs; now rounds per line and shows GST and freight separately |
| 4 Dec 2026 | Fixes from real invoices | Cheaper model rejected forced tool calls → changed the call. Cin7 needs an "Approach" field → defaults to "Stock first". App broke after creating a PO (date data) → send data as JSON text |
| 4 Dec 2026 | Cost control | High invoice volume → cheap fast model by default, "Re-read with stronger AI" button for hard invoices |
| 4 Dec 2026 | Caught a wrong quantity in review (12 read instead of 1 on a cased item) | Kept manual review before every PO |
| Dec 2026 | v2 in Apps Script with a Google Sheet; setup and Cin7 locations | Script was first made standalone instead of attached to the Sheet → recreated it from the Sheet |
| Dec 2026 | v1 Node.js app with matching engine | Needed a server → rebuilt as v2 |

## Files

Source files go in [`src/`](src/). API keys live in Script Properties, never in the code.
