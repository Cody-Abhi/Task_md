# SafeStay Data Flow Diagram (DFD)

This document provides a technical blueprint of how data moves through the **SafeStay** ecosystem, ensuring real-time reliability and situational awareness.

---

## 1. High-Level Data Flow Explanation
SafeStay leverages a **Serverless Real-Time Architecture**. 
- **The Core Hub**: Firestore acts as the single source of truth. Both Guest and Staff applications maintain persistent WebSocket listeners to Firestore documents.
- **The Engine**: Cloud Functions handle side-effects (like triggering push notifications) to keep the frontend logic lightweight and secure.
- **The Bridge**: Firebase Cloud Messaging (FCM) ensures that even if the Staff Dashboard is in the background, critical alerts are delivered.

---

## 2. Mermaid Data Flow Diagram

```mermaid
graph TD
    %% Entities
    Guest[Guest PWA]
    Staff[Staff Dashboard]
    
    %% Firebase Services
    subgraph Firebase_Backbone
        Auth[Firebase Auth]
        Firestore[(Firestore DB)]
        Funcs[Cloud Functions]
        FCM[Cloud Messaging]
    end
    
    %% External Services
    Maps[Google Maps API]

    %% 1. SOS Alert Flow
    Guest -- "1. Trigger SOS (alert object)" --> Auth
    Auth -- "2. Authenticate" --> Firestore
    Guest -- "3. Create Alert Doc" --> Firestore
    Firestore -- "4. onCreate Trigger" --> Funcs
    Funcs -- "5. Push Notification" --> FCM
    FCM -- "6. Alert Received" --> Staff
    
    %% 2. Staff Response Flow
    Staff -- "7. Accept Alert (update status)" --> Firestore
    Firestore -. "8. Real-time Listener (doc change)" .-> Guest
    Guest -- "9. Update UI (Staff Arriving)" --> Guest
    
    %% 3. Chat Messaging Flow
    Guest -- "10. Send Message (msg object)" --> Firestore
    Staff -- "11. Send Reply (msg object)" --> Firestore
    Firestore -. "12. Sync (onSnapshot)" .-> Guest
    Firestore -. "13. Sync (onSnapshot)" .-> Staff
    
    %% 4. Location Tracking Flow
    Guest -- "14. Lat/Lng Update" --> Firestore
    Staff -- "15. Staff Position" --> Firestore
    Firestore -- "16. Fetch Points" --> Maps
    Maps -- "17. Render Overlay" --> Staff
    Maps -- "18. Render Exit Path" --> Guest

    %% Styling
    style Firebase_Backbone fill:#1a1a2e,stroke:#4DA3FF,stroke-width:2px,color:#fff
    style Firestore fill:#0f3460,stroke:#30D158,color:#fff
    style Guest fill:#121821,stroke:#fff,color:#fff
    style Staff fill:#121821,stroke:#fff,color:#fff
```

---

## 3. Component Interaction Breakdown

### A. SOS Alert Flow (Primary)
- **Trigger**: User clicks "Activate SOS".
- **Data Object**: `alert { id, type, location, status: 'pending', createdAt }`.
- **Processing**: Firestore document creation triggers the `onNewAlert` Cloud Function.
- **Real-Time Update**: The Staff Dashboard's `onSnapshot` listener on the `alerts` collection immediately renders the new room tile.

### B. Staff Response Flow
- **Trigger**: Staff clicks "Accept".
- **Data Object**: Update `alert.status = 'assigned'`, `alert.acceptedAt = now`, `alert.staffId = currentStaff`.
- **Real-Time Update**: The Guest PWA sees the status change instantly via its document listener, updating the UI HUD from "Searching..." to "Staff Responding."

### C. Chat Messaging Flow
- **Trigger**: Message entry.
- **Data Object**: `message { alertId, senderId, text, timestamp }`.
- **Sync**: Messages are stored in a sub-collection of the alert. Both parties listen to the `messages` sub-collection for instantaneous bidirectional chat.

---

## 4. Data Objects Detail

| Object | Fields | Purpose |
| :--- | :--- | :--- |
| **Alert** | `id, type, status, location, timestamps, staffId` | Tracks the entire lifecycle of an emergency. |
| **Message** | `id, alertId, sender, text, timestamp` | Critical communication logs during the crisis. |
| **Location** | `lat, lng, accuracy, updatedAt` | Precise positioning for map visualization. |
| **User/Staff** | `uid, role, name, currentAlertId` | Identity and state management. |

---

## 5. Edge Case Data Flows

### A. Offline SOS (Queued)
- **Flow**: Guest creates alert -> Firebase SDK detects offline -> Alert cached in **IndexedDB**.
- **Resolution**: Upon reconnection, the SDK performs a background sync. Firestore receives the `createdAt` (original time) and `syncedAt` (server time).

### B. Notification Failure
- **Flow**: Cloud Function calls FCM -> FCM returns error -> Function updates `alert.errorFlag = true`.
- **Resolution**: Staff Dashboard periodically polls for `status: 'pending'` alerts that haven't been `accepted` within 10s as a redundant check.

### C. Firestore Write Failure (Permissions)
- **Flow**: Guest attempts write -> Firestore Security Rules deny (e.g., unauthorized user).
- **Resolution**: Frontend catches the `PERMISSION_DENIED` error and redirects the user to the Login/Re-auth screen.

---

## 6. Validation Checklist ✅

- [x] All 7 mandatory components included.
- [x] All 4 core flows (SOS, Response, Chat, Location) mapped.
- [x] Mermaid diagram is complete and copy-ready.
- [x] Data objects (Alert, Message, etc.) defined.
- [x] Edge cases (Offline, Failure) handled.
