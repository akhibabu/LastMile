# High-Level Design (HLD) — LastMile

> **Document scope:** System-level architecture of the implementation in this repository.  
> **Source of truth:** The backend services, route modules, Prisma schema, frontend workspace, and deployment configuration.  
> **Related documents:** [Low-Level Design](LLD.md) · [API reference](API.md) · [Database schema](SCHEMA.md)

## 1. Purpose and scope

LastMile is a web-based last-mile delivery management platform. It supports shipment creation and server-side pricing, Hyderabad pincode-to-zone resolution, manual and automatic delivery-agent assignment, delivery tracking, failed-delivery rescheduling, and customer email notifications.

The system is designed around operational workflows rather than a shopping-cart checkout flow. Geography, rate cards, assignment eligibility, access rules, and delivery transitions are enforced by the API. The frontend presents workflows and data; it is not the authority for charges, zone selection, or role permissions.

This document describes the current implementation. It does not describe unimplemented capabilities such as route optimization using road networks, SMS/push delivery, WebSocket tracking, or a background job platform.

## 2. Users and system capabilities

| Actor | Responsibilities |
| --- | --- |
| Customer | Register and sign in; create a shipment; preview its price; view owned orders and tracking history; reschedule a failed delivery; view notifications. |
| Delivery agent | View assigned work; update availability and location; move an assigned order through agent-permitted delivery states. |
| Administrator | Configure zones, pincode mappings, and rate cards; create agents; inspect and filter orders; assign or unassign agents; override order status; retry failed notifications. |

### Core capabilities

- **Configurable pricing:** B2B/B2C, intra-zone/inter-zone, prepaid/COD, volumetric weight, minimum chargeable weight, and exact/fallback rate cards.
- **Deterministic zone resolution:** Active `ZoneArea` pincode mappings are authoritative. Address text is checked for a conflicting mapped locality.
- **Agent assignment:** Only available agents below their active-order capacity are eligible. Fresh coordinates are used for nearest-agent ranking; same-zone and any-available fallbacks are used otherwise.
- **Auditable tracking:** Order transitions are validated and written to an append-only status-history table. Delivery attempts are separately recorded.
- **Failure recovery:** A failed attempt can be rescheduled without erasing the original failure. The system then attempts to assign an agent again.
- **Email notifications:** Status events are persisted as notification records and dispatched through an email-provider abstraction.

## 3. System context

The system has three human roles and a browser-based client. The browser communicates with the REST API over HTTPS. The API reads and writes PostgreSQL through Prisma and can call Resend for email delivery. Map tiles are loaded by the browser from OpenStreetMap; the application does not currently calculate road-network ETAs.

```mermaid
flowchart LR
  C[Customer]
  A[Delivery Agent]
  ADM[Administrator]
  UI[React Web Application]
  API[Express REST API]
  DB[(PostgreSQL)]
  MAIL[Resend Email API]
  TILES[OpenStreetMap Tiles]

  C --> UI
  A --> UI
  ADM --> UI
  UI -->|HTTPS JSON + cookie credentials| API
  UI -->|Map tile requests| TILES
  API -->|Prisma ORM| DB
  API -->|Email delivery when configured| MAIL
```

## 4. Container and component architecture

The repository is a two-workspace application: a React frontend and a Node.js/Express backend. Backend controllers adapt HTTP requests to domain services. Services coordinate business rules and persistence; pure functions in `backend/src/lib` hold deterministic calculations and selection logic that can be tested without a live database.

```mermaid
flowchart TB
  subgraph Browser["Browser"]
    SPA["React 19 + TypeScript + Vite"]
    CLIENT["Axios API client / auth context"]
    GEO["Browser geolocation"]
    MAP["Leaflet map + OpenStreetMap tiles"]
    SPA --> CLIENT
    SPA --> GEO
    SPA --> MAP
  end

  subgraph Server["Backend: Node.js + Express"]
    MW["Helmet · CORS · cookie parser · rate limiter"]
    ROUTES["Routers · Zod validation · role middleware"]
    CTRL["Controllers"]
    ORDER["OrderService"]
    PRICE["PricingService"]
    ZONE["ZoneResolutionService"]
    ASSIGN["AssignmentService"]
    TRACK["TrackingService"]
    AUTH["AuthService"]
    NOTICE["NotificationService"]
    EMAIL["EmailService / EmailProvider"]
    PURE["Pure domain functions: pricing · assignment · tracking · zone match"]
    MW --> ROUTES --> CTRL
    CTRL --> ORDER
    CTRL --> AUTH
    ORDER --> PRICE
    ORDER --> ASSIGN
    ORDER --> TRACK
    ORDER --> NOTICE
    PRICE --> ZONE
    PRICE --> PURE
    ASSIGN --> PURE
    TRACK --> PURE
    NOTICE --> EMAIL
  end

  ORDER --> PRISMA["Prisma Client"]
  PRICE --> PRISMA
  ZONE --> PRISMA
  ASSIGN --> PRISMA
  TRACK --> PRISMA
  AUTH --> PRISMA
  NOTICE --> PRISMA
  PRISMA --> DB[(PostgreSQL)]
  EMAIL --> RESEND["Resend (optional)"]
  CLIENT <-->|"JSON + HTTP-only cookie"| MW
  GEO -->|"Agent location update"| MW
```

### Component responsibilities

| Component | Responsibility |
| --- | --- |
| Routers and middleware | Register endpoints, authenticate requests, enforce route-level roles, apply Zod validation, and handle errors. |
| Controllers | Read request context and parameters, choose the acting customer where required, call services, and format API responses. |
| `OrderService` | Coordinate order preview/creation, order access, assignment, status changes, rescheduling, dashboards, and notification calls. |
| `PricingService` | Resolve both zones, load active rate cards, select the applicable card, and build the quote. |
| `ZoneResolutionService` | Resolve an active zone from a six-digit pincode and reject ambiguous or conflicting address mappings. |
| `AssignmentService` | Build eligible-agent data, call the selection algorithm, persist assignment, and refresh agent availability. |
| `TrackingService` | Validate state transitions, write status history, and create failed/successful delivery-attempt records. |
| `AuthService` | Register customers, authenticate credentials, create agents, and return safe public user data. |
| `NotificationService` | Map order states to email events, persist notification state, dispatch through the email service, and retry failed records. |
| Prisma / PostgreSQL | Persist users, profiles, zones, rate cards, orders, tracking history, delivery attempts, reschedule requests, locations, and notifications. |

## 5. Main runtime workflows

### 5.1 Shipment quote and creation

1. The customer enters pickup/drop details, package dimensions and weight, order type, and payment type.
2. The API validates the payload and calls `OrderService.preview`.
3. `PricingService.quote` resolves pickup and drop zones from active pincode mappings.
4. The service selects an exact zone-pair rate card, or an explicitly configured fallback card, and calculates a breakdown.
5. On confirmation, `OrderService.create` calls the pricing path again. It does not trust a total submitted by the browser or reuse a client-supplied quote as authoritative.
6. The order is stored with the calculated charge fields, followed by a `CREATED` history entry and a customer notification attempt.

```mermaid
sequenceDiagram
  actor Customer
  participant Web as React Client
  participant API as Express API
  participant Order as OrderService
  participant Price as PricingService
  participant Zone as ZoneResolutionService
  participant DB as PostgreSQL
  participant Notify as NotificationService

  Customer->>Web: Enter shipment details
  Web->>API: POST /api/orders/preview-price
  API->>Order: preview(input)
  Order->>Price: quote(input)
  Price->>Zone: resolve(pickup)
  Zone->>DB: Read active pincode mapping
  Price->>Zone: resolve(drop)
  Zone->>DB: Read active pincode mapping
  Price->>DB: Read active rate cards
  Price-->>API: Price breakdown
  API-->>Web: Quote response
  Customer->>Web: Confirm order
  Web->>API: POST /api/orders
  API->>Order: create(input, actor)
  Order->>Price: quote(input) again
  Price-->>Order: Authoritative quote
  Order->>DB: Insert Order
  Order->>DB: Append CREATED history
  Order->>Notify: Send CREATED event
  Notify->>DB: Persist notification result
  Order-->>API: Created order
  API-->>Web: 201 response
```

### 5.2 Assignment and delivery

The administrator can assign an eligible agent manually or request automatic assignment. Automatic assignment uses pickup coordinates and fresh agent coordinates when both are available. If that ranking cannot be performed, the algorithm tries same-zone agents and then any eligible agent.

The selected agent is marked busy, the order becomes `ASSIGNED`, and the reason for selection is included in history metadata. The agent then updates the order through the permitted delivery states.

### 5.3 Failed delivery and recovery

A failed delivery requires a reason. The system records a failed attempt and history entry. A customer or administrator can reschedule the failed order. The system stores the reschedule request and a separate rescheduled attempt, clears the previous assignment, records the new status, and tries to assign another eligible agent. The original failed attempt remains available for audit.

## 6. Data architecture

PostgreSQL is the system of record. Prisma models the relational schema and generates the client used by backend services.

The principal data groups are:

- **Identity:** `User`, `CustomerProfile`, `AgentProfile`.
- **Delivery geography and pricing:** `Zone`, `ZoneArea`, `RateCard`.
- **Shipment:** `Order`, including a snapshot of the calculated weights and charges.
- **Audit and recovery:** `OrderStatusHistory`, `DeliveryAttempt`, `RescheduleRequest`.
- **Agent location:** current coordinates on `AgentProfile` plus historical `AgentLocation` samples.
- **Communication:** `Notification`, including provider result, error, and send timestamp.

See [LLD — Data model](LLD.md#4-data-model) and [SCHEMA.md](SCHEMA.md) for entity attributes and relationships.

## 7. Deployment topology

The repository currently documents this deployment:

```mermaid
flowchart TB
  subgraph Hosting["Hosted deployment"]
    V["Vercel: React/Vite frontend"]
    R["Render: Express API"]
    P[("Hosted PostgreSQL")]
  end
  E["End user browser"]
  S["Resend email API"]
  OSM["OpenStreetMap tile service"]

  E --> V
  E --> OSM
  V -->|"HTTPS API requests + credentials"| R
  R --> P
  R -->|"Optional email calls"| S
```

| Surface | Current deployment |
| --- | --- |
| Frontend | [last-mile-frontend.vercel.app](https://last-mile-frontend.vercel.app) |
| Backend API | [lastmile-api-4xox.onrender.com](https://lastmile-api-4xox.onrender.com) |
| API documentation | [Swagger UI](https://lastmile-api-4xox.onrender.com/api/docs) |
| Health check | [API health](https://lastmile-api-4xox.onrender.com/health) |

The production frontend and API are separate origins. The API enables credentialed CORS for configured frontend origins and Vercel deployments. Production authentication cookies use `httpOnly`, `Secure`, and `SameSite=None`. The frontend's `VITE_API_URL` is embedded at build time.

## 8. Security architecture

- Passwords are hashed with bcryptjs using 12 salt rounds.
- JWTs contain the subject, email, and role and are stored in an HTTP-only `access_token` cookie rather than exposed in the response body.
- Authentication middleware verifies the cookie. Role middleware protects role-specific routes.
- Order reads additionally check that a customer owns the order or that an agent is assigned to it; administrators can view all orders.
- Customer registration always creates a `CUSTOMER`; a request body cannot self-assign an administrator or agent role.
- Zod validates order and other request payloads. Helmet, CORS allowlisting, and API rate limiting are installed in the Express application.
- Pricing, zone resolution, and assignment decisions are calculated on the server.

## 9. Reliability, consistency, and operational behavior

| Concern | Current behavior |
| --- | --- |
| Pricing authority | Preview and create share the same server-side quote path. Create recalculates before persisting. |
| Missing geography or rate | The API returns explicit errors rather than silently inventing a zone or default price. |
| Stale agent coordinates | Coordinates older than `LOCATION_STALE_THRESHOLD` are excluded from nearest-agent ranking. |
| Failed email provider call | The notification is recorded as `FAILED`; administrators can retry it. Development without a configured provider records `LOGGED`. |
| Failed delivery | The original attempt remains recorded while reschedule and later success use separate attempt records. |
| API process startup | Environment variables are validated through a Zod schema. |
| Render free instance | The first request after idle time can be delayed while the instance wakes. |

### Consistency note

The current service flows perform related Prisma writes as separate operations; they do not wrap the full order, history, attempt, assignment, and notification workflow in a single database transaction. The implementation therefore provides logical sequencing and error handling, but not an all-or-nothing transaction across every side effect. This is an area for future hardening, particularly around concurrent assignments and status changes.

## 10. Key design decisions and trade-offs

| Decision | Reason | Trade-off / boundary |
| --- | --- | --- |
| Server-side pricing | A browser-supplied total is not trusted. | The API recalculates during both preview and create. |
| Database-driven zones and rates | Administrators can maintain geography and prices without changing frontend constants. | Unmapped areas and missing rate cards block order creation until configuration is added. |
| Pincode-first zone matching | A deterministic operational key is used for zone assignment. | It depends on accurate admin-maintained pincode/locality data; geocoding is not the zone resolver. |
| Fresh-coordinate nearest-agent selection | Recent location is more useful than an old coordinate. | Haversine measures straight-line distance, not road distance or delivery time. |
| Append-only status history | A later success should not erase a previous failure. | Related writes are not yet wrapped in a single transaction. |
| Provider abstraction for email | Delivery provider behavior is isolated from notification workflow. | Resend is the configured live provider; SMS and push channels are not implemented. |

## 11. Current limitations and extension points

**Implemented boundaries**

- Agent location sharing is browser-based and near-real-time; it is not a WebSocket location stream.
- Nearest-agent selection uses Haversine distance, not road-network routing or traffic-aware ETAs.
- Zone resolution uses pincode and configured locality mappings. The Nominatim client in the repository is not used on this resolution path.
- Email is the active notification channel. SMS and in-app channels are represented in the schema but are not dispatched by the current notification service.
- Automated tests primarily cover pure functions and validators; they do not currently provide full live-PostgreSQL / HTTP integration coverage.
- There is no dedicated background job or queue for notification delivery.

**Reasonable next steps**

1. Wrap multi-record state changes in Prisma transactions and add concurrency protection for assignment.
2. Add integration tests for authenticated HTTP flows against a disposable PostgreSQL database.
3. Add a queue and retry/backoff policy for email and other notification channels.
4. Add road-network routing only if real driving distance or ETA becomes a product requirement.
5. Add push/SMS providers behind the existing notification boundary when those channels are required.

## 12. Repository references

- [Low-Level Design](LLD.md)
- [API reference](API.md)
- [Database schema companion](SCHEMA.md)
- [Prisma schema](../backend/prisma/schema.prisma)
- [Pricing implementation](../backend/src/lib/pricing.ts)
- [Assignment implementation](../backend/src/lib/assignment.ts)
- [Tracking implementation](../backend/src/lib/tracking.ts)
