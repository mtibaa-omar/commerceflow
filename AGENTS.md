# AGENTS.md

## Project Overview

Hanouty is a COD-first social commerce SaaS platform for Tunisian sellers.

The platform helps sellers create mini-stores, receive cash-on-delivery orders, manage products and customers, prepare delivery documents, export orders for delivery companies, and track customer risk.

This is a serious portfolio/startup-style project, not a simple CRUD app.

---

## Main Product Concept

Hanouty focuses on the real Tunisian social commerce workflow:

```txt
Social media traffic
→ Product page
→ Fast COD checkout
→ Order confirmation
→ Delivery preparation
→ PDF / Excel export
→ Delivery tracking
→ Customer history and risk tracking
```

COD means Cash on Delivery.

The first MVP goal is:

```txt
A seller can create a store, add products, receive COD orders, manage order statuses, download delivery PDFs, export orders, and view basic customer risk.
```

---

## Tech Stack

Use this stack unless the user explicitly asks to change it:

- Monorepo: pnpm workspaces + Turborepo
- Language: TypeScript
- Admin dashboard: Next.js + React + Tailwind CSS + shadcn/ui
- Storefront: Next.js + React + Tailwind CSS
- Marketing website: Next.js + React + Tailwind CSS
- Backend API: NestJS
- Database: PostgreSQL
- ORM: Prisma
- Validation: Zod
- Forms: React Hook Form
- Client data fetching: TanStack Query
- File storage: Cloudinary first, S3/R2 later
- PDF generation: server-side PDF generation
- Excel/CSV export: ExcelJS or CSV writer
- Cache and queues later: Redis + BullMQ
- Email: Brevo or Resend
- DNS/custom domains later: Cloudflare
- Deployment MVP: Vercel + Railway/Render/Fly.io + Neon/Supabase PostgreSQL

---

## Repository Structure

This repository is a monorepo.

```txt
hanouty/
├── apps/
│   ├── admin/
│   ├── storefront/
│   ├── api/
│   └── marketing/
│
├── packages/
│   ├── db/
│   ├── ui/
│   ├── types/
│   ├── utils/
│   ├── validators/
│   ├── emails/
│   └── config/
│
├── package.json
├── pnpm-workspace.yaml
├── turbo.json
└── AGENTS.md
```

---

## Apps

### `apps/admin`

Seller dashboard.

Used by store owners and staff.

Main responsibilities:

- Authentication UI
- Store management
- Product management
- Order management
- Order status updates
- Delivery PDF download
- Excel/CSV export
- Customer management
- Customer risk display
- Theme settings
- Domain settings later
- Analytics later

Use TanStack Query for dashboard data.

---

### `apps/storefront`

Public mini-store website.

Used by customers.

Main responsibilities:

- Store homepage
- Product listing
- Product details
- Fast COD checkout form
- WhatsApp order/contact actions
- Thank-you page
- Order tracking later
- Domain-based store resolution later

Use Server Components when possible for public/SEO pages.

Use Client Components only for interactive forms and UI behavior.

---

### `apps/api`

NestJS backend API.

Main responsibilities:

- Authentication
- Users
- Stores
- Products
- Categories
- Orders
- Customers
- Customer risk calculation
- Delivery workflow
- Shipments
- PDF generation
- Excel/CSV export
- Uploads
- Domains
- Themes
- Notifications

Keep business logic inside services, not controllers.

---

### `apps/marketing`

Main Hanouty website.

Used to explain and sell the product.

Main pages/sections:

- Hero
- Problem
- Solution
- Features
- How it works
- Stores powered by Hanouty
- Pricing
- FAQ
- CTA
- Contact

This is the official website of Hanouty, not a seller store.

---

## Packages

### `packages/db`

Shared database layer.

Contains:

- Prisma schema
- Prisma client
- migrations
- seed file

Use this package for database access.

Import Prisma from:

```ts
import { prisma } from "@repo/db";
```

Do not create random `PrismaClient` instances across the codebase.

---

### `packages/ui`

Shared reusable UI components.

Examples:

- Button
- Input
- Select
- Modal
- Card
- Badge
- Table
- EmptyState
- LoadingState

Mainly used by admin and marketing.

The storefront may use some shared components, but it should remain theme-friendly.

---

### `packages/types`

Shared TypeScript types.

Examples:

```ts
export type OrderStatus =
  | "pending"
  | "needs_confirmation"
  | "confirmed"
  | "ready_to_ship"
  | "sent_to_delivery"
  | "in_delivery"
  | "delivered"
  | "returned"
  | "cancelled";

export type CustomerRiskLevel = "low" | "medium" | "high";

export type StoreStatus = "active" | "pending" | "blocked";
```

Use shared types to avoid frontend/backend mismatch.

---

### `packages/validators`

Shared Zod schemas.

Use for validation shared between frontend and backend.

Examples:

- `createStoreSchema`
- `createProductSchema`
- `checkoutSchema`
- `updateOrderStatusSchema`
- `domainSchema`

---

### `packages/utils`

Shared helper functions.

Examples:

- `slugify`
- `formatPrice`
- `formatPhoneNumber`
- `generateOrderNumber`
- `parseDomain`
- `calculateCustomerRisk`

---

### `packages/emails`

Email and message templates.

Examples:

- order confirmation
- password reset
- delivery update
- store created

---

### `packages/config`

Shared configuration.

Examples:

- TypeScript config
- ESLint config
- Prettier config
- Tailwind config

---

## Package Manager Rules

Use pnpm only.

Do not use:

```bash
npm install
yarn install
```

Install dependencies from the repository root.

Correct:

```bash
pnpm install
```

Add dependency to a specific app/package:

```bash
pnpm --filter admin add axios
pnpm --filter api add bcrypt
pnpm --filter @repo/validators add zod
```

Add dev dependency:

```bash
pnpm --filter admin add -D vitest
```

Add a local workspace package:

```bash
pnpm --filter api add @repo/db@workspace:*
pnpm --filter admin add @repo/types@workspace:*
pnpm --filter admin add @repo/validators@workspace:*
```

---

## Common Commands

Run all apps:

```bash
pnpm dev
```

Run one app:

```bash
pnpm --filter admin dev
pnpm --filter storefront dev
pnpm --filter marketing dev
pnpm --filter api dev
```

Build all apps/packages:

```bash
pnpm build
```

Type check:

```bash
pnpm typecheck
```

Lint:

```bash
pnpm lint
```

Generate Prisma client:

```bash
pnpm db:generate
```

Run migrations:

```bash
pnpm db:migrate
```

Seed database:

```bash
pnpm db:seed
```

Open Prisma Studio:

```bash
pnpm db:studio
```

---

## Development Ports

Use these ports:

```txt
admin:      http://localhost:3000
storefront: http://localhost:3001
marketing:  http://localhost:3002
api:        http://localhost:4000
```

The NestJS API must not run on port 3000 because that is used by admin.

---

## Environment Variables

Use `.env.example` as the source of truth.

Expected variables:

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

Never commit `.env`.

---

## Coding Rules

- Use TypeScript everywhere.
- Prefer strict typing.
- Avoid `any` unless there is a strong reason.
- Keep files small and focused.
- Use clear names.
- Do not put business logic inside UI components.
- Do not put business logic directly inside NestJS controllers.
- Put backend business logic in services.
- Put reusable frontend logic in hooks or services.
- Use DTOs and validation for API inputs.
- Use Zod schemas from `@repo/validators` when possible.
- Use shared types from `@repo/types`.
- Use utilities from `@repo/utils`.
- Use Prisma through `@repo/db`.

---

## Next.js Rules

### Admin

The admin dashboard is interactive.

Use Client Components for:

- tables
- filters
- search
- forms
- modals
- status updates
- PDF/export actions

Use TanStack Query for:

- fetching dashboard data
- mutations
- cache invalidation
- pagination
- filters
- background refetching

---

### Storefront

The storefront is public and SEO-focused.

Prefer Server Components for:

- store homepage
- product listing
- product details
- category pages

Use Client Components for:

- COD checkout form
- WhatsApp buttons
- interactive quantity selectors
- client-side validation

---

## Backend Rules

Use NestJS modules.

Expected modules:

```txt
auth
users
stores
products
categories
orders
customers
customer-risk
delivery
shipments
pdf
exports
uploads
domains
themes
notifications
analytics
```

Controllers should:

- receive requests
- validate input
- call services
- return responses

Services should:

- contain business logic
- call Prisma/database
- calculate risk
- generate order numbers
- update statuses
- prepare exports

---

## Database Rules

Use PostgreSQL with Prisma.

Most store-related tables must include `storeId`.

Important multi-tenancy rule:

```txt
Always filter store-owned data by storeId.
```

Good:

```ts
await prisma.product.findMany({
  where: {
    storeId: currentStore.id,
  },
});
```

Bad:

```ts
await prisma.product.findMany();
```

Never allow one store owner to access another store's data.

---

## Order Workflow

Use these order statuses:

```txt
pending
needs_confirmation
confirmed
ready_to_ship
sent_to_delivery
in_delivery
delivered
returned
cancelled
```

Main flow:

```txt
pending
→ needs_confirmation
→ confirmed
→ ready_to_ship
→ sent_to_delivery
→ in_delivery
→ delivered
```

Alternative paths:

```txt
pending → cancelled
needs_confirmation → cancelled
in_delivery → returned
```

---

## Customer Risk Rules

Customer risk is a unique feature of Hanouty.

It should be based mainly on the customer phone number and order history.

Track:

- total orders
- delivered orders
- returned orders
- cancelled orders
- last order date
- seller notes

Risk levels:

```txt
low
medium
high
```

Simple first scoring logic:

```txt
Start score: 0
+2 for each returned order
+1 for each cancelled order
-1 for each delivered order

0-2   => low
3-5   => medium
6+    => high
```

Store a snapshot of the risk on each order so the seller can see what the risk was when the order was created.

---

## PDF and Export Rules

Hanouty should support:

- delivery PDF download
- Excel export
- CSV export

Delivery PDF should include:

- order number
- store name
- store phone
- customer name
- customer phone
- customer city
- customer address
- product names
- quantities
- total
- delivery fee
- COD amount
- notes
- risk level

Exports should include:

- order number
- customer name
- phone
- city
- address
- product summary
- COD amount
- delivery fee
- notes
- risk level

For MVP, PDF/export can be generated directly.

Later, large exports can be moved to BullMQ background jobs.

---

## Redis and Queue Rules

Redis is optional for the first prototype but planned for production.

Use Redis for:

- cache
- rate limiting
- temporary checkout data
- domain verification cache
- store cache invalidation

Use BullMQ later for:

- PDF generation
- Excel/CSV exports
- email sending
- delivery tracking sync
- payment webhook processing
- customer risk recalculation

Do not add Redis/BullMQ too early unless needed.

---

## Testing Rules

When tests are added, prioritize:

- auth tests
- store ownership tests
- product CRUD tests
- checkout tests
- order status tests
- customer risk tests
- export/PDF tests

Critical security test:

```txt
A store owner must never access another store's products, orders, customers, or exports.
```

---

## Git Rules

Use clear commit messages.

Examples:

```txt
chore: initialize monorepo
feat: add store creation
feat: add product management
feat: add COD checkout
feat: add order status workflow
feat: add customer risk calculation
fix: prevent cross-store product access
```

Do not commit:

```txt
node_modules
.env
.next
dist
build
```

Commit:

```txt
package.json
pnpm-lock.yaml
pnpm-workspace.yaml
turbo.json
README.md
AGENTS.md
source code
Prisma schema
migrations
```

---

## Implementation Priority

Build in this order:

```txt
1. Monorepo setup
2. Database schema
3. Auth backend
4. Register/login UI
5. Store creation
6. Product CRUD
7. Public storefront by slug/domain
8. COD checkout
9. Orders dashboard
10. Order status update
11. Customer history
12. Customer risk calculation
13. Delivery PDF download
14. Excel/CSV export
15. Marketing website
16. Deployment
```

Do not start with:

```txt
online payments
AI
mobile app
theme marketplace
plugin system
complex delivery API
```

Those are later features.

---

## Documentation Rules

Keep the README clear and portfolio-friendly.

README should include:

- product idea
- problem
- solution
- features
- architecture diagram
- monorepo structure
- tech stack
- database overview
- setup commands
- roadmap
- screenshots later

Add extra technical diagrams to:

```txt
docs/diagrams.md
```

---

## When Unsure

If there is ambiguity, prefer:

- simple MVP-first implementation
- clean architecture
- strong TypeScript types
- reusable packages
- secure multi-tenancy
- clear naming
- avoiding overengineering too early
