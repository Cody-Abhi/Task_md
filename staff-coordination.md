# SafeStay Staff Coordination Tools Design

This document defines the high-level coordination and internal operational tools for the **SafeStay Staff Dashboard**, ensuring the response team acts as a unified force.

---

## 1. "Pulse Broadcast" System (All-Staff Commands)

- **Purpose**: Rapid dissemination of orders or building-wide status updates to all responders.
- **Mechanism**: Writes a high-priority document to `broadcasts/` collection.
- **Frontend Trigger**: Staff devices (PWA) receive a full-screen "Command Alert" overlay with haptic feedback.
- **Use Case**: "Evacuate North Wing immediately" or "All units rally at Lobby."

---

## 2. "Tactical Chat" (Internal Coordination)

- **Channel**: A dedicated staff-only chat stream linked to each active incident.
- **Feature**: Separate from the guest-staff chat. Responders can discuss strategy, medical details, or backup requirements privately.
- **Visual**: A "Tactical" tab in the Incident Detail Modal with a high-contrast dark-mode theme.

---

## 3. Dynamic Staff Status Panel

- **Components**:
  - **Online/Offline Toggle**: Staff must manually "Go Active" to be tracked and assigned.
  - **Identity Card**: Name, Profile Image, Current Assignment (Room #), and Battery Status.
- **Availability Hierarchy**: Sorted by `Available` -> `Busy (Responding)` -> `Away`.

---

## 4. Geometry-Based ETA Calculation

- **Logic**: Simple Euclidean or Haversine distance calculation between `staffLocations` and `alertLocation` (Room Geopoint).
- **Update Frequency**: Calculated every 10 seconds while an alert is active.
- **Display**: "ETA: 45s (Officer John)" shown on the Guest PWA status screen.

---

## 5. Operational Privacy "Shutter"

- **Constraint**: Staff location tracking (`watchPosition`) is **only** written to Firestore when:
  1. The staff member is "Active" in the dashboard.
  2. There is at least one "Pending" or "Assigned" alert.
- **User Guarantee**: "Location tracking is active for emergency response only."

---

## 6. Incident Data Export (Post-Crisis Audit)

- **Trigger**: `[Export CSV]` button in the Analytics panel.
- **Data Schema**: `IncidentID, Type, TriggeredAt, AcceptedAt, Responder, ResolvedAt, TotalDuration`.
- **Purpose**: Legal compliance and performance review (Production KPI tracking).

---

## 7. Edge Case Management

| Challenge | Response Strategy |
| :--- | :--- |
| **No Staff Online** | Trigger "Automated Dispatch Warning" - notify hotel management via SMS/Call. |
| **Conflicting Assignment** | Atomically verify `staffId` before writing "Resolved" status. |
| **Network Latency** | Use Firestore `includeMetadataChanges` to show "Stale Data" warning on ETA. |

---

## 8. Validation Checklist ✅

- [x] 'Pulse Broadcast' system and full-screen overlay logic defined.
- [x] 'Tactical Chat' internal private channel designed.
- [x] Staff List panel and availability hierarchy established.
- [x] Geometry-based ETA (Dist/Speed) logic mapped.
- [x] Operational Privacy Shutter constraints defined.
- [x] CSV Export schema for post-crisis auditing designed.
- [x] Stale data and "No Staff Online" edge cases mitigated.
- [x] Final Staff Coordination Tools Design artifact finalized.
