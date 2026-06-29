# ADR 002: Frontend Technology Stack

## Status
Proposed

## Context
We need three distinct user interfaces:
1. Customer App (Mobile - High frequency usage, location tracking required).
2. Collector App (Mobile - Critical real-time notifications, GPS, offline capability).
3. Admin/Lab Web Portals (Desktop/Tablet - Data intensive, dashboard focused).

Developing separate native apps for Android and iOS would double development time and maintenance costs during the critical Cuttack launch phase.

## Decision
Adopt a **Cross-Platform Single Codebase Strategy** using **Flutter**.

### Rationales
*   **Unified Logic:** Shared business logic (pricing calculations, state management) across both mobile apps reduces bugs and speeds up feature parity.
*   **High Performance:** Flutter provides near-native performance via its Skia rendering engine, which is vital for smooth map interactions and real-time tracking.
*   **Rapid Prototyping:** Fast Hot Reload allows us to iterate on UI designs based on feedback from early users in Cuttack almost instantly.
*   **Deployment Efficiency:** A single team of developers can maintain the entire frontend ecosystem.

### Component Breakdown
*   **Mobile Apps (Customer & Collector):** Built with Flutter. Uses `google_maps_flutter` for navigation/tracking and `firebase_messaging` for push notifications.
*   **Admin/Partner Dashboards:** Built with **React.js + Tailwind CSS**. While React could do mobile (via web), these are primarily desktop experiences requiring complex data tables and charts. Using React here allows us to leverage a massive library of professional admin templates and charting tools (Recharts/Chart.js).

## Consequences
* **Pros:** Lower headcount needed; consistent UX across devices; extremely fast iteration cycle.
* **Cons:** Slightly larger app binary size compared to pure native; requires careful handling of platform-specific features like background geolocation through plugins.
