# SafeStay Staff Tracking & Map Integration

This document defines the spatial coordination engine for the **SafeStay Staff Dashboard**, enabling real-time visualization of team members and active emergency signals.

---

## 1. Staff Geolocation & Sync Engine

- **Mechanism**: `navigator.geolocation.watchPosition` on the Staff Dashboard client.
- **Sync Frequency**: Throttled to **once every 5 seconds** (or on 5m displacement) to balance accuracy and Firestore write costs.
- **Write Path**: Updates the responder's document in `staffLocations/{staffId}`.
- **Fields**: `location (geopoint)`, `lastActive (timestamp)`, `status (online/responding)`.

---

## 2. Global Map Integration (GIS View)

- **Platform**: Google Maps JavaScript API.
- **Visual Style**: "Dark Sentinel" High-Contrast mode (Grey/Black/Neon-Blue) for maximum visibility of indicators.
- **Placement**: Right-side persistent drawer (collapsible) in the Dashboard Command Center.

---

## 3. Real-Time Marker System

### Staff Markers (Responders):
- **Blue Dot**: Represents an online responder.
- **Icon**: Small "Protector" glyph with a direction indicator (if heading is available).
- **Label**: Staff First Name (e.g., "Officer John").

### Alert Markers (Emergencies):
- **Pulsing Circle**:
  - **Red**: Fire 
  - **Yellow**: Security
  - **Green**: Medical
- **Behavior**: Pulses faster as "Elapsed Time" increases beyond 2 minutes.

---

## 4. Assigned Responder Highlight & Linkage

- **Visual Connection**: A dotted white line connecting the **Assigned Staff Marker** to the **Active Alert Marker**.
- **The "High-Glow" State**: The assigned responder's marker increases in size and starts a synchronized pulse with the alert.
- **UX Goal**: Allow a supervisor to see *exactly* which officer is handling which room at a glance.

---

## 5. Interaction & Focus UX

- **Auto-Zoom**: Clicking an alert in the list view automatically pans the map to that location (`map.panTo()`) and sets zoom to level 18 (Street/Building level).
- **Detail Peek**: Clicking a Staff Marker shows: "Status: Responding | Battery: 85% | Dist. to Alert: 120m".

---

## 6. Performance & Scale Optimization

- **Listener Throttling**: Use `onSnapshot` with a local `Map` object to update only those markers that have moved, rather than re-clearing the entire map.
- **Coordinate Interpolation**: Smooth marker movement using a basic `requestAnimationFrame` loop between raw lat/lng points (prevents "teleporting" look).

---

## 7. Edge Cases & Reliability

| Scenario | Mitigation Strategy |
| :--- | :--- |
| **No Staff Online** | Show "Sentinel Patrol" map mode (Static exits + Active Alerts only). |
| **Location Unavailable** | Gray out the staff ID; show "GPS Signal Lost" warning. |
| **Delayed Sync** | Mark markers with > 30s latency as "Stationary/Unknown". |
| **Marker Overlap** | Use marker clustering for overlapping responders in a single room. |

---

## 8. Validation Checklist ✅

- [x] Staff Geolocation (watchPosition) & Sync engine logic mapped.
- [x] Google Maps "Dark Sentinel" display panel integrated.
- [x] Multi-color Alert Markers (Fire/Medical/Security) designed.
- [x] Assigned Staff "Dotted-Line" linkage and Glow highlight mapped.
- [x] Pan-to-Alert and Detail Peek interaction established.
- [x] 5-second write throttling and coordinate interpolation logic mapped.
- [x] "GPS Lost" and "Stationary" latency edge cases mitigated.
- [x] Final Staff Tracking & Map Design artifact finalized.
