# SafeStay System Integration Design

This document defines the real-time connective tissue and operational flows between the **Guest PWA**, **Staff Dashboard**, and the **Firebase Backend**, ensuring a bulletproof, unified emergency response platform.

---

## 1. Unified Real-Time Listener Architecture

| Entity | Listener (Guest) | Listener (Staff) | Logic Trigger |
| :--- | :--- | :--- | :--- |
| **Alerts** | `onSnapshot` (Specific Room) | `onSnapshot` (All Active) | Trigger UI Red/Pulse animations. |
| **Messages** | `onSnapshot` (Alert Context) | `onSnapshot` (Alert Context) | Auto-scroll to bottom; play "Ping". |
| **StaffLoc** | `onSnapshot` (Assigned UID) | `onSnapshot` (All Online) | Update Map markers + interpolate position. |

---

## 2. End-to-End Flow: Trigger-to-Resolution

1. **SOS Trigger (Guest)**: `alerts.add()` -> Firestore triggers `onNewAlert` Cloud Function.
2. **Notification (Staff)**: Cloud Function sends FCM Push + Dashboard Listener pings.
3. **Claim (Staff)**: Responder clicks "Accept" -> `alerts.update({ status: 'assigned' })`.
4. **Transition (Guest)**: Guest UI shifts from "Sending..." to "Help Arriving (ETA: 45s)".
5. **Engagement**: Real-time Chat & Live Map Tracking active.
6. **Resolution (Staff)**: Responder clicks "Resolve" -> `alerts.update({ status: 'resolved' })`.
7. **Closure (Guest)**: Guest UI shows "All Clear" summary; resets SOS button after 60s.

---

## 3. Offline Sync & Reconciliation

- **Strategy**: Firestore persistence enabled (`enablePersistence()`).
- **Conflict Resolution**: "Last writer wins" for message timestamps; "Client-side UID locking" for alert claims.
- **Queueing**: If offline during SOS, the Guest PWA caches the alert and syncs the millisecond connectivity is restored.

---

## 4. System-Wide Error Boundary Framework

- **Sentinel Fallback**: Every major component is wrapped in an Error Boundary.
- **Fail-Safe UI**: "Connectivity Interrupted. Retrying... (Emergency Phone: +1-800-SAFE)".
- **Toast Logic**:
  - `Error`: Critical red banner for failed SOS/Network loss.
  - `Success`: Green toast for chat messages sent.
  - `Warning`: Subtle orange for GPS accuracy drift.

---

## 5. Analytics & Rate Limiting

- **Analytics Events**:
  - `sos_triggered`: Tracks room # and alert type.
  - `response_time`: `acceptedAt - triggeredAt` (Stored in Resolved doc).
- **Rate Limiting**: 
  - Max 1 SOS per Guest UID every 5 minutes (prevents spam/pranks).
  - Throttled chat inputs (Max 10 messages per minute).

---

## 6. Firestore Usage Optimization

- **Composite Indices**: Optimized for `status: 'active' + floor: X`.
- **Query Limits**: Activity feed paginated at 20 events.
- **No-Op Guard**: Front-end checks if state actually changed before triggering expensive UI re-renders.

---

## 7. Validation Checklist ✅

- [x] Unified real-time listener architecture mapped.
- [x] End-to-end trigger-to-resolution lifecycle defined.
- [x] Offline-to-Online sync and claim reconciliation logic established.
- [x] 'Sentinel Fallback' Error Boundary and Fail-Safe UI designed.
- [x] Global Toast Notification feedback states defined.
- [x] Response-time analytics and anti-spam rate limiting established.
- [x] Firestore pagination and composite index strategy mapped.
- [x] Final System Integration design artifact finalized.
