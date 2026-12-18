# 🚀 SmartDeliver — Multi-Vendor Delivery Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-green.svg)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-blue.svg)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-5.x-lightgrey.svg)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-3ECF8E.svg?logo=supabase&logoColor=white)](https://supabase.com/)
[![Prisma](https://img.shields.io/badge/Prisma-6.x-2D3748.svg)](https://www.prisma.io/)
[![Redis](https://img.shields.io/badge/Redis-Upstash-DC382D.svg)](https://upstash.com/)
[![Socket.io](https://img.shields.io/badge/Socket.io-4.8-010101.svg)](https://socket.io/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.x-38B2AC.svg)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED.svg)](https://www.docker.com/)

> **A full-stack, cloud-ready multi-vendor delivery platform built as a clean modular monolith.**  
> Tailored for Addis Ababa's on-demand delivery ecosystem, **SmartDeliver** unifies multi-vendor storefronts, customer ordering, Chapa payment & escrow protection, live GPS courier tracking, order-aware Gemini AI customer support, bilingual English/Amharic UI, and dedicated Customer, Vendor, Rider, and Admin portals.

---

## 📑 Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. System Architecture](#2-system-architecture)
- [3. Core Functional Capabilities](#3-core-functional-capabilities)
  - [3.1 Customer Experience](#31-customer-experience)
  - [3.2 Vendor Operations](#32-vendor-operations)
  - [3.3 Rider Logistics & Live Telemetry](#33-rider-logistics--live-telemetry)
  - [3.4 Payments & Escrow Protection (Chapa)](#34-payments--escrow-protection-chapa)
  - [3.5 Admin Oversight & Auditability](#35-admin-oversight--auditability)
- [4. Technology Stack](#4-technology-stack)
- [5. Backend Module Reference](#5-backend-module-reference)
- [6. Security Model, Authentication & RBAC](#6-security-model-authentication--rbac)
- [7. Data Architecture & Schema](#7-data-architecture--schema)
- [8. Real-Time Communication (Socket.io)](#8-real-time-communication-socketio)
- [9. AI Support Engine (Gemini 2.0 Flash)](#9-ai-support-engine-gemini-20-flash)
- [10. Order, Payment & Delivery Lifecycle](#10-order-payment--delivery-lifecycle)
- [11. Caching, Rate Limiting & Background Workers](#11-caching-rate-limiting--background-workers)
- [12. Frontend Application Architecture](#12-frontend-application-architecture)
- [13. Complete REST API Reference](#13-complete-rest-api-reference)
- [14. Getting Started & Deployment](#14-getting-started--deployment)
  - [Prerequisites](#prerequisites)
  - [Option A: Docker Compose (Recommended)](#option-a-docker-compose-recommended)
  - [Option B: Manual Local Setup](#option-b-manual-local-setup)
  - [Database Seeding & Admin Setup](#database-seeding--admin-setup)
  - [Production Deployment Matrix](#production-deployment-matrix)
- [15. Environment Configuration Reference](#15-environment-configuration-reference)
- [16. Health Checks & Observability](#16-health-checks--observability)
- [17. Project Structure](#17-project-structure)
- [18. Documentation & Links](#18-documentation--links)

---

## 1. Project Overview

**SmartDeliver** replaces fragmented manual delivery coordination with a single deterministic platform that enforces business rules across the entire order lifecycle:

- **Deterministic Order State Machine:** `PENDING` ➔ `PAID` ➔ `PREPARING` ➔ `READY_FOR_PICKUP` ➔ `EN_ROUTE` ➔ `DELIVERED` (or `CANCELLED`).
- **Escrow-Protected Chapa Payments:** Payments are initialized and verified via Chapa (`ETB` currency, with automatic sandbox simulation fallback when test keys are not configured). Funds are held in escrow (`isEscrowHeld = true`) and released atomically only when the courier marks the order `DELIVERED`.
- **Real-Time Push Tracking:** Sub-second status transitions and live courier GPS coordinates pushed over Socket.io rooms (`order:{orderId}` / `order_{orderId}` and `vendor_{vendorId}`).
- **Order-Aware AI Support:** Built-in support assistant powered by **Google Gemini 2.0 Flash** (`gemini-2.0-flash`) with live active-order context injection, token usage metering, and a deterministic circuit-breaker fallback.
- **Bilingual Localization:** Instant English (`en`) and Amharic (`am` / አማርኛ) UI switching via `LanguageContext`.
- **Dual-Layer Audit Trails:** Separate `auth_audit_logs` and `admin_audit_logs` tables for security and administrative accountability.

### Platform Roles

| Role | Target User | Primary Capabilities |
| :--- | :--- | :--- |
| **`CUSTOMER`** | Shopper / End-User | Browse vendors/products, manage cart, pay via Chapa, track live deliveries, save addresses & payment methods, earn/redeem loyalty points, submit reviews & tickets, chat with AI support. |
| **`VENDOR`** | Merchant / Restaurant | Auto-provisioned storefront on registration, manage product catalog & availability toggles, process incoming orders (`PAID` ➔ `PREPARING` ➔ `READY_FOR_PICKUP`), view revenue & payout dashboard. |
| **`RIDER`** | Delivery Courier | View unassigned delivery pool, atomically claim orders, stream live GPS coordinates (`lat`, `lng`), advance delivery state (`ASSIGNED` ➔ `PICKED_UP` ➔ `DELIVERED`). |
| **`ADMIN`** | Operations Manager | Platform-wide KPIs, user status management (activate/deactivate), audit log inspection, AI token usage monitoring, and access to all role portals. |
| **`DISPATCHER` / `SUPPORT`** | Operations Staff | Defined in the Prisma `Role` enum for future dispatch and support-tier expansion. |

---

## 2. System Architecture

SmartDeliver is built as a **Modular Monolith**: a single Express 5 backend (`backend/src/app.js`) organized into decoupled domain modules (`auth`, `vendors`, `orders`, `payments`, `deliveries`, `customer`, `ai`, `admin`), paired with a React 19 SPA (`frontend/`).

```mermaid
flowchart TB
    subgraph ClientLayer ["Client Layer"]
        SPA["React 19 SPA (Vite 8 + Tailwind CSS v4 + React Router 7)"]
    end

    subgraph Gateway ["Transport & Real-Time Gateway"]
        HTTPS["HTTPS REST API (/api/v1/*)"]
        WS["WebSocket Gateway (Socket.io 4.8)"]
    end

    subgraph BackendCore ["Modular Monolith (Express 5 / Node.js)"]
        AuthMod["auth"]
        VendorMod["vendors"]
        OrderMod["orders"]
        PayMod["payments"]
        DelivMod["deliveries"]
        CustMod["customer"]
        AIMod["ai"]
        AdminMod["admin"]
    end

    subgraph DataInfra ["Data, Cache & Queue Infrastructure"]
        Postgres[("PostgreSQL (Supabase)\nPrisma ORM + Raw SQL")]
        RedisCache[("Redis (Upstash / Local)\nCache + Rate Limiting")]
        BullMQ["BullMQ Workers\n(email & payout queues)"]
    end

    subgraph External ["External Services"]
        Chapa["Chapa Payment API"]
        Gemini["Google Gemini 2.0 Flash"]
        Cloudinary["Cloudinary CDN"]
        SMTP["SMTP / Nodemailer"]
    end

    SPA -->|Axios + JWT Bearer| HTTPS
    SPA <-->|order:* & vendor_* rooms| WS

    HTTPS --> BackendCore
    WS <--> BackendCore

    BackendCore -->|ACID Transactions| Postgres
    BackendCore -->|cacheGet / cacheSet / rl:*| RedisCache
    BackendCore -->|Enqueue Jobs| BullMQ
    BullMQ <-->|Queue Backend| RedisCache

    PayMod <-->|Initialize & Verify| Chapa
    AIMod <-->|generateContent| Gemini
    VendorMod -->|Asset URLs| Cloudinary
    BullMQ -->|OTP & Reset Emails| SMTP
```

---

## 3. Core Functional Capabilities

### 3.1 Customer Experience
- **Storefront Discovery & Filtering:** Browse active vendors and products by category (`Restaurant`, `Grocery`, `Pharmacy`, etc.), search keywords, and view real-time availability.
- **Cart & Checkout:** Persistent cart (`CartContext`) with flat 50 ETB doorstep delivery calculation and delivery address/notes input.
- **Live Order Tracking:** Real-time `OrderTrackerModal` and `useOrderTracking` hook subscribing to Socket.io order rooms for status updates and rider GPS coordinates.
- **Customer Portal (`/customer`):**
  - **Saved Addresses:** Add, delete, and set default delivery addresses with coordinates (`lat`, `lng`).
  - **Payment Methods:** Manage saved payment method metadata (e.g., Telebirr, CBE Birr, Card).
  - **Loyalty & Rewards:** Automatic 250-point welcome balance, points redemption (`POST /customer/rewards/redeem`), and promotional offers (`GET /customer/offers`).
  - **Reviews & Support Tickets:** Rate vendors and drivers (`POST /customer/reviews`) and file order-linked support tickets (`POST /customer/tickets`).

### 3.2 Vendor Operations
- **Automatic Storefront Provisioning:** Registering with `role: 'VENDOR'` automatically creates a linked `Vendor` record with a unique slug in a single database transaction.
- **Catalog Management:** Create and update products (`POST /vendors/products`, `PATCH /vendors/products/:id`) and toggle real-time item availability (`PATCH /vendors/products/:id/toggle`), broadcasting `vendor:product:toggled`.
- **Order Fulfillment (`/vendor`):** View incoming store orders, monitor payment/escrow status, and transition orders through `PREPARING` and `READY_FOR_PICKUP`.

### 3.3 Rider Logistics & Live Telemetry
- **Delivery Pool & Claiming (`/rider`):** View available deliveries (`GET /deliveries/available`), active delivery (`GET /deliveries/active`), and completed history (`GET /deliveries/history`).
- **Courier Assignment:** Claim orders via `POST /deliveries/claim/:orderId`, setting initial coordinates (defaulting to Bole, Addis Ababa `9.0016, 38.7839`) and transitioning the order to `EN_ROUTE`.
- **Live GPS Streaming:** `useLiveLocation` hook + `POST /deliveries/:id/location` broadcasts `delivery:location_updated` events to tracking clients.
- **Atomic Delivery Completion & Escrow Release:** Marking a delivery `DELIVERED` via `PATCH /deliveries/:id/status` executes a Prisma `$transaction` that updates `Delivery`, transitions `Order` to `DELIVERED`, and releases payment escrow (`isEscrowHeld: false`, `releasedAt: now()`).

### 3.4 Payments & Escrow Protection (Chapa)
- **Chapa Checkout Integration:** Initializes ETB transactions via `https://api.chapa.co/v1/transaction/initialize` with automatic fallback to a simulated Chapa sandbox checkout URL if `CHAPA_SECRET_KEY` is missing or a placeholder.
- **Webhook Signature Verification:** `POST /payments/webhook` supports HMAC-SHA256 signature verification (`verifyWebhookSignature`).
- **Escrow Ledger & Payouts:** Payments start with `isEscrowHeld = true`. Upon delivery completion, escrow is released and vendor settlements are tracked via `payout_records` and the BullMQ `payout` worker.

### 3.5 Admin Oversight & Auditability
- **Admin Superpanel (`/admin` & `AdminSuperpanelModal`):**
  - Platform overview KPIs (`GET /admin/overview`).
  - User directory and account activation/deactivation (`GET /admin/users`, `PATCH /admin/users/:id/toggle-status`).
  - Unified audit log viewer (`GET /admin/audit-logs`) covering authentication events and administrative actions.
  - AI usage & token metering analytics (`GET /ai/usage`).
- **Development Convenience:** In `NODE_ENV=development`, `adminOrDev` middleware allows authenticated users to inspect `/api/v1/admin/*` routes; in production, strict `ADMIN` role enforcement applies.

---

## 4. Technology Stack

| Layer | Technology | Version / Details |
| :--- | :--- | :--- |
| **Frontend Framework** | React + Vite | `react ^19.2.8`, `vite ^8.3.0`, `react-router-dom ^7.18.4` |
| **Styling & Icons** | Tailwind CSS + Lucide | `tailwindcss ^4.3.3` (`@tailwindcss/vite`), `lucide-react ^1.48.0` |
| **HTTP & Realtime Client** | Axios + Socket.io Client | `axios ^1.20.0`, `socket.io-client ^4.8.3` |
| **Backend Runtime** | Node.js + Express | `express ^5.2.1`, `cors ^2.8.6`, `dotenv ^18.0.3` |
| **Database & ORM** | PostgreSQL + Prisma | `prisma ^6.19.3`, `@prisma/client ^6.19.3` (Supabase compatible) |
| **Cache & Queues** | Redis + ioredis + BullMQ | `ioredis ^6.0.0`, `bullmq ^6.3.8` (Upstash TLS or local Redis) |
| **Real-Time Server** | Socket.io | `socket.io ^4.8.3` |
| **Auth & Security** | JWT + bcryptjs | `jsonwebtoken ^9.0.3`, `bcryptjs ^3.0.3` |
| **Payments** | Chapa API | REST integration + HMAC-SHA256 webhook verification |
| **AI Support** | Google Gemini API | `gemini-2.0-flash` via REST `generateContent` |
| **Media & Uploads** | Cloudinary + Multer | `cloudinary ^2.11.0`, `multer ^2.4.0` |
| **Logging** | Pino | `pino ^10.3.1`, `pino-pretty ^13.1.3` |
| **Containers** | Docker & Docker Compose | `node:18-alpine`, `redis:7-alpine` |

---

## 5. Backend Module Reference

All backend domain modules live under `backend/src/modules/`:

```text
backend/src/
├── app.js                     # Express 5 + HTTP + Socket.io entrypoint & health probes
├── config/                    # Configuration helpers
├── jobs/
│   └── workers.js             # BullMQ queues & workers (email, payout)
├── lib/
│   ├── logger.js              # Pino structured logger
│   ├── prisma.js              # PrismaClient singleton
│   └── redis.js               # ioredis client + cacheGet/cacheSet/cacheDel helpers
├── middleware/
│   ├── auth.middleware.js     # authenticate, authorize(...roles), optionalAuth
│   └── rateLimiter.js         # Redis sliding-window limiters (auth, payment, ai, general)
└── modules/
    ├── auth/                  # Registration, login, profile, password change, deactivation
    ├── vendors/               # Storefront CRUD, product catalog, vendor dashboard & orders
    ├── orders/                # Order creation, customer order history, order cancellation
    ├── payments/              # Chapa initialization, verification, webhook handling
    ├── deliveries/            # Available/active/history, claim, status & GPS location updates
    ├── customer/              # Addresses, payment methods, reviews, tickets, loyalty & offers
    ├── ai/                    # Gemini 2.0 Flash contextual support chat & usage stats
    └── admin/                 # Platform overview, user management, audit logs
```

---

## 6. Security Model, Authentication & RBAC

### Authentication Flow
1. **Password Hashing:** Passwords are salted and hashed with `bcryptjs` (10 rounds).
2. **JWT Bearer Tokens:** `POST /api/v1/auth/login` and `/register` issue a signed JWT (`sub`, `id`, `email`, `role`) with a `7d` expiration (`JWT_SECRET`).
3. **Middleware Enforcement:**
   - `authenticate`: Verifies the `Authorization: Bearer <token>` header, fetches the user from PostgreSQL, and blocks deactivated accounts (`isActive: false`).
   - `authorize(...roles)`: Restricts endpoints to specific roles (`CUSTOMER`, `VENDOR`, `RIDER`, `ADMIN`).
   - `optionalAuth`: Attaches `req.user` when a valid token is present without blocking guest requests.
4. **Auth Audit Trail:** Account registrations, logins, failed attempts, and lockouts are recorded in `auth_audit_logs` with IP address and User-Agent metadata.

### Role-Based Access Control (RBAC) Matrix

| Capability / Route Group | `CUSTOMER` | `VENDOR` | `RIDER` | `ADMIN` |
| :--- | :---: | :---: | :---: | :---: |
| Browse public vendors & products (`/vendors`, `/vendors/:id/products`) | ✅ | ✅ | ✅ | ✅ |
| Customer profile, addresses, reviews, tickets, loyalty (`/customer/*`) | ✅ | ✅ | ✅ | ✅ |
| Create & view own orders, cancel pending orders (`/orders/*`) | ✅ | ✅ | ✅ | ✅ |
| Initialize & verify Chapa payments (`/payments/*`) | ✅ | ✅ | ✅ | ✅ |
| AI Support Chat (`/ai/chat`) | ✅ | ✅ | ✅ | ✅ |
| Create/manage storefront & products, update store order status (`/vendors/*`) | ❌ | ✅ | ❌ | ✅ |
| Claim deliveries, update GPS & delivery status (`/deliveries/*`) | ✅* | ✅* | ✅ | ✅ |
| Admin overview, user status toggles, audit logs (`/admin/*`) | ❌* | ❌* | ❌* | ✅ |
| AI token usage analytics (`/ai/usage`) | ❌ | ❌ | ❌ | ✅ |

*\*Note: In development (`NODE_ENV=development`), `/admin/*` permits any authenticated user via `adminOrDev`; in `delivery.controller.js`, non-`RIDER` callers claiming a delivery fall back to a seeded/default verified demo rider for end-to-end testing.*

---

## 7. Data Architecture & Schema

SmartDeliver uses **PostgreSQL** managed via **Prisma ORM** (`backend/prisma/schema.prisma`) plus dedicated customer engagement tables initialized via `backend/setup_customer_tables.js`.

### Prisma Models (`schema.prisma`)

```mermaid
erDiagram
    users ||--o| vendors : owns
    users ||--o{ orders : places
    users ||--o{ deliveries : fulfills
    users ||--o{ auth_audit_logs : generates
    users ||--o{ admin_audit_logs : executes
    users ||--o{ ai_requests : triggers
    vendors ||--o{ products : catalogs
    vendors ||--o{ orders : receives
    vendors ||--o{ payout_records : settles
    orders ||--|{ order_items : contains
    products ||--o{ order_items : ordered_in
    orders ||--o| payments : billed_via
    orders ||--o| deliveries : dispatched_via
    orders ||--o{ payout_records : triggers
```

| Model / Table | Purpose | Key Fields |
| :--- | :--- | :--- |
| `users` | Accounts, credentials, roles, verification & lockout state | `id`, `email` (UK), `role`, `isActive`, `isVerified`, `failedLoginAttempts`, `lockedUntil` |
| `auth_audit_logs` | Immutable authentication event log | `userId`, `email`, `event`, `ipAddress`, `userAgent` |
| `vendors` | Merchant storefronts | `userId` (UK), `name`, `slug` (UK), `category`, `logoUrl`, `bannerUrl`, `isActive` |
| `products` | Vendor catalog items | `vendorId`, `name`, `price` (`Decimal(10,2)`), `imageUrl`, `isAvailable` |
| `orders` | Order header, totals & status | `customerId`, `vendorId`, `status`, `subtotal`, `deliveryFee`, `totalAmount`, `deliveryAddress` |
| `order_items` | Line items per order | `orderId`, `productId`, `quantity`, `price` |
| `payments` | Chapa transaction & escrow state | `orderId` (UK), `txRef` (UK), `chapaReference`, `amount`, `currency` (`ETB`), `status`, `isEscrowHeld`, `releasedAt` |
| `deliveries` | Courier assignment & live GPS | `orderId` (UK), `riderId`, `status`, `currentLat`, `currentLng`, `pickedUpAt`, `deliveredAt` |
| `payout_records` | Vendor settlement ledger | `orderId`, `vendorId`, `amount`, `status`, `processedAt` |
| `ai_requests` | AI support chat history & token metering | `userId`, `orderId`, `message`, `response`, `tokensUsed` |
| `admin_audit_logs` | Administrative action trail | `adminId`, `action`, `targetResource`, `targetId`, `reason` |

### Additional Customer Tables (`setup_customer_tables.js`)
The `customer` module queries five additional PostgreSQL tables via Prisma raw SQL:
- `customer_addresses` — Saved delivery addresses with `label`, `address`, `lat`, `lng`, `is_default`.
- `customer_payment_methods` — Saved payment methods (`type`, `provider`, `expiry`, `is_default`).
- `customer_reviews` — Per-order `vendor_rating`, `driver_rating`, and `comment`.
- `customer_loyalty` — Per-user loyalty `points` balance (initialized at `250`).
- `support_tickets` — Customer support tickets linked to `order_id` with `topic`, `details`, and `status`.

---

## 8. Real-Time Communication (Socket.io)

Socket.io (`backend/src/app.js` & `frontend/src/lib/socket.js`) provides real-time push updates over WebSockets with automatic polling fallback.

### Rooms
- `join:order` (Client ➔ Server): Joins both `order:{orderId}` and `order_{orderId}` rooms for order-scoped tracking.
- `vendor_{vendorId}`: Vendor-scoped room for incoming orders, payments, cancellations, and catalog toggles.

### Emitted Events

| Event Name | Room(s) | Trigger |
| :--- | :--- | :--- |
| `order:created` | `order:{id}`, `vendor_{vendorId}` | Customer places a new order |
| `order:paid` / `vendor:order:paid` | `order:{id}`, `vendor_{vendorId}` | Chapa payment verified & escrow locked |
| `order:status_changed` | `order:{id}` | Vendor updates status (`PREPARING`, `READY_FOR_PICKUP`, etc.) |
| `order:cancelled` | `order:{id}`, `vendor_{vendorId}` | Customer cancels an order |
| `delivery:status_changed` | `order:{id}` | Rider claims order (`ASSIGNED`), picks up (`PICKED_UP`), or delivers (`DELIVERED`) |
| `delivery:location_updated` | `order:{id}` | Rider streams new `lat` / `lng` coordinates |
| `vendor:product:toggled` | `vendor_{vendorId}` | Vendor toggles product availability |

---

## 9. AI Support Engine (Gemini 2.0 Flash)

The AI Support module (`backend/src/modules/ai/ai.controller.js`) powers the `AiSupportDrawer` in the frontend:

1. **Live Order Context Injection:** When a user sends a message to `POST /api/v1/ai/chat`, the backend loads either the specified `orderId` or the user's most recent active order (including vendor info, line items, totals, payment/escrow status, and rider/delivery telemetry) and injects it into the system prompt.
2. **LLM Integration:** Calls Google's `gemini-2.0-flash` model via the Generative Language REST API (`GEMINI_API_KEY`) with `maxOutputTokens: 512` and `temperature: 0.7`.
3. **Circuit-Breaker Fallback:** If `GEMINI_API_KEY` is not set or the upstream API fails, `getFallbackResponse()` returns deterministic, order-aware answers for status, payment/escrow, and cancellation queries.
4. **Usage Metering & Rate Limiting:** Every interaction is logged in `ai_requests` with `tokensUsed` (`promptTokenCount + candidatesTokenCount`), protected by `aiLimiter` (10 requests/minute), and inspectable by admins via `GET /api/v1/ai/usage`.

---

## 10. Order, Payment & Delivery Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING : Customer creates order (POST /orders)
    PENDING --> CANCELLED : Customer cancels (PATCH /orders/:id/cancel)
    PENDING --> PAID : Chapa verified (POST /payments/verify/:txRef or webhook)

    PAID --> PREPARING : Vendor accepts (PATCH /vendors/orders/:id/status)
    PREPARING --> READY_FOR_PICKUP : Vendor marks ready

    READY_FOR_PICKUP --> EN_ROUTE : Rider claims (POST /deliveries/claim/:orderId)
    EN_ROUTE --> EN_ROUTE : Rider updates GPS (POST /deliveries/:id/location)
    EN_ROUTE --> DELIVERED : Rider delivers (PATCH /deliveries/:id/status)\nEscrow released atomically

    DELIVERED --> [*]
    CANCELLED --> [*]
```

---

## 11. Caching, Rate Limiting & Background Workers

### Redis Caching (`backend/src/lib/redis.js`)
- Supports both standard `redis://` and Upstash TLS `rediss://` URLs.
- Provides `cacheGet`, `cacheSet` (default 60s TTL), `cacheDel`, and `cacheInvalidatePattern`.
- Gracefully degrades to a no-op if `REDIS_URL` is not configured.

### Sliding-Window Rate Limiting (`backend/src/middleware/rateLimiter.js`)
Backed by Redis counters (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` headers; fails open if Redis is unavailable):

| Limiter | Applied Route | Limit |
| :--- | :--- | :--- |
| `authLimiter` | `/api/v1/auth/*` | 15 requests / 15 minutes |
| `paymentLimiter` | `/api/v1/payments/*` | 10 requests / 1 minute |
| `aiLimiter` | `/api/v1/ai/chat` | 10 requests / 1 minute |
| `generalLimiter` | Reusable general throttle | 60 requests / 1 minute |

### BullMQ Background Workers (`backend/src/jobs/workers.js`)
- **`email` Queue:** Processes `OTP` and `PASSWORD_RESET` emails via Nodemailer SMTP (concurrency `3`, max `10/min`), or logs simulated previews in development when SMTP is unconfigured.
- **`payout` Queue:** Processes `process-payout` jobs (concurrency `2`, up to `5` attempts with exponential backoff starting at `2000ms`), recording completed vendor settlements in `payout_records`.

---

## 12. Frontend Application Architecture

Built with **React 19**, **Vite 8**, **Tailwind CSS v4**, and **React Router 7** (`frontend/src/`):

- **Routing & Role Guards (`App.jsx`, `routes/RequireRole.jsx`, `routes/RoleLayout.jsx`):**
  - `/` renders the public marketplace landing page (`Dashboard`), or auto-redirects authenticated users to `/customer`, `/vendor`, `/rider`, or `/admin`.
  - Role-protected dashboards: `CustomerDashboard`, `VendorDashboard`, `RiderDashboard`, `AdminDashboard`.
- **Global Contexts (`context/`):**
  - `AuthContext.jsx` — JWT & user session state (`smartdeliver_token`, `smartdeliver_user`), auth modal triggers.
  - `CartContext.jsx` — Shopping cart items, quantities, vendor scoping, totals.
  - `SocketContext.jsx` — Shared Socket.io connection lifecycle.
  - `LanguageContext.jsx` — English (`en`) / Amharic (`am`) translation toggle.
- **Custom Hooks (`hooks/`):**
  - `useOrderTracking.js` — Joins order socket rooms and tracks live status & location updates.
  - `useLiveLocation.js` — Browser geolocation / coordinate streaming for riders.
- **Key Components (`components/`):**
  - `Storefront.jsx`, `CategoryTabs.jsx`, `VendorCard.jsx`, `ProductCard.jsx`, `VendorMenuModal.jsx`
  - `CartDrawer.jsx`, `OrderSuccessModal.jsx`, `ChapaPaymentModal.jsx`, `OrderTrackerModal.jsx`
  - `AuthModal.jsx`, `Navbar.jsx`, `RoleNavbar.jsx`, `AiSupportDrawer.jsx`
  - `VendorDashboardModal.jsx`, `AdminSuperpanelModal.jsx`

---

## 13. Complete REST API Reference

Base URL: `/api/v1` (all protected routes require `Authorization: Bearer <token>`).

### Health & Metadata
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1` | Public | API welcome & version metadata |
| `GET` | `/health` or `/api/v1/health` | Public | Server & Socket.io liveness status |
| `GET` | `/health/db` or `/api/v1/health/db` | Public | PostgreSQL connectivity check |
| `GET` | `/health/live` or `/api/v1/health/live` | Public | Container liveness probe |
| `GET` | `/health/ready` or `/api/v1/health/ready` | Public | Readiness probe (PostgreSQL + Redis) |

### Authentication (`/api/v1/auth`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/register` | Public | Register user (`CUSTOMER`, `VENDOR`, `RIDER`); auto-creates vendor if `VENDOR` |
| `POST` | `/auth/login` | Public | Authenticate user and return 7-day JWT + user profile |
| `GET` | `/auth/me` | Authenticated | Get current authenticated user profile |
| `PUT` | `/auth/profile` | Authenticated | Update user name/phone |
| `POST` | `/auth/change-password` | Authenticated | Change account password |
| `POST` | `/auth/deactivate` | Authenticated | Deactivate user account |

### Vendors & Products (`/api/v1/vendors`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/vendors` | Public | List active vendor storefronts |
| `GET` | `/vendors/:id` | Public | Get vendor details by ID |
| `GET` | `/vendors/:id/products` | Public | List products for a vendor |
| `POST` | `/vendors` | `VENDOR`, `ADMIN` | Create vendor storefront |
| `GET` | `/vendors/me/dashboard` | `VENDOR`, `ADMIN` | Get merchant dashboard, orders & stats |
| `POST` | `/vendors/products` | `VENDOR`, `ADMIN` | Create a new product |
| `PATCH` | `/vendors/products/:id` | `VENDOR`, `ADMIN` | Update product details |
| `PATCH` | `/vendors/products/:id/toggle` | `VENDOR`, `ADMIN` | Toggle product `isAvailable` status |
| `PATCH` | `/vendors/orders/:id/status` | `VENDOR`, `ADMIN` | Update vendor order status |

### Orders (`/api/v1/orders`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/orders` | Authenticated | Create order with items, subtotal, delivery fee & total |
| `GET` | `/orders/my-orders` | Authenticated | List orders for the authenticated customer |
| `GET` | `/orders/:id` | Authenticated | Get single order details |
| `PATCH` | `/orders/:id/cancel` | Authenticated | Cancel an eligible order |

### Payments (`/api/v1/payments`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/payments/initialize/:orderId` | Authenticated | Initialize Chapa payment session & return checkout URL |
| `POST` | `/payments/verify/:txRef` | Authenticated | Verify payment status and mark order `PAID` (escrow held) |
| `POST` | `/payments/webhook` | Public (Chapa) | Receive Chapa payment webhook |

### Deliveries (`/api/v1/deliveries`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/deliveries/available` | Authenticated | List available unassigned deliveries |
| `GET` | `/deliveries/active` | Authenticated | Get rider's current active delivery |
| `GET` | `/deliveries/history` | Authenticated | Get rider's completed delivery history |
| `GET` | `/deliveries/order/:orderId` | Authenticated | Get delivery tracking record by order ID |
| `POST` | `/deliveries/claim/:orderId` | Authenticated | Claim an order for delivery (`ASSIGNED`, order ➔ `EN_ROUTE`) |
| `PATCH` | `/deliveries/:id/status` | Authenticated | Update status (`ASSIGNED`, `PICKED_UP`, `DELIVERED` + release escrow) |
| `POST` | `/deliveries/:id/location` | Authenticated | Broadcast live GPS coordinates (`lat`, `lng`) |

### Customer Portal (`/api/v1/customer`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/customer/profile` | Authenticated | Get profile, loyalty points, addresses, payment methods, reviews & tickets |
| `POST` | `/customer/addresses` | Authenticated | Add saved delivery address |
| `DELETE` | `/customer/addresses/:id` | Authenticated | Delete saved address |
| `PATCH` | `/customer/addresses/:id/default` | Authenticated | Set default address |
| `POST` | `/customer/payments` | Authenticated | Add saved payment method |
| `DELETE` | `/customer/payments/:id` | Authenticated | Delete saved payment method |
| `PATCH` | `/customer/payments/:id/default` | Authenticated | Set default payment method |
| `POST` | `/customer/reviews` | Authenticated | Submit vendor & driver rating/review |
| `POST` | `/customer/tickets` | Authenticated | Submit support ticket |
| `GET` | `/customer/tickets` | Authenticated | List customer support tickets |
| `POST` | `/customer/rewards/redeem` | Authenticated | Redeem loyalty points |
| `GET` | `/customer/offers` | Authenticated | Fetch available promotional offers |

### AI Support (`/api/v1/ai`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/ai/chat` | Authenticated (Rate-limited) | Order-aware Gemini 2.0 Flash support chat |
| `GET` | `/ai/usage` | `ADMIN` | View AI request count, token usage & recent logs |

### Admin (`/api/v1/admin`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/admin/overview` | `ADMIN` (or dev) | Platform KPIs and summary metrics |
| `GET` | `/admin/users` | `ADMIN` (or dev) | List platform users |
| `PATCH` | `/admin/users/:id/toggle-status` | `ADMIN` (or dev) | Activate or deactivate a user account |
| `GET` | `/admin/audit-logs` | `ADMIN` (or dev) | Query authentication & admin audit logs |

---

## 14. Getting Started & Deployment

### Prerequisites
- **Node.js** v18.x or higher
- **PostgreSQL** database (e.g., [Supabase](https://supabase.com/) free tier)
- **Redis** instance (local Docker `redis:7-alpine` or [Upstash](https://upstash.com/))
- **Docker & Docker Compose** (optional, for containerized local dev)
- Optional keys for **Chapa**, **Google Gemini**, **Cloudinary**, and **SMTP**

### Option A: Docker Compose (Recommended)

`docker-compose.yml` orchestrates `backend` (port `5000`), `frontend` (port `5173`), and `redis` (port `6379`):

```bash
git clone https://github.com/biniambeza/SmartDeliver.git
cd SmartDeliver

cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
# Fill in DATABASE_URL, DIRECT_URL, JWT_SECRET, etc. in backend/.env

docker compose up --build
```

- **Frontend:** `http://localhost:5173`
- **Backend API:** `http://localhost:5000/api/v1`
- **WebSocket:** `ws://localhost:5000`
- **Redis:** `localhost:6379`

### Option B: Manual Local Setup

#### 1. Backend
```bash
cd backend
npm install

# Generate Prisma Client & apply schema
npx prisma generate
npx prisma db push   # or: npx prisma migrate dev --name init

# Create customer engagement tables (addresses, payments, reviews, loyalty, tickets)
node setup_customer_tables.js

# Start development server (nodemon)
npm run dev
```

#### 2. Frontend
```bash
cd frontend
npm install
npm run dev
```

### Database Seeding & Admin Setup
From `backend/`:
```bash
# Seed demo vendors (e.g. Habesha Spice Kitchen, Bole Fresh Market) & products
node prisma/seed.js
node prisma/seed_products.js

# Create default Admin account (admin@smartdeliver.com / SuperSecretPassword123!)
node create-admin.js
```

### Production Deployment Matrix

| Component | Target Platform | Configuration |
| :--- | :--- | :--- |
| **Frontend** | Vercel | Root: `frontend`, Output: `dist`, SPA rewrites via `frontend/vercel.json` |
| **Backend API** | Render | Node.js Web Service (`backend/Dockerfile` or `npm start`) |
| **Database** | Supabase | PostgreSQL with PgBouncer (`DATABASE_URL`) & direct connection (`DIRECT_URL`) |
| **Redis & Queues** | Upstash | Serverless Redis (`rediss://...`) |
| **Media CDN** | Cloudinary | Store logos, banners, and product imagery |
| **Payments** | Chapa | Ethiopian Birr (`ETB`) checkout & webhook verification |

---

## 15. Environment Configuration Reference

### Backend (`backend/.env`)

```ini
# Server
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:5173

# Database (PostgreSQL / Supabase)
DATABASE_URL="postgresql://postgres:[YOUR-PASSWORD]@db.[YOUR-PROJECT-REF].supabase.co:6543/postgres?pgbouncer=true&connect_timeout=30"
DIRECT_URL="postgresql://postgres:[YOUR-PASSWORD]@db.[YOUR-PROJECT-REF].supabase.co:5432/postgres?connect_timeout=30"

# Redis Cache & BullMQ
REDIS_URL="rediss://default:[YOUR-UPSTASH-TOKEN]@[YOUR-ENDPOINT].upstash.io:6379"

# JWT Authentication
JWT_SECRET="your-ultra-secure-access-jwt-secret-min-32-chars"
JWT_REFRESH_SECRET="your-ultra-secure-refresh-jwt-secret-min-32-chars"

# Chapa Payment Gateway
CHAPA_PUBLIC_KEY="CHAPA_TEST_PUB_xxxxxxxxxxxxxxxxxxxx"
CHAPA_SECRET_KEY="CHASECK_TEST-xxxxxxxxxxxxxxxxxxxx"
CHAPA_WEBHOOK_SECRET="your-chapa-webhook-secret-token"
CHAPA_WEBHOOK_URL="https://your-api-domain.com/api/v1/payments/webhook"

# Cloudinary Media Storage
CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"
CLOUDINARY_URL="cloudinary://your-api-key:your-api-secret@your-cloud-name"

# Transactional Email (Nodemailer)
SMTP_HOST="smtp.gmail.com"
SMTP_PORT=587
SMTP_USER="your-email@gmail.com"
SMTP_PASS="your-app-specific-password"
EMAIL_FROM="SmartDeliver <no-reply@smartdeliver.com>"

# AI Support Engine (Google Gemini)
GEMINI_API_KEY="your-gemini-api-key"

# Observability (Optional)
SENTRY_DSN=""
```

### Frontend (`frontend/.env`)

```ini
VITE_API_BASE_URL="http://localhost:5000/api/v1"
VITE_BACKEND_URL="http://localhost:5000/api/v1"
VITE_SOCKET_URL="http://localhost:5000"
```

---

## 16. Health Checks & Observability

- **Basic Health:** `GET /health` — returns server uptime and Socket.io readiness.
- **Database Health:** `GET /health/db` — runs `SELECT 1` via Prisma against PostgreSQL.
- **Liveness Probe:** `GET /health/live` — returns `{ "status": "alive" }`.
- **Readiness Probe:** `GET /health/ready` — verifies both PostgreSQL (`UP`/`DOWN`) and Redis (`UP`/`DOWN`/`NOT_CONFIGURED`), returning HTTP `200` or `503`.
- **Logging:** Structured logging configured via `pino` / `pino-pretty` in `backend/src/lib/logger.js`.

---

## 17. Project Structure

```text
SmartDeliver/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma              # Prisma models, enums & indexes
│   │   ├── seed.js                    # Demo vendors & users seed
│   │   └── seed_products.js           # Additional product catalog seed
│   ├── src/
│   │   ├── config/                    # Config utilities
│   │   ├── jobs/workers.js            # BullMQ email & payout workers
│   │   ├── lib/                       # prisma.js, redis.js, logger.js
│   │   ├── middleware/                # auth.middleware.js, rateLimiter.js
│   │   ├── modules/                   # admin, ai, auth, customer, deliveries, orders, payments, vendors
│   │   └── app.js                     # Express 5 & Socket.io server entrypoint
│   ├── create-admin.js                # CLI script to seed God Admin user
│   ├── setup_customer_tables.js       # Raw SQL setup for customer & ledger tables
│   ├── Dockerfile
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── public/                        # logo.png, favicon.svg, icons.svg
│   ├── src/
│   │   ├── components/                # Modals, Drawers, Storefront, Navbars, Cards
│   │   ├── context/                   # AuthContext, CartContext, LanguageContext, SocketContext
│   │   ├── hooks/                     # useOrderTracking, useLiveLocation
│   │   ├── lib/                       # api.js (Axios), socket.js (Socket.io)
│   │   ├── pages/                     # customer/, vendor/, rider/, admin/
│   │   ├── routes/                    # RequireRole.jsx, RoleLayout.jsx
│   │   ├── App.jsx                    # Router, Landing Page & RoleRedirect
│   │   └── main.jsx
│   ├── Dockerfile
│   ├── vercel.json                    # Vercel SPA rewrite rules
│   ├── .env.example
│   ├── .env.production
│   └── package.json
├── docs/                              # Architecture & workflow documentation
│   ├── 00-overview.md
│   ├── 01-architecture.md
│   ├── 02-authentication-and-security.md
│   ├── 03-order-and-payment-workflow.md
│   ├── 04-vendor-and-rider-workflows.md
│   ├── 05-data-and-caching.md
│   ├── 06-frontend.md
│   └── 07-deployment.md
├── docker-compose.yml                 # Local multi-container stack (backend, frontend, redis)
└── README.md
```

---

## 18. Documentation & Links

Deep-dive architectural documents are available in [`docs/`](docs/):
- [`docs/00-overview.md`](docs/00-overview.md) — Platform overview
- [`docs/01-architecture.md`](docs/01-architecture.md) — Modular monolith architecture
- [`docs/02-authentication-and-security.md`](docs/02-authentication-and-security.md) — Auth & security model
- [`docs/03-order-and-payment-workflow.md`](docs/03-order-and-payment-workflow.md) — Order & Chapa payment flows
- [`docs/04-vendor-and-rider-workflows.md`](docs/04-vendor-and-rider-workflows.md) — Merchant & courier workflows
- [`docs/05-data-and-caching.md`](docs/05-data-and-caching.md) — Database & Redis caching
- [`docs/06-frontend.md`](docs/06-frontend.md) — Frontend SPA architecture
- [`docs/07-deployment.md`](docs/07-deployment.md) — Local & production deployment guide

**GitHub Repository:** [https://github.com/biniambeza/SmartDeliver](https://github.com/biniambeza/SmartDeliver)
