# SafeStay Staff Advanced Control Design

This document defines the high-density management and filtering layer for the **SafeStay Staff Dashboard**, ensuring responders can handle multiple concurrent incidents with precision.

---

## 1. Intelligence-Driven Search Subsystem

- **Targets**: `roomNumber`, `incidentType`.
- **Logic**: 
  - **Instant Filtering**: As the user types, the Floor Grid and Alert List hide non-matching items.
  - **Debounce**: 300ms delay on string matching to ensure UI fluidity.
- **UI**: Monospaced Input field with a "Search Room..." placeholder.

---

## 2. Multi-Parameter Filter Engine

- **Dimensions**:
  - **Floor**: All Floors | Floor 1 | Floor 2 | Floor 3 | Floor 4.
  - **Category**: Fire | Medical | Security | Other.
  - **Status**: Pending (New) | Assigned (Active) | Resolved (History).
- **Persistent State**: Active filters are highlighted with a glowing "Sentinel" blue border.
- **Logic**: Filters are additive (e.g., "Floor 3" + "Fire" -> shows only fire incidents on floor 3).

---

## 3. High-Density Alert List View

For mass-management, the dashboard switches from the "Grid" to a "List" view:

| Field | Visual / Data |
| :--- | :--- |
| **Room** | Large Monospaced Bold text (e.g., **304**). |
| **Type** | Colored Badge (Red/Yellow/Green). |
| **Timer** | Real-time elapsed counter (starts from `createdAt`). |
| **Responder** | Avatar + Name (or "UNASSIGNED" in flickering grey). |
| **Action** | "Quick Accept" or "Focus Modal" icon. |

---

## 4. Multi-Staff Assignment Logic

- **The "Claim" Protocol**:
  1. Staff clicks `[Accept]`.
  2. Frontend sends atomic update: `{ status: 'assigned', staffId: auth.uid, assignedAt: serverTimestamp() }`.
- **Identity Display**:
  - The Room Tile/List-item replaces the generic "Pulse" with the staff member's profile circle.
  - Tooltip: "Handled by [Name]".

---

## 5. Priority Sorting Engine

- **Default Sort**: `status (pending first)` -> `priority (Red -> Yellow -> Green)` -> `time (Oldest first)`.
- **Logic**: Older pending alerts "percolate" to the top of the list to prevent dispatch abandonment.

---

## 6. Performance & UX Enhancements

- **Query Limits**: The dashboard listener restricts to 50 active alerts to prevent Firestore usage spikes.
- **Subtle Transitions**: List items move with a `layout` animation (Framer Motion style) when their sort-order changes.
- **Empty Search State**: "No active alerts matching your search. Monitor All Floors."

---

## 7. Validation Checklist ✅

- [x] Debounced instant search logic (Room/Type) defined.
- [x] Additive multi-parameter filters (Floor/Type/Status) mapped.
- [x] High-density tabular Alert List View designed.
- [x] Atomic "Claim" assignment logic and staff identity display mapped.
- [x] Priority-based sorting engine (Pending/Priority/Time) established.
- [x] 50-item query limit and layout animations defined.
- [x] Final Staff Advanced Control Design artifact finalized.
