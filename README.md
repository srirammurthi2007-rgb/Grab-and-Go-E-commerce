# GRAB AND GO — Premium Men's Fashion E-Commerce Platform

Full-stack Men's Fashion E-Commerce platform inspired by Myntra and Flipkart, built with **React + Vite + Tailwind CSS** (Frontend), **Java + Spring Boot + Spring Security + JWT** (Backend), and **MySQL** (Database).

## Architecture & Folders
- `frontend/` — React 18, Vite 6, Tailwind CSS 4, React Router DOM, Axios, Lucide React
- `backend/` — Spring Boot 3.4.3, Spring Security, Spring Data JPA, Hibernate, JJWT, MySQL Connector
- `database/` — Normalized 21-table MySQL schema (`schema.sql`) and seed data (`sample_data.sql`)
- `docs/` — [API Documentation](docs/API_DOCUMENTATION.md), [Database Design](docs/DATABASE_DESIGN.md), [Development Guide](docs/DEVELOPMENT_GUIDE.md)

## Quick Start (Windows 11, Independent Frontend & Backend)

### 1. Backend (Spring Boot + MySQL)
```powershell
cd backend
# Set DB_PASSWORD, JWT_SECRET, APP_ADMIN_EMAIL, APP_ADMIN_PASSWORD in environment
.\mvnw.cmd spring-boot:run
```

### 2. Frontend (React + Vite)
```powershell
cd frontend
npm install
npm run dev
```

## Security & Integrity Highlights
- Stateless JWT authentication with BCrypt password hashing and `CUSTOMER` / `ADMIN` role enforcement.
- All prices, discounts, delivery charges, and stock deductions are calculated and validated on the backend.
- Order items and shipping addresses are stored as immutable snapshots at purchase time.
- Cash on Delivery (COD) checkout with Admin payment confirmation (`Pending` -> `Paid`) and full order status tracking.
