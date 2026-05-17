# Sin Clothing — Business Tracker

A single-file web app for tracking the profit and ad performance of the
Sin Clothing store.

## Features

- **Weekly entry** — daily ad spend, orders, revenue, deliveries, COGS,
  delivery cost and returns, with auto-calculated KPIs.
- **COD-aware metrics** — delivery-adjusted break-even ROAS, RTO/return
  loss, and profit per delivered order.
- **Monthly P&L** — week roll-ups into a proper profit & loss statement.
- **Trends** — profit, ROAS vs break-even, revenue vs ad spend, and a
  cost-breakdown chart.
- **Product calculator** — price a drop before spending on ads.
- **Backup & restore** — JSON backup, JSON restore, and CSV export.

## Usage

Open `index.html` in any modern browser, or visit the deployed URL.

> **Note:** all data is stored in the browser's `localStorage`. It is
> per-device and per-browser — it does not sync across devices. Use the
> Backup / Restore buttons to move data between devices, and back up
> regularly.

## Deploy

It is a static site with no build step. Any static host works
(Vercel, Netlify, GitHub Pages, Cloudflare Pages) — point it at this
folder and it serves `index.html` at the root.
