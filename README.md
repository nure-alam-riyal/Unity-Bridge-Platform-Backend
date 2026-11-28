# Unity Bridge Platform Backend

A Node.js/Express backend for the Unity Bridge Platform, providing user and project management, volunteer/donor workflows, admin dashboards, and payment handling via SSLCommerz.

## Features

- REST API for users and projects
- MongoDB integration with `mongodb` driver
- User registration and profile management
- Project creation, update, verification, and volunteer/donor tracking
- Admin and NGO dashboard summary endpoints
- Payment gateway support using `sslcommerz-lts`

## Requirements

- Node.js 18+ or compatible
- MongoDB Atlas account or MongoDB connection URI
- SSLCommerz account credentials

## Installation

1. Clone the repository or copy files into `Backend`
2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the project root with the required values:

```env
PORT=5050
NAME=<mongo-username>
PASS=<mongo-password>
STORE_ID=<sslcommerz-store-id>
STORE_PASS=<sslcommerz-store-password>
IS_SANDBOX=true
```

4. Start the server:

```bash
npm start
```

## Available Scripts

- `npm start` - starts the server with `nodemon`

## Environment Variables

- `PORT` - port to run the server on (default: `5050`)
- `NAME` - MongoDB username
- `PASS` - MongoDB password
- `STORE_ID` - SSLCommerz store ID
- `STORE_PASS` - SSLCommerz store password
- `IS_SANDBOX` - set to `false` for live payments, `true` for sandbox

## API Endpoints

- `GET /` - health check
- `GET /users` - list all users
- `GET /projects` - list all projects
- `GET /projects/:id` - get project by ID
- `POST /users` - register new user
- `POST /projects` - create new project
- `PUT /users/verify-status/:id` - update user verification status
- `PUT /projects/:id` - update project details
- `PUT /projects/volunteerrequest/:id` - add volunteer request
- `PUT /projects/applicant-status/:id` - update applicant status
- `PUT /projects/verify-status/:id` - verify or reject a project
- `PUT /projects/update-contributor-status/:projectId` - update volunteer/donor status
- `PUT /users/update-profile/:email` - update user profile
- `GET /admin/dashboard-summary` - admin dashboard metrics
- `GET /ngo/dashboard-summary` - NGO dashboard metrics
- `GET /user/volunteer-donor-summary` - volunteer/donor summary
- `POST /payment/initiate` - initiate payment
- `POST /payment/success/:tranId` - payment success callback
- `POST /payment/fail/:tranId` - payment failure callback
- `POST /payment/cancel/:tranId` - payment canceled callback

## Proposed Inventory and E-Commerce Modules

> **Design proposal, not current functionality.** The backend currently has no product catalog, inventory, cart, or order APIs/collections. The diagrams below show a proposed extension to the existing Express, MongoDB, and SSLCommerz stack. SSLCommerz is currently used for project donations; product checkout would require extending that integration.

### System Architecture

```mermaid
flowchart LR
    Customer[Customer]
    Admin[Administrator]
    Client[Web Client]

    subgraph Backend["Node.js / Express Backend"]
        API[REST API]
        subgraph Proposed["Proposed Inventory and E-Commerce Modules"]
            Catalog[Product Catalog]
            Inventory[Inventory Management]
            Cart[Cart Management]
            Orders[Order Management]
            Checkout[Checkout and Payment Orchestration]
        end
        Existing[Existing User, Project, and Donation Routes]
    end

    DB[(MongoDB: UnityBridgePlatform)]
    Gateway[SSLCommerz]

    Customer --> Client
    Admin --> Client
    Client -->|HTTPS requests| API
    API --> Catalog
    API --> Inventory
    API --> Cart
    API --> Orders
    API --> Checkout
    API --> Existing

    Catalog <--> DB
    Inventory <--> DB
    Cart <--> DB
    Orders <--> DB
    Existing <--> DB

    Checkout -->|Initialize checkout payment| Gateway
    Gateway -->|Success, failure, or cancel callback| Checkout
    Checkout -->|Update order and payment records| DB
    API -->|JSON responses / redirect| Client
```

### Data-Flow Diagram

```mermaid
sequenceDiagram
    actor Customer
    actor Admin
    participant Client as Web Client
    participant API as Express API
    participant Catalog as Catalog / Inventory
    participant Cart as Cart / Order
    participant DB as MongoDB
    participant Payment as SSLCommerz

    Admin->>Client: Create/update product and stock
    Client->>API: Submit product or stock change
    API->>Catalog: Validate and apply change
    Catalog->>DB: Write product and inventory records
    DB-->>Client: Return operation result

    Customer->>Client: Browse products
    Client->>API: Request catalog
    API->>Catalog: Read available products and stock
    Catalog->>DB: Query products and inventory
    DB-->>Client: Return catalog and availability

    Customer->>Client: Add items and check out
    Client->>API: Submit cart and customer details
    API->>Cart: Validate cart and current stock
    Cart->>DB: Read cart, product, and inventory data
    Cart->>DB: Create pending order and payment record
    Cart->>DB: Atomically reserve requested stock
    API->>Payment: Initialize payment for order
    Payment-->>API: Return hosted checkout URL
    API-->>Client: Return hosted checkout URL
    Customer->>Payment: Complete, fail, or cancel payment
    Payment->>API: Send payment result callback
    API->>Payment: Verify callback / transaction status
    Payment-->>API: Return verified status
    API->>DB: Update payment and order status
    API->>DB: Confirm or release reserved stock
    API-->>Client: Return final order status
```

**Proposed MongoDB data:** `products` for product details, `inventory` for available/reserved quantities, `carts` for in-progress selections, `orders` for checkout snapshots and fulfillment status, and `payments` for gateway transaction state. The order and payment records should retain stable identifiers and item/price snapshots so later catalog changes do not rewrite order history. Inventory reservation, expiry, and release rules should be defined when implementing checkout.

## Notes

- The MongoDB URI is built from environment variables in `index.js`.
- Update callback URLs in `index.js` when deploying to production.
- Ensure `sslcommerz-lts` credentials are valid for your payment environment.
