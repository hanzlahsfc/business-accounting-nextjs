# Bismillah Business Suite

Mobile-first account book for a retail or general store: sales, purchases, stock, party ledgers, cash, and double-entry accounts, all from simple daily entries.

**Live demo:** [demo-buisiness-software.vercel.app](https://demo-buisiness-software.vercel.app)

![Dashboard showing receivables, payables, cash, stock, and recent invoices](docs/dashboard.png)

## Features

- Sales invoices and purchase bills with line items, discount, freight, and part payment
- Customer and supplier ledgers, receipts, and supplier payments
- Stock with units, average cost, reorder level, and movement history
- Expenses by category, paid from cash or bank
- Chart of accounts, account ledgers, trial balance, and cash/bank books
- Reports: receivable and payable ageing, sales and purchase registers, item profit, stock valuation, profit and loss, and day book
- Printable invoices, including an 80mm thermal receipt layout
- JSON backup and restore; data stays in the browser (`localStorage`)

Every invoice, bill, receipt, payment, and expense posts both sides of the ledger in `lib/accounting.ts`. Party balances, stock value, profit, and the trial balance are derived from those postings.

## Screenshots

| New sale | Reports |
| --- | --- |
| ![New sale invoice with product grid](docs/new-sale.png) | ![Receivable ageing report](docs/reports.png) |

<p align="center">
  <img src="docs/dashboard-mobile.png" alt="Dashboard on a mobile viewport" width="280" />
</p>

## Tech stack

- Next.js 16 (App Router)
- React 19
- TypeScript
- Browser `localStorage` (no database or API server)

## Setup

Requires Node.js 20 or later.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

The app loads a sample retail business so every screen has data. Use **Settings → Reset demo data** to restore it. Download a JSON backup from Settings before clearing the browser or switching devices.

Production build:

```bash
npm run build
npm run start
```

## Environment variables

No environment variables are required. See [`.env.example`](.env.example). Do not commit real customer records, phone numbers, or credentials.

## Tests

This repository has no automated test suite. To verify a production build:

```bash
npm run build
```

## Deploy

Import the repository into Vercel and deploy. No environment variables are needed.

## Project layout

```
app/                 pages
components/          shell, forms, document editor, document view
lib/accounting.ts    postings, balances, ledgers, ageing, profit and loss
lib/seed.ts          sample retail business
lib/store.tsx        state, actions, and browser persistence
docs/                screenshots
```

## Notes

- Amounts are in PKR, with Lac / Crore on summary cards.
- Sample party phone numbers in `lib/seed.ts` are placeholders.
- Deleting a document reverses its effect on stock, ledgers, and cash.
