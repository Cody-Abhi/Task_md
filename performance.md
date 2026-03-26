# SafeStay Performance & Optimization Strategy

This document defines the technical constraints and optimization logic required to ensure **SafeStay** remains lightning-fast and operational on the world's weakest networks and oldest devices during a crisis.

---

## 1. Speed as a Safety Feature
In an emergency, every millisecond of delay represents increased risk. Performance isn't just "UX luxury"—it is the foundation of platform reliability.
- **Goal**: Zero "Spinner" states on critical SOS actions.
- **Metric**: The time from "App Open" to "SOS Trigger Ready" must be the shortest path possible.

---

## 2. Theoretical Performance Budget

SafeStay operates under strict architectural limits to prevent "Feature Bloat."

| Metric | Target | Rationale |
| :--- | :--- | :--- |
| **Initial Load (FCP)** | $< 1.5$ Seconds | Must load fast even on spotty 3G/hotel Wi-Fi. |
| **Interaction (FID)** | $< 100$ ms | Every button tap must feel instantaneous. |
| **Total Bundle Size** | $< 250$ KB | Minimized footprint for fast parsing on low-end CPUs. |
| **Lighthouse Score** | $95+$ | High baseline for accessibility, SEO, and speed. |

---

## 3. Frontend & Rendering Optimization

- **Route-Based Code Splitting**: Only load the "Guest SOS" code for guests and "Staff Dashboard" code for staff.
- **Skeleton Architecture**: Use static CSS placeholders for the map and dashboard grid to prevent layout shifts.
- **Asset Triage**: Use high-compression WebP for hotel floorplans and SVGs for all UI icons.
- **Virtualization**: Use `react-window` or equivalent for the Staff Activity Feed to handle thousands of logs without crashing the browser.

---

## 4. Firestore & Data Efficiency

- **Lazy Listeners**: Only start the Google Maps location listener *after* an alert is accepted.
- **Data Pruning**: Dashboard queries are capped to the last 24 hours of data. Archived alerts are fetched on-demand.
- **Local Persistence**: Enable Firestore `enablePersistence()` to allow the app to boot using "Cache-First" data while the network connects.

---

## 5. Network & Offline Resilience

- **Service Worker (PWA)**: Aggressive caching of `index.html`, `main.css`, and core Logic.
- **Prefetching**: High-probability routes (like the "Safety Tips" page) are prefetched in the background while the user is idle.
- **Payload Minimization**: Use short keys in Firestore (e.g., `at` instead of `alertTimestamp`) to reduce the bytes sent over the wire during large updates.

---

## 6. Monitoring & Validation

- **Lighthouse CI**: Run a performance audit on every pull request.
- **Real-User Metrics (RUM)**: Log `TBT` (Total Blocking Time) to Firestore to identify which hotel wings have the worst Wi-Fi performance.
- **Stress-Testing**: Simulate 100 concurrent SOS alerts to ensure the Staff Dashboard doesn't lag.

---

## 7. Performance Trade-offs

| Feature | Trade-off | SafeStay Decision |
| :--- | :--- | :--- |
| **Animations** | Depth vs Speed | Use CSS-only animations; disable heavy JS particles. |
| **Map Resolution**| High Def vs Load | Use low-res base map with "Sentinel Blue" overlays. |
| **Data Sync** | Real-time vs Battery| 1s sync for Active Emergencies; 15s for Passive Staff. |

---

## 8. Edge Cases

- **"Hotel Dead-Zone" (2G)**: If the network drops below 50kbps, the app disables the Google Map and switches to a "Text-Only Navigation" mode.
- **CPU Throttling**: If the device is in "Low Power Mode," heavy glassmorphism blurs are auto-disabled to maintain 60fps.

---

## 9. Validation Checklist ✅

- [x] Initial Load $<1.5$s target set.
- [x] Bundle size constraint ($<250$KB) established.
- [x] Code-splitting and Skeleton UI logic mapped.
- [x] Cache-first Service Worker strategy verified.
- [x] Performance Monitoring (Lighthouse CI) plan set.
- [x] Low-network fallback (Text-only) identified.
- [x] Animation trade-off (CSS-only) confirmed.
