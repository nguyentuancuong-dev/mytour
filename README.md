# MyTour — Multi-Tenant Tour Agency ERP System

A full-stack, multi-tenant Enterprise Resource Planning (ERP) platform designed for travel agencies to manage tour packages, departures, bookings, third-party resources, and customer relationships within an isolated, role-based environment.

---

## Key Business Domains

- **Multi-Tenancy & Access Control:** Organization-level data isolation with Role-Based Access Control (RBAC) for Admin, Tour Manager, Booking Agent, and Resource Coordinator roles, alongside tenant-specific currency, timezone, and policy configurations.
- **Tour & Departure Management:** Cataloging of tour packages, day-by-day itineraries, dynamic pricing tiers, seat capacity tracking, and departure status lifecycles (`Open`, `Guaranteed`, `Sold Out`, `Cancelled`).
- **Booking & Invoicing Lifecycle:** End-to-end reservation workflow (`Pending`, `Confirmed`, `Cancelled`, `Completed`), passenger manifest management, and automated cost calculation based on passenger types, add-ons, and discounts.
- **Resource Allocation:** Centralized inventory and vendor management covering accommodations, transportation fleets/drivers, attraction vouchers, and tour guides assigned to specific departures.
- **Customer Relationship Management (CRM):** Centralized traveler profiles, travel history, spend tracking, and automated operational reminders.

---

## Tech Stack

### Backend
- **Framework:** Python, FastAPI, Uvicorn, Pydantic v2
- **Database & ORM:** PostgreSQL, SQLAlchemy 2.0 (Async), `asyncpg`, Alembic (Database Migrations)
- **Security & Auth:** JWT (`PyJWT`), Password Hashing (`passlib[bcrypt]`), Multi-Tenant RBAC

### Frontend
- **Framework & Language:** React 19, TypeScript, Vite
- **Styling & Routing:** Tailwind CSS v4, React Router v7, Lucide Icons

---

## Project Structure

```text
mytour/
├── backend/
│   ├── alembic/              # Database schema migrations
│   ├── app/
│   │   ├── core/             # Configuration, security, and multi-tenant dependencies
│   │   ├── domain/           # Core ERP business logic and domain models
│   │   ├── schema/           # Pydantic request/response schemas
│   │   └── main.py           # FastAPI application entrypoint
│   ├── md/                   # Domain context and architectural documentation
│   ├── alembic.ini
│   └── requirements.txt
└── frontend/
    ├── docs/                 # UI/UX design documentation
    ├── src/
    │   ├── components/       # Reusable UI components
    │   ├── context/          # Global state & tenant/auth context
    │   ├── layouts/          # Page layout wrappers
    │   ├── pages/            # Application views
    │   └── main.tsx          # React entrypoint
    ├── package.json
    └── vite.config.ts
```

---

## Getting Started

### Prerequisites
- Python 3.11+
- Node.js 20+
- PostgreSQL 15+

### 1. Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Configure environment variables (create a `.env` file in `backend/` with your `DATABASE_URL` and JWT secret), then run database migrations and start the API server:
```bash
alembic upgrade head
uvicorn app.main:app --reload
```
API documentation will be available at `http://localhost:8000/docs`.

### 2. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
The web application will run at `http://localhost:5173`.
