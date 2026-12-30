# FreshTrack — Smart Food Expiry & Waste Prediction System

A full-stack **DBMS Level 3** academic project built with **Next.js (TypeScript)**, **PostgreSQL**, and **MongoDB**. Tracks inventory batches and expiry dates, records food waste transactionally, highlights an expiry-risk watchlist, manages role-based staff accounts, and logs application events in MongoDB.

> **Course Context:** Database Management Systems (DBMS) Mini Project — Semester 5

## Architecture

```mermaid
flowchart LR
    U["Browser\n(Admin / Staff)"] -- "HTTPS / App Router" --> N["Next.js + TypeScript\n(API Routes + Middleware)"]
    N -- "Relational CRUD & Transactions" --> PG[("PostgreSQL 15+\n(Products, Batches, Waste, Users)")]
    N -- "Event Audit Logging" --> MG[("MongoDB 7+\n(inventory_events)")]
```

## Key Features

- **Role-Based Access Control (Admin & Staff)** — Secure session auth with account status and session-version invalidation.
- **Inventory & Expiry Watchlist** — Create/edit batches, calculate expiry-risk categories transparently from expiry dates, and aggregate stock totals grouped by unit.
- **Transactional Waste Recording** — Updates batch stock and inserts waste records atomically inside a PostgreSQL transaction.
- **Polyglot Persistence (MongoDB Event Log)** — Records inventory creation/updates and waste events into the `inventory_events` collection.
- **Staff Account Management** — Admins can create staff, edit names/emails, reset passwords, and deactivate/reactivate access with stable IDs.
- **Relational Integrity & Viva Queries** — PK/FK constraints, checks, indexes, views (`v_inventory_expiry_risk`), triggers, and demo DML/transaction scripts under `sql/`.

> **Scope Note:** This is a runnable MVP using transparent expiry rules and historical summaries (not a trained ML forecasting model, automated emailer, or production deployment).

## Project Structure

```text
.
├── app/                     # Next.js App Router pages, layouts & REST API routes
│   ├── api/                 # auth, inventory, staff, waste endpoints
│   ├── inventory/           # Batch management views
│   ├── waste/               # Waste recording & history views
│   ├── staff/               # Admin staff account manager
│   └── login/               # Role-based sign-in page
├── lib/                     # PostgreSQL, MongoDB, auth & formatting helpers
├── sql/                     # schema.sql, seed.sql, dml_demo.sql, important_queries.sql
├── docs/                    # Project report, DB design, test plan & presentation
├── output/pdf/              # FreshTrack_Project_Report.pdf
├── tests/                   # Integration & staff access tests
├── .env.example             # Environment variable template
├── LICENSE
└── README.md
```

## Requirements

- **Node.js 20 LTS** (recommended)
- **PostgreSQL 15+**
- **MongoDB Community Server 7+** or **MongoDB Atlas**

## Setup Instructions

1. **Create the PostgreSQL database** named `smart_food_waste` and execute:
   ```sql
   -- In pgAdmin Query Tool or psql
   \i sql/schema.sql
   \i sql/seed.sql
   ```
2. **Configure environment variables:**
   ```bash
   cp .env.example .env.local
   ```
   Fill in `DATABASE_URL`, `MONGODB_URI`, `MONGODB_DB=smart_food_waste`, and a long random `SESSION_SECRET`.
3. **Install dependencies and run:**
   ```bash
   npm install
   npm run dev
   ```
4. Open `http://localhost:3000`.

### Demo Accounts *(after running `sql/seed.sql`)*

| Role | Email | Password |
| :--- | :--- | :--- |
| Administrator | `admin@freshtrack.local` | `Admin123!` |
| Staff | `staff@freshtrack.local` | `Staff123!` |

*(Replace demo credentials before any shared or deployed use.)*

## Useful Database Checks

**PostgreSQL:**
```sql
SELECT * FROM v_inventory_expiry_risk;

SELECT p.name, SUM(w.quantity) AS waste_qty, SUM(w.estimated_loss) AS loss
FROM products p
JOIN waste_records w ON w.product_id = p.id
GROUP BY p.name
ORDER BY waste_qty DESC;
```

**MongoDB (`mongosh`):**
```javascript
use smart_food_waste
db.inventory_events.find().sort({ createdAt: -1 }).limit(10)
db.inventory_events.aggregate([{ $group: { _id: '$type', count: { $sum: 1 } } }])
```

## Documentation & Testing

- [`docs/PROJECT_REPORT.md`](docs/PROJECT_REPORT.md) — Full project report
- [`docs/DATABASE_DESIGN.md`](docs/DATABASE_DESIGN.md) — Relational & document schema design
- [`docs/TEST_PLAN.md`](docs/TEST_PLAN.md) — Test cases and verification plan
- [`docs/CONFIGURATION_LINE_GUIDE.md`](docs/CONFIGURATION_LINE_GUIDE.md) — Environment configuration reference

## License

MIT License — see [LICENSE](LICENSE).
