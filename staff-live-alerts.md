# SafeStay Staff Alerts & Interaction Design

This document defines the real-time incident response engine for the **SafeStay Staff Dashboard**, enabling responders to detect, claim, and resolve emergencies with zero friction.

---

## 1. Real-Time Alert Engine (Firestore)

- **Source**: Firestore `alerts` collection.
- **Listener**: `onSnapshot` query where `status != 'resolved'`.
- **Logic**:
  - New document added -> Trigger System Sound (High Priority).
  - Document modified -> Re-render the specific Room Tile and Modal.
  - Document deleted (Resolved) -> Remove glow from Tile; move to Archive.

---

## 2. Dynamic Room Tile Status Logic

The Room Tile (from the Floor Grid) acts as a live indicator:

| Status | Tile Appearance | Interaction |
| :--- | :--- | :--- |
| **Pending** | Rapid Pulse (Red/Yellow/Green) | Click to "Claim" |
| **Assigned** | Solid Glow + Staff Initial | Click to "Open Comms" |
| **Resolved** | Normal Glass (No glow) | Click to "View History" |

---

## 3. Incident Detail Modal Design

- **Visual**: Glassmorphic overlay centered on screen.
- **Header**: `ROOM [ROOM_NO]` | `[TYPE_ICON] [TYPE_TEXT]`.
- **Body**:
  - `Time Elapsed`: Real-time counter since `createdAt`.
  - `Guest Status`: "Awaiting contact..." or "In Chat".
  - `Location`: Quick-view static map snippet.
- **Command Footer (Sticky)**:
  - `[Accept Alert]` (Primary, Green).
  - `[Open Chat]` (Secondary, Blue).
  - `[Escalate]` (Warning, Orange).
  - `[Resolve]` (Only visible when assigned, White).

---

## 4. Staff Action & State Machine

- **Transition logic**:
  - **Press [Accept]**: 
    - Update Firestore: `status: 'assigned'`, `staffId: current_user.uid`.
    - Automated Activity Log: "[Staff Name] claimed Room [X]".
- **Multi-Staff Safety**: 
  - If a staff member attempts to accept a already-claimed alert, show "Collision: [Name] has already claimed this incident."

---

## 5. Live Activity Feed (Audit Trail)

- **Position**: Floating Glass Column (Right sidebar or Bottom overlay).
- **Entries**:
  - `10:00:01` - 🆘 SOS TRIGGERED: RM 304 (FIRE).
  - `10:00:15` - 👤 STAFF ASSIGNED: Officer John.
  - `10:02:00` - 💬 CHAT STARTED: Officer John <-> Guest.
- **Feature**: Auto-scroll with a "New Event" bounce animation.

---

## 6. Empty & Skeleton States

- **Empty Dashboard**: "All floors clear. Monitoring active." with a large Green Shield icon.
- **Loading Grid**: Staggered Shimmer effect on all 120px room tiles (simulates hardware boot-up).

---

## 7. Validation Checklist ✅

- [x] Firestore 'alerts' real-time listener logic defined.
- [x] Room Tile color-shift and glow logic mapped.
- [x] Incident Detail Modal (Header/Body/Footer) designed.
- [x] State Machine (Pending/Assigned/Resolved) transition logic established.
- [x] Multi-staff assignment collision prevention mapped.
- [x] Live Activity Feed (Audit Trail) interaction set.
- [x] Empty state ("All Clear") and Skeleton Loading UI defined.
- [x] Final Staff Alerts & Interaction design artifact finalized.
