# Low-Level Design (LLD) — LastMile

> **Implementation reference:** This document describes concrete behavior in the current codebase.  
> **Related documents:** [High-Level Design](HLD.md) · [API reference](API.md) · [Prisma schema](../backend/prisma/schema.prisma)

## 1. Scope and code organization

The backend is a TypeScript Express application. HTTP routes apply authentication, role checks, and Zod validation before invoking controllers. Controllers call service classes. Services coordinate persistence through Prisma and delegate deterministic business rules to pure functions under `backend/src/lib`.

| Layer | Representative files | Responsibility |
| --- | --- | --- |
| Application setup | `backend/src/app.ts`, `backend/src/index.ts` | Middleware, CORS, route registration, server startup. |
| Routes | `backend/src/routes/*.routes.ts` | HTTP method/path mapping and route-level guards. |
| Controllers | `backend/src/controllers/*.controller.ts` | HTTP request/response adaptation. |
| Services | `backend/src/services/*.service.ts` | Business workflows and database access. |
| Domain functions | `backend/src/lib/*.ts` | Pricing calculations, agent ranking, state machine, zone matching. |
| Validation | `backend/src/validators/*.ts` | Zod request schemas. |
| Persistence | `backend/prisma/schema.prisma` | PostgreSQL models, enums, relations, and indexes. |
| Tests | `backend/src/__tests__/*.test.ts` | Vitest tests for pure logic and validators. |

## 2. Request pipeline and API conventions

### 2.1 Request pipeline

1. Express installs Helmet, credentialed CORS validation, JSON parsing, cookie parsing, and the API rate limiter.
2. The router matches the request.
3. Protected routers run `authenticate`, which reads and verifies the `access_token` cookie.
4. Route-level `requireRoles` checks the decoded role where required.
5. `validate` checks the request body against the route's Zod schema.
6. The controller obtains the authenticated actor and delegates to a service.
7. Controllers return a consistent success envelope through `success` / `created`; shared error middleware maps thrown application errors.

### 2.2 Order endpoints

All endpoints below are mounted under `/api/orders`. The order router applies `authenticate` to the entire router.

| Method | Path | Route restriction | Purpose |
| --- | --- | --- | --- |
| POST | `/preview-price` | Authenticated | Validate shipment details and return a price quote. |
| POST | `/` | CUSTOMER or ADMIN | Create an order. An admin must provide a target `customerId`; a customer is always associated with their own user ID. |
| GET | `/` | Authenticated; data scoped by role | List visible orders with optional filters. |
| GET | `/:id` | Authenticated; ownership/assignment checked in service | Read order details. |
| GET | `/:id/tracking` | Authenticated; ownership/assignment checked in service | Read order state, history, and attempts. |
| POST | `/:id/assign` | ADMIN | Manually assign an eligible agent. |
| POST | `/:id/auto-assign` | ADMIN | Run the agent-selection algorithm. |
| POST | `/:id/unassign` | ADMIN | Remove an assignment before pickup. |
| POST | `/:id/status` | ADMIN or AGENT | Move the order through the status machine; admin may override. |
| POST | `/:id/reschedule` | CUSTOMER or ADMIN | Reschedule an order whose current state is `FAILED`. |

Other routers are mounted under `/api/auth`, `/api/zones`, `/api/locations`, `/api/rate-cards`, `/api/agents`, `/api/admin`, and `/api/notifications`. The complete endpoint list and request schemas are maintained in [API.md](API.md) and the OpenAPI document exposed at `/api/docs`.

### 2.3 Validation and error conventions

Order inputs are validated with Zod. The pricing preview requires six-digit pickup and drop pincodes, positive dimensions and actual weight, `B2B | B2C`, and `PREPAID | COD`. Assignment requires an agent ID. A failed status requires a failure reason in service logic. Reschedule requires a date-time string accepted by the route schema.

Representative domain errors include:

| Error code | Meaning |
| --- | --- |
| `ZONE_UNRESOLVED` | Missing, unmapped, or ambiguous pincode. |
| `ADDRESS_PINCODE_MISMATCH` | Address names a mapped locality in a different zone from the supplied pincode. |
| `MISSING_RATE_CARD` | No exact card or eligible fallback card exists. |
| `INVALID_STATUS` | Operation is not valid for the current order state. |
| `INVALID_TRANSITION` | Requested transition is not permitted by the state machine. |
| `FAILURE_REASON_REQUIRED` | A failed delivery was submitted without a reason. |
| `NO_AVAILABLE_AGENT` | No eligible agent could be selected. |
| `AGENT_UNAVAILABLE` / `AGENT_OVERLOADED` | Manually selected agent does not satisfy eligibility/capacity. |
| `NOTIFICATION_NOT_RETRYABLE` | A retry was requested for a notification not in `FAILED`. |

## 3. Authentication and authorization

### 3.1 Registration and login

- Registration normalizes email to lowercase, checks uniqueness, hashes the password with bcryptjs (12 salt rounds), creates a `CUSTOMER` and associated `CustomerProfile`, and signs a JWT.
- The registration schema does not allow a user to choose an arbitrary role. Agent accounts are created through the administrator workflow.
- Login finds the user by normalized email, compares the submitted password with the stored bcrypt hash, and signs a JWT on success.
- The JWT payload contains `sub`, `email`, and `role`. The token is set in the `access_token` cookie; it is not returned as a JSON token field.
- `GET /api/auth/me` reads the verified subject and retrieves the current public user/profile data.

### 3.2 Cookie and request authorization

| Environment | Cookie behavior |
| --- | --- |
| Development/test | `httpOnly: true`, `secure: false`, `sameSite: lax`, path `/`. |
| Production | `httpOnly: true`, `secure: true`, `sameSite: none`, path `/`. |

The browser's Axios client sends credentials to the API. The Express CORS configuration allows configured origins, local development origins, and HTTPS Vercel origins with credentials enabled.

### 3.3 Role and ownership enforcement

- Route middleware restricts administrative assignment/configuration operations.
- Customer order lists are filtered to the authenticated customer ID.
- Agent order lists are filtered to the agent profile belonging to the authenticated user.
- Order detail access checks customer ownership or the agent's assignment to that order.
- When an admin creates an order, the controller requires an explicit target customer. A customer cannot choose a different `customerId`.

## 4. Data model

The Prisma schema is authoritative. The diagram below focuses on the main domain relationships; scalar fields and indexes are summarized afterward.

```mermaid
erDiagram
  USER ||--o| CUSTOMER_PROFILE : has
  USER ||--o| AGENT_PROFILE : has
  USER ||--o{ ORDER : creates
  USER ||--o{ NOTIFICATION : receives
  USER ||--o{ ORDER_STATUS_HISTORY : acts
  USER ||--o{ RESCHEDULE_REQUEST : requests
  ZONE ||--o{ ZONE_AREA : contains
  ZONE ||--o{ AGENT_PROFILE : current_zone
  ZONE ||--o{ ORDER : pickup_zone
  ZONE ||--o{ ORDER : drop_zone
  AGENT_PROFILE ||--o{ ORDER : assigned_to
  AGENT_PROFILE ||--o{ AGENT_LOCATION : samples
  AGENT_PROFILE ||--o{ DELIVERY_ATTEMPT : performs
  ORDER ||--o{ ORDER_STATUS_HISTORY : records
  ORDER ||--o{ DELIVERY_ATTEMPT : attempts
  ORDER ||--o{ RESCHEDULE_REQUEST : reschedules
  ORDER ||--o{ NOTIFICATION : triggers
  ZONE ||--o{ RATE_CARD : source_or_destination

  USER {
    string id PK
    string name
    string email UK
    string passwordHash
    enum role
  }
  CUSTOMER_PROFILE {
    string id PK
    string userId FK
    string address
    string city
    string pincode
  }
  AGENT_PROFILE {
    string id PK
    string userId FK
    enum status
    boolean isAvailable
    float currentLatitude
    float currentLongitude
    string currentZoneId FK
    datetime locationUpdatedAt
    int maxActiveOrders
  }
  ZONE {
    string id PK
    string code UK
    string name
    boolean active
    float centroidLat
    float centroidLng
  }
  ZONE_AREA {
    string id PK
    string zoneId FK
    string pincode
    string areaName
    string city
    float latitude
    float longitude
  }
  RATE_CARD {
    string id PK
    enum orderType
    enum rateScope
    string sourceZoneId FK
    string destinationZoneId FK
    decimal baseRate
    decimal perKgRate
    decimal minimumChargeableWeight
    int volumetricDivisor
    decimal codSurcharge
    boolean isFallback
    boolean active
  }
  ORDER {
    string id PK
    string orderNumber UK
    string customerId FK
    string assignedAgentId FK
    string pickupZoneId FK
    string dropZoneId FK
    decimal actualWeight
    decimal volumetricWeight
    decimal billableWeight
    decimal totalCharge
    enum orderType
    enum paymentType
    enum status
  }
  ORDER_STATUS_HISTORY {
    string id PK
    string orderId FK
    string actorId FK
    enum status
    datetime timestamp
    json metadata
  }
  DELIVERY_ATTEMPT {
    string id PK
    string orderId FK
    string agentId FK
    int attemptNumber
    enum status
    enum reason
    datetime rescheduledDate
  }
  RESCHEDULE_REQUEST {
    string id PK
    string orderId FK
    string requestedById FK
    datetime previousDate
    datetime newDate
  }
  AGENT_LOCATION {
    string id PK
    string agentId FK
    float latitude
    float longitude
    datetime recordedAt
  }
  NOTIFICATION {
    string id PK
    string userId FK
    string orderId FK
    enum channel
    enum eventType
    enum status
    string recipient
    string providerMessageId
    string errorMessage
  }
```

### 4.1 Entity notes

| Entity | Implementation details |
| --- | --- |
| `User` | Unique email, bcrypt password hash, and `CUSTOMER`, `AGENT`, or `ADMIN` role. |
| `CustomerProfile` | Optional customer address, city, and pincode; one-to-one with user. |
| `AgentProfile` | Availability state, current location, current zone, last location timestamp, and maximum active-order capacity. |
| `Zone` | Admin-managed zone code, active flag, and optional centroid coordinates. |
| `ZoneArea` | Pincode/locality rows that map to a zone; indexed by pincode, area name, and zone ID. |
| `RateCard` | Decimal rates, order type, rate scope, optional source/destination zones, COD surcharge, and fallback flag. |
| `Order` | Shipment facts, zone IDs, assigned agent, status, scheduled date, and snapshotted charge/weight fields. |
| `OrderStatusHistory` | Status event, actor, timestamp, note, and optional JSON metadata; timeline retrieval is ordered by timestamp. |
| `DeliveryAttempt` | One record per failure, reschedule, or success attempt. |
| `RescheduleRequest` | Who requested the reschedule, previous date, new date, and note. |
| `AgentLocation` | Historical coordinate sample for an agent. Current coordinates are also stored on `AgentProfile` for selection. |
| `Notification` | Recipient, event, channel, body, provider message ID, status, and failure message. Current dispatch writes the `EMAIL` channel. |

**Schema detail:** `Order.rateCardId` is stored as a nullable scalar in the current Prisma model; it is not declared as a Prisma relation to `RateCard`. Order charge fields are copied from the selected quote so later rate-card edits do not rewrite a historical order's displayed price.

## 5. Pricing and zone-resolution logic

### 5.1 Zone resolution

Implementation: `ZoneResolutionService.resolve` and the `zone-match` / geo utility functions.

1. Normalize the supplied pincode; if absent, try to extract a six-digit pincode from the address.
2. Query `ZoneArea` rows for that pincode whose parent `Zone` is active.
3. If no active mapping exists, return `ZONE_UNRESOLVED`.
4. If the pincode maps to more than one distinct active zone, reject it as ambiguous.
5. Prefer a mapped area name that appears in the normalized address; otherwise use the first mapping.
6. Compare address locality text with all active mapped localities. If a named locality belongs to another zone, return `ADDRESS_PINCODE_MISMATCH`.
7. Resolve coordinates in this order: coordinates supplied in the request, area coordinates, then zone centroid.

The returned resolution method is `PINCODE`. Nominatim is not called by this zone-resolution path.

### 5.2 Pricing formula

Implementation: `PricingService.quote` and `backend/src/lib/pricing.ts`.

Let dimensions be in centimetres and the selected card's volumetric divisor be (D).

```text
volumetricWeight = (length × breadth × height) / D
billableWeight   = max(actualWeight, volumetricWeight, minimumChargeableWeight)
shippingCharge   = baseRate + (billableWeight × perKgRate)
codSurcharge     = paymentType == COD ? card.codSurcharge : 0
totalCharge      = shippingCharge + codSurcharge
```

The implementation rounds volumetric and billable weight to three decimal places and money calculations to two decimal places.

### 5.3 Rate-card selection

The service first determines scope:

- `INTRA_ZONE` when pickup and drop resolve to the same zone ID.
- `INTER_ZONE` when they resolve to different zone IDs.

It filters to active cards matching both `orderType` and scope, then applies this precedence:

1. **Exact pair:** a non-fallback card whose source and destination zone IDs match the resolved pickup and drop zones.
2. **Fallback:** a fallback card with both zone IDs null for the same order type and scope.
3. **No match:** throw `MISSING_RATE_CARD`; the service does not invent a default amount.

The breakdown includes the selected card name and a `resolutionType` so the caller can see whether an exact pair or fallback was used.

### 5.4 Quote versus order creation

`POST /api/orders/preview-price` and `POST /api/orders` both invoke `PricingService.quote`. The create path recalculates the quote and stores the resulting `volumetricWeight`, `billableWeight`, `rateCardId`, base/per-kilogram rates, shipping, COD surcharge, and total charge on the `Order`.

This protects the persisted order from client-side charge tampering and from a stale quote whose inputs or rate-card configuration have changed before confirmation.

## 6. Automatic agent assignment

Implementation: `AssignmentService` and `backend/src/lib/assignment.ts`.

### 6.1 Eligibility

An agent is eligible only when all conditions are true:

- `isAvailable === true`
- `status === AVAILABLE`
- `activeOrderCount < maxActiveOrders`

The active-order count includes orders with statuses `ASSIGNED`, `PICKED_UP`, `IN_TRANSIT`, `OUT_FOR_DELIVERY`, and `RESCHEDULED`.

### 6.2 Selection procedure

```text
eligible = eligible agents sorted by agent ID
if eligible is empty:
    return no assignment

freshCandidates = eligible agents with finite coordinates
                  and locationUpdatedAt within staleThreshold

if pickup has finite coordinates and freshCandidates is not empty:
    calculate Haversine distance from each candidate to pickup
    choose the smallest distance (agent ID breaks a tie)
    reason = NEAREST_GEOGRAPHIC
else if pickup zone is known and a candidate belongs to that zone:
    choose the first candidate by agent ID
    reason = SAME_ZONE_FALLBACK
else:
    choose the first eligible agent by agent ID
    reason = ANY_AVAILABLE_FALLBACK
```

Default location freshness is five minutes (`300000 ms`), configurable using `LOCATION_STALE_THRESHOLD`.

### 6.3 Haversine distance

The helper uses Earth radius (R = 6371) km. For latitudes (phi_1, phi_2) and longitudes (lambda_1, lambda_2), converted to radians:

```text
a = sin²((φ2 - φ1)/2)
    + cos(φ1) × cos(φ2) × sin²((λ2 - λ1)/2)
c = 2 × atan2(sqrt(a), sqrt(1 - a))
distanceKm = R × c
```

This is straight-line great-circle distance. It does not represent road distance, travel time, traffic, or an optimized route.

### 6.4 Assignment persistence

After selection, the service:

1. Updates the order's `assignedAgentId` and sets status to `ASSIGNED`.
2. Marks the chosen agent `BUSY` and `isAvailable = false`.
3. Refreshes the previous agent's availability when the order moved to a different agent.
4. Appends an `ASSIGNED` history entry with the agent ID, selection reason, optional distance, location freshness, and whether the assignment was automatic.

Manual assignment uses the same availability and capacity checks. It records the reason as `ANY_AVAILABLE_FALLBACK` because manual selection is not ranked by the algorithm.

## 7. Order state machine and tracking

Implementation: `backend/src/lib/tracking.ts` and `TrackingService`.

### 7.1 Allowed transitions

```mermaid
stateDiagram-v2
  [*] --> CREATED
  CREATED --> ASSIGNED
  CREATED --> CANCELLED
  ASSIGNED --> PICKED_UP
  ASSIGNED --> CANCELLED
  PICKED_UP --> IN_TRANSIT
  PICKED_UP --> CANCELLED
  IN_TRANSIT --> OUT_FOR_DELIVERY
  OUT_FOR_DELIVERY --> DELIVERED
  OUT_FOR_DELIVERY --> FAILED
  FAILED --> RESCHEDULED
  FAILED --> CANCELLED
  RESCHEDULED --> ASSIGNED
  RESCHEDULED --> CANCELLED
  DELIVERED --> [*]
  CANCELLED --> [*]
```

Agent-only transitions are narrower:

```text
ASSIGNED → PICKED_UP → IN_TRANSIT → OUT_FOR_DELIVERY → DELIVERED | FAILED
```

An administrator can request an override to bypass the general transition graph. The service still rejects a no-op transition to the same status. Agents cannot use the admin override path.

### 7.2 History and attempts

- `OrderStatusHistory` is inserted by `appendHistory` and read in timestamp order by `getTimeline`.
- `TrackingService` exposes append/read history operations; no update/delete history method is implemented.
- Entering `FAILED` requires a failure reason and creates a `DeliveryAttempt` with status `FAILED`.
- Entering `DELIVERED` creates a separate `DeliveryAttempt` with status `SUCCESS`.
- A reschedule creates a `RescheduleRequest`, creates a `RESCHEDULED` attempt, changes the order to `RESCHEDULED`, clears its previous assigned agent, and appends a history row.

### 7.3 Failed-delivery recovery flow

```mermaid
sequenceDiagram
  actor Agent
  actor Customer
  participant API as Express API
  participant Order as OrderService
  participant Track as TrackingService
  participant Assign as AssignmentService
  participant DB as PostgreSQL
  participant Notify as NotificationService

  Agent->>API: POST status = FAILED + reason
  API->>Order: updateStatus(...)
  Order->>Track: changeStatus(...)
  Track->>DB: Update Order status
  Track->>DB: Insert FAILED DeliveryAttempt
  Track->>DB: Append FAILED history
  Order->>Notify: Send FAILED email event
  Order-->>API: Updated order

  Customer->>API: POST reschedule + new date
  API->>Order: reschedule(...)
  Order->>DB: Insert RescheduleRequest
  Order->>DB: Insert RESCHEDULED attempt
  Order->>DB: Set status RESCHEDULED and clear assigned agent
  Order->>DB: Append RESCHEDULED history
  Order->>Notify: Send RESCHEDULED email event
  Order->>Assign: Try auto-assignment
  alt An eligible agent is available
    Assign->>DB: Update order and agent
    Assign->>DB: Append ASSIGNED history
    Order->>Notify: Send ASSIGNED email event
  else No agent / assignment error
    Order->>Order: Log warning; keep rescheduled order
  end
  Order-->>API: Order and optional assignment
```

## 8. Notification dispatch

Implementation: `NotificationService` and `services/email`.

1. An order status is mapped to a `NotificationEventType`.
2. The service loads the order and customer, renders the event template, and creates a `Notification` row in `PENDING`.
3. `EmailService` delegates to an `EmailProvider`.
4. With a configured Resend API key, the Resend provider sends the message. In development without a key, the development provider logs it. In production without a key, the unconfigured provider returns a failure.
5. The notification row is updated to `SENT`, `LOGGED`, or `FAILED`; provider message ID and error text are stored when available.
6. Administrators can retry only a record whose current status is `FAILED`.

A provider failure is represented in notification state rather than as a successful delivery claim. The email dispatch is invoked after the order workflow has written its order state. The implementation does not use a durable message queue or transactional outbox.

## 9. Agent location handling

The agent profile stores the current latitude, longitude, current zone, and `locationUpdatedAt`. Separate `AgentLocation` rows retain location samples. The agent frontend obtains browser geolocation and sends updates through the agent API. The configured update interval defaults to 30 seconds; nearest-agent ranking uses the configured freshness threshold.

The admin map uses Leaflet and OpenStreetMap tiles to display available location data. Location sharing is near-real-time polling/browser reporting, not a persistent WebSocket stream.

## 10. Persistence and consistency boundaries

The Prisma schema uses PostgreSQL, string IDs generated with `cuid()`, enums for roles and workflow states, decimal columns for money and package weights, and indexes for common order, zone, and location lookups.

The order, history, delivery-attempt, assignment, agent-availability, and notification operations are currently separate Prisma calls. The relevant service flows do not enclose all related writes in `prisma.$transaction`. A process or database failure partway through a multi-step operation can therefore leave partial state. This is documented as a known consistency boundary, not hidden by the design diagrams.

Potential hardening work:

- Add transactions around status + attempt + history writes and around assignment + agent availability + history writes.
- Use optimistic concurrency or row-level locking to prevent two administrators from assigning the same available agent concurrently.
- Use a transactional outbox and worker queue for email retries and delivery.
- Add integration tests that exercise the complete workflow against PostgreSQL.

## 11. Test strategy and coverage

The current backend uses Vitest. Tests focus on pure logic, validation, and helper behavior, not full Express/PostgreSQL integration.

| Test area | Main behavior covered |
| --- | --- |
| Pricing | Volumetric and billable weight; intra/inter-zone; B2B/B2C; COD/prepaid; exact/fallback cards; missing-card behavior. |
| Assignment | Haversine ranking; eligibility; stale coordinates; same-zone and any-agent fallbacks. |
| Tracking | Allowed and invalid transitions; admin override; agent restrictions; failed-delivery recovery; append-only history interface. |
| Zone matching | Pincode normalization and address/locality conflict detection. |
| Validators and auth | Registration role restrictions, input constraints, cookie expiry behavior. |
| Notifications | Email template subjects and bodies for order events. |

Run the current test suite from the repository root:

```bash
npm test
```

The unit tests do not prove database constraints, race behavior, cookie behavior in a real cross-origin browser, or third-party email delivery. Those require integration or end-to-end tests.

## 12. Implementation references

- `backend/src/services/order.service.ts`
- `backend/src/services/pricing.service.ts`
- `backend/src/services/zone-resolution.service.ts`
- `backend/src/services/assignment.service.ts`
- `backend/src/services/tracking.service.ts`
- `backend/src/services/notification.service.ts`
- `backend/src/services/auth.service.ts`
- `backend/src/lib/pricing.ts`
- `backend/src/lib/assignment.ts`
- `backend/src/lib/tracking.ts`
- `backend/prisma/schema.prisma`
