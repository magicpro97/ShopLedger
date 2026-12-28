# AGENTS.md — ShopLedger

ShopLedger is a small Node.js / Express billing app for a kirana shop: products,
orders (POS billing), a customer khata (credit) ledger, khata settlements, and
reports (dashboard + GST reconciliation vs. the printed invoice).

## Run it

- `npm start` — serves http://localhost:3000 (`PORT` overrides).
- `npm test` — `node --test`, no extra dependencies. Tests run in memory and
  must never write `data/db.json`.

## Layout

| Path | What it does |
| --- | --- |
| `server.js` | Express app, static `public/`, mounts `routes/*` under `/api`, `GET /orders/:id/invoice` HTML. |
| `config.js` | Shop details, GST HSN slabs (`tax.hsnSlabs`), coupon definitions (`coupons`). |
| `routes/orders.js` | `POST /api/orders` (validate → stock check → coupon → pricing → khata → reserve → store), `POST /api/orders/:id/cancel`, `GET /api/orders`. |
| `routes/customers.js` | `GET /api/customers`, `POST /api/customers/:id/settle`. |
| `routes/products.js`, `routes/reports.js` | Product list, dashboard summary, GST reconciliation, cart preview. |
| `lib/pricing.js` | **Single source of truth** for money: `computeTotals(items, coupon)` — apportions coupon discount across lines, applies HSN slab to the post-discount taxable value. |
| `lib/tax.js` | `getRateForItem` (hsn → slab, fallback `tax.defaultRate`), `splitCgstSgst`. |
| `lib/coupons.js` | Validation and `calculateDiscount` (minOrder, `maxDiscount` cap, active flag). |
| `lib/inventory.js` | `getSellableStock` (stock − reserved), `check`, `reserve`, `release`. |
| `lib/orders.js` | `add`, `get`, `cancel`, `list` (search/status/date range, newest first). |
| `lib/ledger.js` | Khata: `chargeOrderToKhata`, `reverseOrderDebit`, `recordSettlement`, `listCustomers`. |
| `lib/dates.js` | Dates. `data/db.json` stores `DD/MM/YYYY`; `normalizeDateKey` turns either format into `YYYY-MM-DD`. |
| `lib/invoice.js` | Printable invoice `render(order)`; figures come from `pricing.computeTotals`. |
| `lib/reports.js` | Dashboard summary and GST reconciliation (invoice vs. ledger). |
| `lib/store.js` | Read/write `data/db.json`, audit log. |
| `public/` | Vanilla JS POS UI (`js/app.js`) — cart, order history, khata tab. |

## Rules for changing code

- Money: reuse `pricing.computeTotals`; never re-implement tax/discount maths in a
  second place (`lib/invoice.js` is the cautionary tale behind ticket #1).
- Order line items use `id` for the product id (not `productId`).
- Quantities: `qty` may equal the sellable stock; only `qty > sellable` is out of stock.
- Dates: compare via `dates.normalizeDateKey`, never raw `DD/MM/YYYY` strings.
- Numbers posted from the UI form arrive as strings — coerce with `Number()` before arithmetic.
- Tests: add a `node:test` file under `test/`, use in-memory fixtures; do not run
  writes against `data/db.json`.
- Smallest fix that solves the ticket; touch only the module the ticket is about.
