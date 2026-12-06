# Warehouse Picking & Ordering App

Replaces our paper order forms. Stores order from the warehouse on their phones, I pick from one screen, and everyone sees live Cin7 stock.

**Stack:** Google Apps Script + Google Sheets web app, Cin7 Core API (stock by batch and expiry), PDF/Excel export.

## What it does

- Live warehouse stock from Cin7 every 15 minutes, including batch and expiry; product master synced daily
- Order form grouped by category in the same order I build pallets (bags at the bottom: salt, atta, rice; cartons on top)
- "Core" products (rice, atta, lentils, oils) stay on the form even at zero stock
- Pick for one store or several at once
- Flags when an order is bigger than system stock (usually an invoice not entered yet)
- Highlights short-dated lines (1–2 months, 10–20+ pcs) so stores can take them with the delivery
- PDF and Excel export for the inventory team and for checking at unloading

## How I built it

1. Wrote the requirements from how picking really works on the floor.
2. Chose Apps Script + Sheets so it runs on our Google account with no server.
3. Seeded ~80 products and categories from our 10 Nov order form.
4. Tested the full flow against a mock Cin7 and mock Google services before each release, with screenshots of every screen.
5. Deployed, then changed it after the first days of real use.

## Changelog

| Date | What changed | Problem → fix |
| --- | --- | --- |
| 6 Dec 2026 | New UI: sidebar on desktop, bottom tabs on mobile, dashboard charts for picking progress and pieces per store | First version worked but was hard to read on a phone → rebuilt the screens in SMT green |
| 6 Dec 2026 | Two-level PIN (warehouse / admin), checked on the server; admin Setup tab to rename, reorder and move products between categories | Stores could see Picking and Dashboard → stores now only get Order, Expiring and My Orders |
| Dec 2026 | First version live: Cin7 stock sync, category order form, multi-store picking, expiry alerts, PDF/Excel | Login error after update: the page was new but Code.gs was old → paste new Code.gs and deploy a new version. Stock stuck "2 days ago": auto-sync trigger never turned on → turned on the 15-min sync and checked the SyncLog tab |

Cin7 location names must match exactly (including bin names), so I added a matcher for `location:bin` names.

## Files

Source files (Code.gs, Index.html) go in [`src/`](src/). Keys and PINs live in Script Properties, never in the code.
