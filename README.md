<div align="center">
  <h1>💰 Expense Tracker</h1>
  <p><b>A personal finance app I built for myself, and use every day.</b></p>

  <img alt="Java" src="https://img.shields.io/badge/Java-21-orange">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-3.5-6DB33F">
  <img alt="Spring Modulith" src="https://img.shields.io/badge/Spring-Modulith-6DB33F">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-black">
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-16-336791">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Compose-2496ED">
  <img alt="Status" src="https://img.shields.io/badge/Status-Live_in_production-d4af37">
</div>
<br>

I wanted a simple way to know where my money goes, so I built my own expense tracker. It runs in production on a cloud server and I use it daily to log expenses, track budgets and debts, and check monthly reports.

The goal was a **30-second flow to log an expense from the phone**, and **2 minutes to understand where I'm overspending** on desktop.

<!-- Add 2–3 screenshots here, e.g.:
<p align="center">
  <img src="docs/screenshots/dashboard.png" width="70%">
  <img src="docs/screenshots/mobile-add-expense.png" width="22%">
</p>
-->

---

## ✨ Features

- **Expenses & incomes** by category, with file attachments (receipts) stored in Cloudflare R2
- **Wallets & cards** with multi-currency support and transfers between them
- **Budgets** per category to keep spending under control
- **Recurring expenses** generated automatically by a scheduler
- **Debts** (what I owe and what others owe me) with partial payments
- **Piggy banks** for savings goals
- **Reports** by period and category, daily totals, and **Excel export**
- Dark, mobile-first UI designed around the numbers (see [`DESIGN.md`](DESIGN.md))

## 🏗️ Architecture

```
Next.js (React 19)  ──►  Spring Boot REST API  ──►  PostgreSQL
                              │
                              └──►  Cloudflare R2 (attachments)
```

The backend is a **modular monolith** built with **Spring Modulith**: each business area (`expense`, `income`, `wallet`, `budget`, `debt`, `recurring`, `savings`, `transfer`, `report`, `auth`) is an independent module with its own internal API, and a `ModularityTests` suite verifies that modules don't break each other's boundaries. This keeps the code organized like microservices without the operational cost.

**Engineering details I cared about:**
- 🔐 JWT authentication with Spring Security and rate limiting
- 🔁 **Idempotency keys** so a double tap on mobile never creates a duplicate expense
- 💵 Exact money precision, soft delete and audit fields (`created_at` / `updated_at`)
- 🗄️ 18 versioned SQL migrations to evolve the schema safely
- 📎 File type validation with Apache Tika before uploading attachments
- 🧪 Tests for services, controllers, mappers, the scheduler and module boundaries
- 🛡️ OWASP dependency check in the build

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Java 21, Spring Boot 3.5, Spring Modulith, Spring Security, JPA, MapStruct, JJWT, Apache POI, AWS S3 SDK (R2) |
| **Frontend** | Next.js 16, React 19, TypeScript, TanStack Query, Zustand, Radix UI, Tailwind CSS, Recharts, Framer Motion |
| **Database** | PostgreSQL 16 |
| **DevOps** | Docker, Docker Compose, Oracle Cloud (ARM instance) |

> The first version of the frontend was built in **Angular 17** (`/frontend`). I later rebuilt it in **Next.js** (`/frontend-next`) to improve the mobile experience; the Angular app is kept for reference.

## 🚀 Run it locally

**Requirements:** Docker and Docker Compose.

```bash
git clone https://github.com/Mad-CaTs/expense-tracker.git
cd expense-tracker
cp .env.example .env      # set JWT_SECRET (openssl rand -hex 64) and your R2 keys
docker compose up --build
```

| Service | URL |
|---|---|
| Next.js frontend | http://localhost:3000 |
| Angular frontend (legacy) | http://localhost:4200 |
| Backend API | http://localhost:8080 |

## 🗺️ Roadmap

- [ ] CI pipeline with GitHub Actions (build + tests)
- [ ] Frontend tests
- [ ] Public demo with sample data

---

<div align="center">
  Built by <a href="https://www.linkedin.com/in/markus-perez/">Markus Pérez</a> · Full Stack Developer
</div>
