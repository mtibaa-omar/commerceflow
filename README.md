# Hanouty

<p align="center">
  <strong>COD-first social commerce platform for Tunisian sellers</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Planning%20%26%20Early%20Development-blue" alt="Project Status" />
  <img src="https://img.shields.io/badge/Type-Multi--Tenant%20SaaS-purple" alt="Project Type" />
  <img src="https://img.shields.io/badge/Language-TypeScript-3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Frontend-Next.js-black" alt="Next.js" />
  <img src="https://img.shields.io/badge/Backend-NestJS-E0234E" alt="NestJS" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/ORM-Prisma-2D3748" alt="Prisma" />
  <img src="https://img.shields.io/badge/Monorepo-pnpm%20%2B%20Turborepo-orange" alt="Monorepo" />
</p>

---

## Overview

**Hanouty** is a multi-tenant SaaS platform built for Tunisian sellers, small businesses, creators, and local brands.

It helps sellers create professional mini-stores, receive **cash-on-delivery (COD)** orders, detect risky orders before shipping, manage customers, prepare delivery documents, export orders for delivery companies, and organize the full social selling workflow from one dashboard.

> Hanouty is not just a classic e-commerce website builder.  
> It is a local-first commerce operating system designed around how Tunisian sellers actually sell online: Facebook, Instagram, TikTok, WhatsApp, and cash on delivery.

---

## Problem

Many local sellers manage their business manually through social media messages, spreadsheets, phone calls, and paper notes.

This creates problems such as:

- Orders scattered between Facebook, Instagram, TikTok, WhatsApp, and Messenger
- Manual customer and delivery management
- Difficult tracking of returns and cancelled orders
- Fake orders and unreachable customers
- Repeated returns from the same phone numbers or addresses
- Delivery costs wasted on suspicious or risky orders
- No professional dashboard for daily selling operations

---

## Solution

Hanouty turns informal social selling into a structured and safer commerce workflow:

```txt
Social media traffic
        ↓
Mini-store product page
        ↓
Fast COD checkout
        ↓
COD Risk Agent checks phone/address history
        ↓
Seller decision: confirm or reject order
        ↓
Delivery PDF / Excel export
        ↓
Delivery tracking
        ↓
Customer history update
```

After a customer places a COD order, Hanouty checks the customer’s phone number, address, and previous order history.

If the same phone number or address has many returned, cancelled, or suspicious orders, the system shows a warning before the seller confirms the order.

This helps sellers reduce fake orders, avoid unnecessary delivery costs, and make better decisions before shipping.

---

## Key Features

- Multi-tenant store creation
- Public storefront for each seller
- Product and category management
- Fast COD checkout form
- COD Risk Agent based on phone/address history
- Seller dashboard for orders and customers
- Order status workflow
- Delivery PDF generation
- Excel/CSV export for delivery companies
- Customer history and risk level
- WhatsApp-ready customer actions
- Custom domains later
- Redis/BullMQ background jobs later

---

## Architecture

```txt
Customers
Facebook / Instagram / TikTok / WhatsApp
        │
        ▼
apps/storefront
Public mini-store website
Next.js + Tailwind
        │
        ▼
apps/api
NestJS backend API
Auth, stores, products, orders, COD, risk agent, delivery, PDFs, exports
        │
        ▼
packages/db
PostgreSQL + Prisma
Multi-tenant data
        │
        ▼
Redis + BullMQ later
Cache, queues, background jobs
```

The seller dashboard communicates with the same backend:

```txt
apps/admin  ─────►  apps/api  ─────►  PostgreSQL
```

The marketing website is separate:

```txt
apps/marketing  →  hanouty.tn
```

---

## Monorepo Structure

```txt
hanouty/
├── apps/
│   ├── admin/        # Seller dashboard - Next.js
│   ├── storefront/   # Public stores - Next.js
│   ├── api/          # Backend API - NestJS
│   └── marketing/    # Main Hanouty website - Next.js
│
├── packages/
│   ├── db/           # Prisma schema, client, migrations
│   ├── ui/           # Shared UI components
│   ├── types/        # Shared TypeScript types
│   ├── utils/        # Shared helper functions
│   ├── validators/   # Shared Zod validation schemas
│   ├── emails/       # Email/message templates
│   └── config/       # Shared config files
│
├── docs/
│   ├── PROJECT.md
│   ├── DIAGRAMS.md
│   └── ROADMAP.md
│
├── package.json
├── pnpm-workspace.yaml
├── turbo.json
└── README.md
```

---

## Tech Stack

| Layer                | Technology                                     |
| -------------------- | ---------------------------------------------- |
| Language             | TypeScript                                     |
| Monorepo             | pnpm Workspaces + Turborepo                    |
| Admin Dashboard      | Next.js + React + Tailwind CSS + shadcn/ui     |
| Storefront           | Next.js + React + Tailwind CSS                 |
| Marketing Website    | Next.js + Tailwind CSS                         |
| Backend API          | NestJS                                         |
| Database             | PostgreSQL                                     |
| ORM                  | Prisma                                         |
| Validation           | Zod                                            |
| Forms                | React Hook Form                                |
| Client Data Fetching | TanStack Query                                 |
| File Storage         | Cloudinary first, S3/R2 later                  |
| PDF Generation       | Server-side PDF generation                     |
| Export System        | ExcelJS / CSV writer                           |
| Cache / Queue        | Redis + BullMQ later                           |
| Email                | Brevo / Resend                                 |
| Deployment           | Vercel + Railway/Render/Fly.io + Neon/Supabase |

---

## Core Workflow

```txt
pending
→ risk_review
→ needs_confirmation
→ confirmed
→ ready_to_ship
→ sent_to_delivery
→ in_delivery
→ delivered
```

Alternative paths:

```txt
risk_review → rejected
needs_confirmation → cancelled
in_delivery → returned
```

---

## COD Risk Agent

Hanouty includes a COD Risk Agent to help sellers detect risky orders before confirming and shipping.

The system can analyze:

- Customer phone number
- Customer address
- Previous orders from the same phone
- Previous orders from the same address
- Returned orders
- Cancelled orders
- Delivered orders
- Seller notes

Risk levels:

```txt
low
medium
high
```

Example:

```txt
Phone: 22 123 456
Address: Sfax, Tunisia

Previous orders:
Delivered: 2
Returned: 3
Cancelled: 1

Risk level: High
```

The dashboard can show a warning before confirmation:

```txt
This phone number/address has several returned orders.
Confirm carefully before shipping.
```

This feature helps sellers avoid fake orders, reduce return costs, and protect their delivery workflow.

---

## Getting Started

### Prerequisites

```txt
Node.js
pnpm
PostgreSQL
Git
```

Optional:

```txt
Docker
Redis
Prisma Studio
DBeaver
Postman or Bruno
```

### Clone the repository

```bash
git clone https://github.com/mtibaa-omar/hanouty.git
cd hanouty
```

### Install dependencies

```bash
pnpm install
```

### Setup environment variables

```bash
cp .env.example .env
```

### Generate Prisma client

```bash
pnpm db:generate
```

### Run migrations

```bash
pnpm db:migrate
```

### Seed the database

```bash
pnpm db:seed
```

### Start development

```bash
pnpm dev
```

---

## Local Development URLs

```txt
Admin Dashboard: http://localhost:3000
Storefront:      http://localhost:3001
Marketing:       http://localhost:3002
API:             http://localhost:4000
```

---

## Environment Variables

```env
DATABASE_URL="postgresql://postgres:password@localhost:5432/hanouty"

JWT_ACCESS_SECRET="change-this-access-secret"
JWT_REFRESH_SECRET="change-this-refresh-secret"
JWT_ACCESS_EXPIRES_IN="15m"
JWT_REFRESH_EXPIRES_IN="7d"

REDIS_URL="redis://localhost:6379"

BREVO_API_KEY="your-brevo-api-key"
RESEND_API_KEY="your-resend-api-key"

CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"

NEXT_PUBLIC_API_URL="http://localhost:4000"
PLATFORM_DOMAIN="hanouty.tn"
```

---

## Project Status

Hanouty is currently in the planning and early development stage.

The first goal is:

```txt
A seller can create a store, add products, receive COD orders, review order risk, confirm or reject orders, manage statuses, download delivery PDFs, and export orders for delivery.
```

---

## Author

Built by Omar Mtibaa.

GitHub: https://github.com/mtibaa-omar
