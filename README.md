<div align="center">

  # 🍣 Sushi Bae

  **A responsive ordering and kitchen-invoice workflow for a small sushi-bake business.**

  ![React](https://img.shields.io/badge/React-19-149ECA?logo=react)
  ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
  ![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
  ![Express](https://img.shields.io/badge/Express-5-000000?logo=express)
</div>

## Overview

Sushi Bae turns a menu order into a customer-facing receipt and a structured kitchen notification. It was designed around a simple mobile flow: choose trays, adjust quantities and nori, enter delivery details, review the basket, and generate the order.

## Features

- Menu options for Kani Mango, Tuna, and Overload sushi bakes.
- Solo, clique, and family tray sizes with product-specific pricing.
- Quantity controls and optional paid extra-nori packs.
- Automatic free-nori calculation based on tray quantity.
- Multi-item cart with line removal and live totals.
- Customer name, contact number, and delivery-date collection.
- Required-field and empty-cart validation.
- Unique order-number generation.
- Receipt view with per-item breakdown, nori totals, and final price.
- Kitchen invoice delivery through a Cloudflare Worker.
- Express proxy fallback for environments where direct browser requests are blocked by CORS.
- Responsive interface, animated transitions, and status notifications.

## Order flow

```mermaid
flowchart LR
    A[Choose product and size] --> B[Set quantity and extra nori]
    B --> C[Add item to cart]
    C --> D[Enter customer and delivery details]
    D --> E[Generate receipt]
    E --> F[Send structured invoice to kitchen endpoint]
```

## Technology

- React 19 and TypeScript
- Vite and Tailwind CSS 4
- Motion for interface transitions
- Lucide React icons
- Express 5 for production hosting and the invoice proxy
- Cloudflare Worker endpoint for kitchen notification delivery

## Getting started

### Requirements

- Node.js 20 or newer
- npm

```bash
git clone https://github.com/Mateeoow/sushi_bae.git
cd sushi_bae
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Production build

```bash
npm run build
npm start
```

The build command creates the Vite frontend and bundles the Express server into `dist/server.cjs`.

## Project structure

```text
src/App.tsx       Ordering flow, calculations, receipt, and notifications
src/types.ts      Product, cart, order, and receipt contracts
src/index.css     Tailwind entry point and application styles
server.ts         Express host and kitchen-invoice proxy
vite.config.ts    Vite and React configuration
```

## Invoice integration

The application currently sends order data to the configured Cloudflare Worker URL and falls back to `POST /api/send-invoice` through the Express server. Anyone adapting this project for another business should replace the endpoint with one they own and verify authentication, abuse protection, CORS behavior, and how customer data is retained.

Do not place email credentials or other private keys in browser code.

## Current limitations

- Menu items and prices are currently defined in code.
- Orders are not stored in a database.
- There is no inventory, payment, or administrator dashboard yet.
- The receipt is intended for screenshot/reference and is not a tax invoice.

## Author

Built by [Martin Gayem](https://github.com/Mateeoow) as a practical small-business ordering project.
