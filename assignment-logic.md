# SafeStay Staff Assignment System

This document defines the high-stakes coordination logic required to ensure that every emergency has a clear, single owner among the security staff, preventing duplicate responses and triage confusion.

---

## 1. The "Single Responder" Concept
In a crisis, "too many cooks" can be as dangerous as none. 
SafeStay enforces a **Single Primary Responder** model. While multiple staff see the alert, only one can "Accept" and take ownership. This ensures:
- **Zero Ambiguity**: Everyone knows who is tackling which room.
- **Accountability**: Real-time audit of who responded and when.
- **Resource Optimization**: Prevents 5 staff members from running to the same minor medical case while a fire starts elsewhere.

---

## 2. Assignment Flow (Manual First)

SafeStay prioritizes human judgment for the initial release version.

### User Journey:
1. **Discovery**: Alert appears on the Staff Dashboard grid.
2. **Action**: Staff member clicks the alert tile to view details.
3. **Commitment**: Staff clicks the **"ACCEPT EMERGENCY"** button.
4. **Validation**: The system checks if the alert is still `pending`.
5. **Ownership**: If successful, the alert transitions to `assigned` and metadata is updated.

---

## 3. Data Model Update (`/alerts`)

The assignment metadata is injected directly into the alert document for maximum query speed.

```json
{
  "status": "assigned", // Transition from 'pending'
  "staffId": "security-user-789",
  "staffName": "Officer Abhi",
  "assignedAt": "2026-03-26T20:01:15Z",
  "assignmentTries": 1 // To track race conditions
}
```

---

## 4. UI/UX Interaction States

| State | Button View | Staff UI Visibility |
| :--- | :--- | :--- |
| **Pending** | `[ ACCEPT ALERT ]` (Primary Red) | Visible to all online staff. |
| **Occupied** | `[ ALREADY ASSIGNED ]` (Disabled) | Tile shows "Officer X is on it." |
| **Assigned (Self)** | `[ START CHAT ]` / `[ RESOLVE ]` | Full control panel unlocked. |
| **Assigned (Other)** | `[ CONTACT OFFICER ]` | Direct link to the owner's channel. |

---

## 5. Race Condition Prevention (The Handshake)

When two staff members click "Accept" at the exact same millisecond:
- **Firestore Transactions**: SafeStay uses a **Transaction** or **Preconditioned Write**.
- **Logic**: The update only succeeds `if status == 'pending'`.
- **Outcome**: Winner gets the assignment; Loser receives a toast notification: *"Incident already claimed by Officer X."*

---

## 6. Real-time Response Logic

1. **Dashboard Triage**: All connected dashboards listen to the `alerts` collection.
2. **Instant Grey-out**: When a document updates with a `staffId`, all other dashboards immediately grey out the "Accept" button for that tile.
3. **Guest Sync**: The Guest app detects the `staffId` and `staffName` update and changes its UI to: *"Security Officer {Name} is handling your case."*

---

## 7. Reassignment & Escalation

- **Releasing**: Staff can click "Release Alert" if they are blocked (e.g., trapped by fire). The alert returns to `pending` status.
- **Handover**: Senior staff (Supervisor role) can "Override" an assignment and reassign it to a different officer if necessary.

---

## 8. Future Roadmap: Predictive Dispatch
- **GPS-Proximity**: Automatically highlight the alert for the staff member physically closest to the room.
- **Load Balancing**: Prevent a single staff member from taking more than 2 concurrent active alerts.

---

## 9. Validation Checklist ✅

- [x] Single-Responder ownership model defined.
- [x] Manual "Accept" flow and state transitions mapped.
- [x] `staffId` and `assignedAt` fields added to data model.
- [x] Transactional logic for race-condition prevention set.
- [x] Multi-staff UI states (Owner vs Viewer) established.
- [x] Guest-side "Help is Coming" sync verified.
