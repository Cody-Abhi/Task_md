# SafeStay Guest Live Staff Tracking

This document defines the real-time geolocation and responder visualization system for the **SafeStay Guest PWA**, providing guests with live visual confirmation of help's arrival.

---

## 1. Real-Time Tracking Architecture

- **Data Source**: Firestore `staffLocations` collection.
- **Listener**: `onSnapshot` query filtered by `status: 'active'`.
- **Logic**: 
  1. Capture all nearby staff coordinates.
  2. Identify the `assignedStaffId` from the active `alert` document.
  3. Map staff IDs to marker instances on the Google Map.

---

## 2. Marker Logic & Assigned Responder Highlight

### Responders (General):
- **Visual**: Simple Green pulsing dots.
- **Icon**: Small "person" glyph with a circular halo.

### Assigned Responder (The "Sentinel"):
- **Visual**: Larger Green icon with a **High-Intensity Glow** (#34C759 shadow).
- **Label**: Floating text: "YOUR RESPONDER".
- **Behavior**: Stays on top of all other markers (highest z-index).

---

## 3. Dynamic Route & ETA Recalculation

- **Route Logic**:
  - Automatically update the Polyline path every time the assigned responder's `staffLocation` changes by > 5 meters.
  - Use `google.maps.geometry.spherical.computeDistanceBetween` for direct-line distance.
- **ETA Calculation**:
  - `ETA = (Distance / AverageResponderSpeed) + Buffer`.
  - **Buffer**: 30 seconds for obstacles/turns.
  - **Display**: "Arriving in ~[X] mins" (Floating pill above the responder).

---

## 4. UX Behavior: Map Focus & Interaction

- **Focus Mode**: If a responder is assigned, the map automatically zooms to fit both the **User** and the **Responder** (`map.fitBounds()`).
- **Manual Control**: If the user pans away, show a "Retrack Responder" button overlay.
- **Details**: Tapping a staff marker opens a mini-card: "[Name] - Security Officer".

---

## 5. Performance & Resource Optimization

- **Throttling**: Firestore updates to the UI are throttled to **once every 2 seconds** using a local state buffer.
- **Re-rendering**: Use `React.memo` for Marker components to prevent full map re-draws on every location tick.
- **Dead Reckoning**: Use CSS transitions (`transition: all 2s linear`) on marker objects to provide a smooth "sliding" effect between coordinate updates.

---

## 6. Edge Cases & Mitigations

| Scenario | UX Mitigation |
| :--- | :--- |
| **No Staff Assigned** | Hide the ETA pill; show "Searching for nearest responder..." |
| **Location Unavailable** | Gray out the staff marker; show "Lost connection to responder location." |
| **Delayed Updates** | If `updatedAt` > 15s ago, show status: "Last seen 15s ago". |
| **Responder Overlap** | Cluster markers if > 3 staff are in the same 5m radius. |

---

## 7. Validation Checklist ✅

- [x] Firestore 'staffLocations' real-time listener logic defined.
- [x] General vs Assigned responder marker UI designed.
- [x] Assigned Responder Glow and "Your Responder" label established.
- [x] Dynamic Polyline and distance-based ETA recalculation mapped.
- [x] "FitBounds" zoom focus and "Retrack" button UX defined.
- [x] 2-second update throttling and CSS-linear interpolation established.
- [x] "Lost Connection" and "Searching..." edge cases mitigated.
- [x] Final Guest Live Staff Tracking design artifact finalized.
