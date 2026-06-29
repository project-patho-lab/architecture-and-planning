# ADR 001: Development Strategy - Incremental Scaling (Cuttack to Pan-India)

## Status
Proposed

## Context
We are launching an on-demand pathology collection service starting in Cuttack. We face two conflicting requirements:
1. **Immediate Constraint:** Minimize infrastructure costs and development overhead during the pilot phase.
2. **Future Requirement:** High availability, massive scalability for expansion (Bhubaneswar and beyond), and easy migration between cloud providers.

## Decision
We will adopt an **Incremental Abstraction Strategy**. Instead of building complex microservices immediately, we will use a Backend-as-a-Service (BaaS) model for the Pilot, while enforcing strict modularity in the code to facilitate future migration.

### Phase 1: The Lean Pilot (Cuttack)
*   **Architecture Style:** Monolithic Backend via BaaS (Supabase).
*   **Primary Goal:** Product-Market Fit (PMF) validation.
*   **Tech Stack:** Flutter (Mobile), Supabase (Auth, DB, Realtime), Razorpay (Payments).
*   **Risk Mitigation:** All business logic should reside in "Edge Functions" rather than being embedded directly in frontend clients to prevent vendor lock-in at the logic layer.

### Phase 2: Regional Expansion (Bhubaneswar + Tier 2 Cities)
*   **Architecture Style:** Modular Monolith / Macro-services.
*   **Primary Goal:** Operational efficiency and performance optimization.
*   **Migration Path:** Move heavy compute tasks from Edge Functions to dedicated containerized services (Docker/AWS ECS) while keeping the core database managed by RDS.

### Phase 3: Full Scale (National)
*   **Architecture Style:** Microservices.
*   **Primary Goal:** Extreme scale and independent deployment cycles.
*   **Tech Stack:** Kubernetes (EKS/GKE), Kafka (Event streaming for real-time tracking), PostgreSQL (Distributed).

## Consequences
* **Pros:** Extremely low entry cost; rapid time-to-market; minimal DevOps required initially.
* **Cons:** Higher unit cost per user compared to self-managed infra once volume is huge; requires disciplined coding to avoid deep coupling with BaaS proprietary features.
