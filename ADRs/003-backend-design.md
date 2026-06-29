# ADR 003: Backend Architecture & API Design

## Status
Proposed

## Context
The backend must handle high-concurrency events (real-time order updates) while maintaining strict consistency for financial transactions (revenue splits). As we move from Cuttack to Bhubaneswar, the load will increase exponentially.

## Decision
Implement a **Modular Monolith deployed via Serverless Functions**, transitioning to Microservices later.

### Phase 1: The Lean Modular Monolith (Supabase / Edge Functions)
Instead of one giant server, we will organize our code by domain (Orders, Users, Payments, Inventory) within a Supabase project.
*   **Logic Layer:** All heavy lifting resides in **Supabase Edge Functions** (Deno-based). These are globally distributed and scale automatically per request. This keeps cost at $0 when there are no orders.
*   **Communication Pattern:** Client-to-API via RESTful endpoints. Real-time status updates (e.g., "Collector has arrived") handled via **WebSockets/Realtime subscriptions** provided by Supabase.
*   **Authentication:** Handled entirely by Supabase Auth (JWT-based). We avoid building custom auth systems to ensure security compliance from Day 1.

### Phase 2: Transition to Dedicated Services
As specific domains become more demanding (e.g., the Location Tracking service or Payment Settlement engine), they will be extracted into standalone Docker containers running on AWS Fargate.
*   This prevents a spike in "Location Updates" from slowing down "Payment Processing."

## Implementation Guidelines for Developers
1.  **Domain Isolation:** No table should be joined directly between two different modules if it can be avoided. Use IDs as references only. This makes splitting them into microservices easier later.
2.  **Statelessness:** Business logic functions MUST NOT store local session state. Every function must receive all necessary info from the JWT/Request body. This allows infinite horizontal scaling.
3.  **Idempotency:** ALL payment and order assignment functions MUST be idempotent. If a network error occurs and the client retries, the system must not charge the customer twice or assign two collectors to one order.

## Consequences
* **Pros:** Near-zero idle cost; automatic scaling; rapid deployment (deploy individual functions without restarting a whole server).
* **Cons:** Requires disciplined modularity; debugging cross-function flows can be slightly harder than in a traditional monolith.
