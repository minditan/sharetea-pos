# Sharetea POS

A full-stack point-of-sale system built for a bubble tea shop that needs ordering, kitchen workflow, inventory, and reporting in one place — without paying for a commercial POS subscription.

I built this during **CSCE 331 (Software Engineering)** at Texas A&M. The class was structured as a team project, but most of my contribution landed on the customer ordering flow, manager dashboards, reporting modules, database integration, and the deployed frontend/backend wiring. This repo is my personal export of that work.

**Live demo:** [project3-team40-frontend.onrender.com](https://project3-team40-frontend.onrender.com)

## Why this project matters to me

Bubble tea shops run on fast customization — size, sweetness, ice, toppings — and the checkout line moves quickly. I wanted software that handled that complexity without feeling clunky. Sharetea POS connects the customer screen, cashier checkout, kitchen tickets, manager tools, and inventory in one PostgreSQL-backed app so every role sees the same live data.

The reporting side was especially useful to build: X-reports for hourly sales, Z-reports for end-of-day reconciliation, and restock alerts when inventory drops below a threshold. That forced me to think about how UI decisions connect to real business operations, not just how a screen looks.

## What's in here

| Layer | Stack |
|-------|-------|
| Frontend | React, Vite |
| Backend | Node.js, Express |
| Database | PostgreSQL (DAO-style data access) |

**Main features**
- Drink builder with size, sweetness, ice, and topping options
- Cart, checkout, and order confirmation flows
- Separate views for customer, cashier, kitchen, manager, and menu board
- Inventory tracking with threshold-based restock alerts
- Sales, restock, X-report, and Z-report modules
- Deployed through Render (frontend + backend)

## Project structure

```
/
├── client/     React frontend
└── server/     Express API + PostgreSQL
```

## Run locally

**Server**
```bash
cd server
# create .env with DATABASE_URL and any API keys you need
npm install
npm run dev
```

**Client**
```bash
cd client
# create .env.local with VITE_API_URL=http://localhost:5000
npm install
npm run dev
```

**Demo login notes**
- Cashier view password: `1234`
- Manager view: sign in with a TAMU email (OAuth)

## What I took away

This was my first time owning a full deployed product end-to-end — React UI, API routes, SQL schemas, and reporting logic that had to stay consistent across views. It made abstract "full-stack" coursework feel like something a real shop could actually run.
