# Restaurant Management System

A role-based restaurant operations platform for managing branches, tables, menus, dining sessions, order rounds, kitchen preparation, billing, payments, and operational activity from a unified interface.

The project uses a React + TypeScript frontend, a Node.js + Express backend, and Socket.IO for real-time updates. The current backend data-access implementation uses local JSON-backed storage (`server/dev-db.json`). A Prisma SQLite schema is also included as a relational model definition; its presence does not mean the running server currently uses Prisma.

## Contents
- [Overview](#overview)
- [Features](#features)
- [Roles and workflows](#roles-and-workflows)
- [Architecture](#architecture)
- [Order lifecycle](#order-lifecycle)
- [Data model](#data-model)
- [Technology stack](#technology-stack)
- [Project structure](#project-structure)
- [Setup](#setup)
- [API overview](#api-overview)
- [Real-time communication](#real-time-communication)
- [Offline order simulation](#offline-order-simulation)
- [Testing](#testing)
- [Production considerations](#production-considerations)

## Overview

Restaurant work involves several teams coordinating around the same table and order. Waiters take orders, kitchen staff prepare items, cashiers handle bills, and managers supervise operations. This application brings these workflows into one shared system.

A **dining session** represents a guest visit at a table. It can contain multiple **order rounds**, so guests can order drinks first and food later without creating unrelated sessions. Order items can be routed to kitchen stations and tracked through preparation. The session can then be billed and closed.

The domain model supports multiple restaurants and branches, with operational resources such as tables, staff, menu items, and kitchen stations associated with a branch.

## Features

| Area | Capabilities |
|---|---|
| Restaurant and branch management | Restaurant records, branch selection, branch-scoped staff and operations |
| Role-based workspaces | Admin/manager, waiter, kitchen, cashier, and customer QR interfaces |
| Table management | Table number, capacity, zone, availability, and active session |
| Menu management | Categories, descriptions, prices, vegetarian labels, availability, and kitchen-station assignment |
| Dining sessions | Open sessions, associate a waiter, record guest count, request a bill |
| Order management | Multiple order rounds per session; waiter, customer QR, and POS order sources |
| Kitchen workflow | Kitchen tickets, station-oriented views, and item status updates |
| Billing | Bill retrieval, adjustments, discounts, tax, and payment records |
| Audit and analytics | Audit-log and analytics overview endpoints |
| Live updates | Socket.IO rooms for branches, kitchen stations, and tables |
| Offline simulation | Client-side pending-order queue and simulated synchronisation flow |

## Roles and workflows

| Role | Responsibility | Workspace |
|---|---|---|
| Administrator / Manager | Supervise restaurant operations and manage menu/bill workflows | Admin / manager |
| Waiter | Open table sessions and submit orders | Waiter |
| Kitchen staff | View tickets and update preparation progress | Kitchen |
| Cashier | Review bills and record payments | Cashier |
| Customer | Browse menu and place orders through the QR workflow | Customer QR |

The login view loads staff associated with the selected branch and the application renders a role-specific interface. Treat this as a role-oriented application workflow, not a complete production authorisation boundary. Enforce permissions on the server before real deployment.

## Architecture

The frontend communicates with the backend through REST/JSON endpoints. The backend applies operational changes through route handlers and the data layer. Socket.IO broadcasts updates to connected clients subscribed to branch, station, or table rooms.

### High-level architecture

```mermaid
flowchart TB
  subgraph FE["Frontend — React + TypeScript"]
    UI["Role-based views"]
    API["HTTP API service"]
    SC["Socket.IO client"]
    OFF["Offline queue / simulator"]
    UI --> API
    UI --> SC
    UI --> OFF
  end
  subgraph BE["Backend — Node.js + Express"]
    ROUTES["REST route modules"]
    LOGIC["Operational handlers"]
    SIO["Socket.IO server"]
    DATA["JSON-backed data layer"]
    ROUTES --> LOGIC
    LOGIC --> DATA
    LOGIC --> SIO
  end
  DB[("server/dev-db.json")]
  API -->|"HTTP / JSON"| ROUTES
  SC <-->|"WebSocket"| SIO
  DATA <--> DB
```

### Typical request flow

1. A user performs an action in a role-specific screen.
2. The frontend service sends an HTTP request to an `/api` endpoint.
3. Express dispatches the request to the relevant route handler.
4. The server validates and applies the operation using its data layer.
5. Where applicable, the server emits a Socket.IO event.
6. Connected clients receive the event, refresh relevant data, and display a notification.

### Order submission sequence

```mermaid
sequenceDiagram
  autonumber
  actor Guest as Guest / Waiter
  participant UI as React Client
  participant API as Express API
  participant DB as Data Layer
  participant IO as Socket.IO
  participant K as Kitchen Client
  Guest->>UI: Select menu items
  UI->>API: POST /api/orders
  API->>DB: Create order round and items
  DB-->>API: Saved order
  API->>IO: Emit order update
  IO-->>K: Notify subscribed clients
  API-->>UI: Order response
  K->>API: Update item status
  API->>DB: Persist status change
  API->>IO: Emit status update
  IO-->>UI: Refresh operational view
```

## Order lifecycle

A dining session can contain several order rounds. Each round contains one or more order items. Items can progress independently through kitchen preparation while remaining associated with the same guest session.

```mermaid
flowchart TD
  A["Choose available table"] --> B["Open dining session"]
  B --> C["Browse menu"]
  C --> D["Submit order round"]
  D --> E["Kitchen receives ticket"]
  E --> F["Accept and prepare items"]
  F --> G["Mark items ready"]
  G --> H["Waiter serves items"]
  H --> I{"More items requested?"}
  I -- Yes --> C
  I -- No --> J["Request bill"]
  J --> K["Cashier reviews bill"]
  K --> L["Apply permitted adjustments"]
  L --> M["Record payment"]
  M --> N["Complete session"]
```

The data model represents statuses including:

| Entity | Model status values |
|---|---|
| Table | `AVAILABLE`, `OCCUPIED`, `BILL_REQUESTED` |
| Dining session | `ACTIVE`, `BILL_REQUESTED`, `COMPLETED` |
| Order item | `PENDING`, `ACCEPTED`, `PREPARING`, `READY`, `SERVED`, `CANCELLED` |

Consult the route handlers for the authoritative transition rules. Do not assume every status transition is valid merely because a status exists in a type or schema.

## Data model

The Prisma schema describes the domain and its main relationships:

- A **Restaurant** has branches, users, and audit records.
- A **Branch** owns tables, kitchen stations, menu categories, menu items, and dining sessions.
- A **DiningSession** belongs to a branch and table and can contain multiple order rounds and bills.
- An **OrderRound** belongs to a dining session and contains order items.
- An **OrderItem** references a menu item and may be assigned to a kitchen station.
- A **Bill** contains bill items, adjustments, and payments.

### Entity relationship diagram

```mermaid
erDiagram
  RESTAURANT ||--o{ BRANCH : contains
  RESTAURANT ||--o{ USER : has
  RESTAURANT ||--o{ AUDIT_LOG : records
  BRANCH ||--o{ USER : assigns
  BRANCH ||--o{ TABLE : provides
  BRANCH ||--o{ KITCHEN_STATION : operates
  BRANCH ||--o{ MENU_CATEGORY : groups
  BRANCH ||--o{ MENU_ITEM : offers
  BRANCH ||--o{ DINING_SESSION : hosts
  MENU_CATEGORY ||--o{ MENU_ITEM : contains
  KITCHEN_STATION ||--o{ MENU_ITEM : prepares
  TABLE ||--o{ DINING_SESSION : hosts
  USER ||--o{ DINING_SESSION : serves
  DINING_SESSION ||--o{ ORDER_ROUND : includes
  ORDER_ROUND ||--o{ ORDER_ITEM : contains
  MENU_ITEM ||--o{ ORDER_ITEM : ordered_as
  KITCHEN_STATION ||--o{ ORDER_ITEM : prepares
  DINING_SESSION ||--o{ BILL : billed_by
  BILL ||--o{ BILL_ITEM : contains
  BILL ||--o{ BILL_ADJUSTMENT : adjusted_by
  BILL ||--o{ PAYMENT : paid_through
```

**Persistence note:** `server/src/db.ts` implements the current JSON-backed data access, and `server/dev-db.json` contains local development data. `server/prisma/schema.prisma` documents a relational model, but the schema alone does not establish that Prisma is used by the active server runtime.

## Technology stack

**Frontend**
- React 18 and TypeScript
- Vite development server and bundler
- Tailwind CSS
- Lucide React icons
- Socket.IO Client
- React hooks and context for application state, notifications, and theme

**Backend**
- Node.js and TypeScript
- Express
- Socket.IO
- UUID identifiers
- Local JSON-backed persistence in the current implementation

## Project structure

```text
Resturant-management-system/
├── client/
│   ├── src/
│   │   ├── components/       # Shared and role-specific UI components
│   │   ├── context/          # Theme context
│   │   ├── hooks/            # Socket notifications and offline simulation
│   │   ├── services/         # API, socket, offline queue, printer helpers
│   │   ├── views/            # Admin, waiter, kitchen, cashier, customer QR
│   │   ├── App.tsx           # App shell and role-based view selection
│   │   └── types.ts          # Frontend types
│   ├── package.json
│   └── vite.config.ts
├── server/
│   ├── prisma/
│   │   └── schema.prisma     # Relational schema definition
│   ├── src/
│   │   ├── routes/           # REST route modules
│   │   ├── db.ts             # Data-access implementation
│   │   ├── index.ts          # Express server entry point
│   │   ├── seed.ts           # Seed-data script
│   │   └── socket.ts         # Socket.IO setup and emit helpers
│   ├── dev-db.json           # Local development data
│   └── package.json
├── test-30-orders.cjs
├── test-worst-case-30-orders.cjs
└── README.md
```

## Setup

### Prerequisites

- Node.js (an active LTS release is recommended)
- npm
- Git

Check versions:

```bash
node --version
npm --version
```

### 1. Clone the repository

```bash
git clone https://github.com/Siddhant21-tech/Resturant-management-system.git
cd Resturant-management-system
```

### 2. Install dependencies

Install backend dependencies:

```bash
cd server
npm install
```

In another terminal, install frontend dependencies:

```bash
cd client
npm install
```

### 3. Configure environment

Create `server/.env` if required by your local setup. The Prisma schema declares `DATABASE_URL` for SQLite, but the current JSON-backed runtime may not need it for normal data operations. Example placeholder for Prisma tooling:

```env
DATABASE_URL="file:./dev.db"
PORT=5000
```

Never commit real credentials, tokens, or private environment files.

### 4. Run the backend

From the repository root:

```bash
cd server
npm run dev
```

The backend listens on port `5000` by default.

### 5. Run the frontend

In a second terminal:

```bash
cd client
npm run dev
```

Vite is configured for port `3000` and proxies `/api` and `/socket.io` to `http://localhost:5000`.

Open:
- Frontend: http://localhost:3000
- Backend health check: http://localhost:5000/api/health

### Package scripts

**Client**

| Script | Purpose |
|---|---|
| `npm run dev` | Start Vite development server |
| `npm run build` | Type-check and build frontend |
| `npm run preview` | Preview production build |

**Server**

| Script | Purpose |
|---|---|
| `npm run dev` | Run backend in watch mode |
| `npm run build` | Compile backend TypeScript |
| `npm start` | Run compiled server |
| `npm run seed` | Execute seed script |

Run scripts from their respective package directories. Some root convenience scripts use Windows-specific `npm.cmd`.

## API overview

All route modules are mounted under the `/api` prefix.

| Route group | Purpose | Client-used examples |
|---|---|---|
| Restaurant | Restaurant, branches, tables, stations, staff | `GET /api/restaurants`, `GET /api/branches/:id/users` |
| Menu | Menu categories and items | `GET /api/branches/:id/menu`, `POST /api/branches/:id/menu/items`, `PATCH /api/menu/items/:id` |
| Sessions | Dining-session lifecycle | `POST /api/sessions`, `GET /api/sessions/:id`, `POST /api/sessions/:id/request-bill` |
| Orders | Order rounds and kitchen tickets | `POST /api/orders`, `GET /api/orders/kitchen`, `PATCH /api/orders/items/:id/status` |
| Bills | Bill retrieval, adjustment, payment | `GET /api/bills/session/:id`, `POST /api/bills/:id/adjust`, `POST /api/bills/:id/pay` |
| Audit | Audit records and analytics | `GET /api/audit-logs`, `GET /api/analytics/overview` |
| Health | Server health check | `GET /api/health` |

The route files in `server/src/routes/` are the source of truth for payload fields, validation, and response formats.

## Real-time communication

The Socket.IO server supports room subscriptions at three scopes:

| Client event | Room | Intended audience |
|---|---|---|
| `join_branch` | `branch_<branchId>` | Branch-wide operational screens |
| `join_station` | `station_<stationId>` | Kitchen station screens |
| `join_table` | `table_<tableId>` | Clients following a table |

The backend exposes helpers to emit events to branch, station, and table rooms. The frontend includes a Socket.IO service and notification hook to refresh views and display toast notifications.

```mermaid
flowchart LR
  CHANGE["Order / table / bill change"] --> SERVER["Backend operation"]
  SERVER --> EVENT["Socket.IO event"]
  EVENT --> BR["Branch room"]
  EVENT --> ST["Kitchen station room"]
  EVENT --> TB["Table room"]
  BR --> BUI["Branch clients"]
  ST --> KUI["Kitchen clients"]
  TB --> TUI["Table clients"]
```

Room joins must be authorised against the authenticated user in production. A client-supplied branch, station, or table ID must not be treated as proof of access.

## Offline order simulation

The frontend contains an offline queue service and a `useOfflineSimulator` hook. The UI can simulate an offline state, track pending orders, and notify the user when queued orders are synchronised.

This is a client-side workflow/simulation in the current codebase. It is not, by itself, a guarantee of durable offline storage, conflict-free synchronisation, or exactly-once delivery. Production synchronisation should use durable local storage, retry/backoff policies, idempotency keys, server-side deduplication, and explicit conflict handling.

## Testing

The repository includes standalone Node scripts:
- `test-30-orders.cjs` — sends 30 order requests concurrently using `Promise.all`.
- `test-worst-case-30-orders.cjs` — provides an additional concurrent-order stress scenario.

Start the backend and ensure the expected seed data exists, then run from the repository root:

```bash
node test-30-orders.cjs
node test-worst-case-30-orders.cjs
```

The scripts use sample branch/table/menu identifiers that may need to match your local data. These are load-check scripts, not a complete automated test suite or a published performance benchmark.

## Troubleshooting

| Symptom | Checks |
|---|---|
| Frontend cannot reach API | Confirm backend port 5000 and Vite port 3000 are available |
| Port already in use | Stop the conflicting process or change backend `PORT` and Vite proxy |
| No restaurant or branch appears | Check local data and seed script output |
| Staff list is empty | Verify staff records exist for the selected branch |
| Live updates are missing | Check Socket.IO connection and room subscription |
| Stress test fails | Verify server is running and sample IDs exist in local data |
| Build errors | Run `npm install` in both package directories and inspect the first compiler error |

## Production considerations

Before using this project with real restaurant data:

1. **Authentication:** implement secure identity verification and session management; demo PIN login is not sufficient.
2. **Authorisation:** enforce role, restaurant, and branch access checks in every relevant API route.
3. **Socket security:** authenticate connections and authorise room joins and event delivery.
4. **CORS:** replace permissive origins with the exact deployed frontend domains.
5. **Persistence:** use a transactional database for concurrent multi-user workloads; JSON files are suitable only for limited local/demo use.
6. **Validation:** validate IDs, quantities, prices, discounts, status transitions, and payment payloads server-side.
7. **Payments:** payment records do not imply a payment-gateway integration. Verify gateway transactions server-to-server.
8. **Reliability:** add structured logs, backups, monitoring, rate limiting, error handling, and automated tests.
9. **Secrets:** keep `.env` and credentials out of source control. Rotate any credential that has been committed.
10. **Data privacy:** do not commit real customer, staff, or transaction data.

## Contributing

1. Create a feature branch.
2. Keep changes focused and describe the motivation.
3. Run frontend and backend builds.
4. Test the affected role workflow and API endpoints.
5. Open a pull request with implementation details and test notes.

## License

A license is not documented here. Add a `LICENSE` file to specify permitted use, modification, and distribution.
