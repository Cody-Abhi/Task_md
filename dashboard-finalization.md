# SafeStay Staff Dashboard Finalization

This document defines the final hardening and optimization layer for the **SafeStay Staff Dashboard**, ensuring it is high-performance, secure, and ready for deployment.

---

## 1. Performance Optimization Plan

- **Firestore Listener Optimization**:
  - Always detach listeners on component unmount (`useEffect` cleanup).
  - Use `where` clauses to limit snapshots to active/pending alerts only.
- **Render Control**:
  - Implement `React.memo` for the Floor Grid and Room Tiles to prevent cascading re-renders during location updates.
  - **Debounce**: 300ms for search; 5s for geolocation sync.
- **Data Pruning**: Auto-archive resolved alerts older than 24 hours to keep the UI lightweight.

---

## 2. Security & RBAC Checklist (Critical)

- **Staff-Only Barrier**:
  - Redirect non-authenticated users to `/login`.
  - Validate `claims.role == 'staff'` in the frontend auth state.
- **Firestore Rules Validation**:
  - `allow read, write: if request.auth.token.role == 'staff'` for `staffLocations` and `alerts`.
  - `allow read: if request.auth != null` for `safeExits`.
- **API Lockdown**: Restrict Google Maps API keys to the dashboard domain only.

---

## 3. UI Consistency & Aesthetics

- **Global Tokens**: All components must use [safe_stay_design_system.md](file:///C:/Users/gg/.gemini/antigravity/brain/d550f364-96fc-4506-87e6-a1599d37595f/safe_stay_design_system.md) variables (Blur: 12px, Glass: rgba(255,255,255,0.05)).
- **Transitions**: Global `300ms ease-in-out` for all modal slides and list animations.
- **Skeleton UI**: Pulsing grey glass placeholders for:
  - Room Tile Grid.
  - Activity Feed events.
  - Map Panel (shimmer state).

---

## 4. Responsive & Tablet Strategy

- **Primary Device**: iPad/Tablet (Landscape).
- **Tablet Layout**: Sidebar (Left) | Grid/List (Center) | Map (Right - Collapsible).
- **Mobile Fallback**:
  - Hide the Map Panel to save screen real estate.
  - Sidebar collapses to a bottom "Tab Bar" for 1-handed thumb navigation.

---

## 5. Deployment Readiness

- **Hosting Path**: `safestay.app/staff`.
- **Build Target**: Vite production bundle with tree-shaking enabled.
- **Environment Variables**: `VITE_FIREBASE_API_KEY`, `VITE_MAPS_API_KEY` (Prod-restricted).

---

## 6. Final Validation Testing

| Test Category | Protocol |
| :--- | :--- |
| **Multi-User Sync** | 3 Staff members claim different alerts simultaneously. |
| **RBAC Violation** | Guest user attempts to access `/staff`. |
| **Network Failure** | Simulate "Offline" mode; verify Error Boundary and Toast warnings. |
| **Load Test** | simulate 50 active room alerts; verify Grid scroll performance. |

---

## 7. Validation Checklist ✅

- [x] Firestore listener cleanup and render optimization plan defined.
- [x] RBAC (Staff-only) and API key restriction checklist established.
- [x] Skeleton UI and 300ms transition polish mapped.
- [x] Tablet-first layout and Mobile fallback strategy defined.
- [x] Deployment host path and environment vars identified.
- [x] Multi-user and multi-alert "Stress Test" protocols established.
- [x] Final Staff Dashboard Finalization artifact finalized.
