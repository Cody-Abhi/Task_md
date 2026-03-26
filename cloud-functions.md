# SafeStay Cloud Functions Trigger System

This document defines the serverless, event-driven automation layer for **SafeStay**, ensuring that every emergency action triggers a real-time response without relying on client-side consistency.

---

## 1. Event-Driven Architecture Overview
In an emergency app, "Sync" must be absolute. 
**Firebase Cloud Functions** allow us to move critical logic (Notifications, Database Sanitization, Escalations) away from the user's device. If a user's phone dies after sending an SOS, the backend continues to process the rescue mission autonomously.

---

## 2. Core Cloud Functions Registry

### F1: `onNewAlert` (Emergency Dispatch)
- **Trigger**: `onCreate` in `/alerts/{alertId}`.
- **Logic**:
    1. Parse `roomNumber` to detect floor.
    2. Query all staff tokens from `/users` where `role == 'staff'`.
    3. Send **Urgent Priority FCM** to all staff: *"NEW SOS: Room {roomNumber} - {type}"*.
    4. Auto-assign the alert to "Global Queue" for the Dashboard Grid.

### F2: `onStatusChange` (Progress Tracking)
- **Trigger**: `onUpdate` in `/alerts/{alertId}` (specifically `status` change).
- **Logic**:
    1. If `status` changes from `pending` -> `active`:
        - Notify Guest: *"Agent {name} is on the way!"*
    2. If `status` changes to `resolved`:
        - Notify Guest: *"Emergency resolved. Stay safe."*
        - Update `/rooms/{roomNumber}` to `status: 'normal'`.

### F3: `autoEscalate` (Safety Net)
- **Trigger**: `pubsub.schedule('every 2 minutes')`.
- **Logic**:
    1. Query all alerts where `status == 'pending'` AND `createdAt < (now - 5 mins)`.
    2. Update `priority` field to `URGENT_ESCALATED`.
    3. Send a **High-Frequency Buzz** notification to the Shift Supervisor.

### F4: `onNewMessage` (Communication Sync)
- **Trigger**: `onCreate` in `/alerts/{alertId}/messages/{msgId}`.
- **Logic**:
    1. Determine recipient (If sender was staff, recipient is guest, and vice versa).
    2. Send FCM notification with the message snippet.
    3. Update `lastMessageTimestamp` on the parent alert for dashboard sorting.

---

## 3. Notification Payload Mapping

| Event | Recipient | Payload Title | Priority |
| :--- | :--- | :--- | :--- |
| **New SOS** | Staff | 🚨 EMERGENCY ALERT | High (Immediate) |
| **Status Update** | Guest | Help is on the way | High (Immediate) |
| **Escalation** | Supervisor | ⚠️ UNATTENDED ALERT | High (Immediate) |
| **Chat Message** | Both | New Message Received | Normal |

---

## 4. Resilience & Error Handling

- **Idempotency**: Every function checks for an `idempotencyKey` or timestamp to prevent duplicate notifications if a trigger fires twice.
- **Retries**: Network-related FCM failures are retried automatically (up to 3 times) using Google's internal queue.
- **Logging**: All function executions are logged to **Google Cloud Logging** with the `alertId` as a searchable tag for forensic review after an incident.

---

## 5. Security & Performance

- **Data Validation**: Functions validate that the `roomNumber` and `type` match the predefined schema before sending notifications.
- **Minimal Reads**: The `autoEscalate` function uses indexed queries to ensure it only reads the specific documents needing triage, keeping costs low.
- **VPC Service Controls**: (Optional) Ensures that Cloud Functions can only communicate with internal Firebase resources.

---

## 6. Edge Case Handling

- **Function Timeout**: Sets a high timeout (60s) for `onNewAlert` to ensure heavy FCM batches (50+ staff) complete successfully.
- **Missing Guest Token**: If a guest's FCM token is missing, the function falls back to updating the Firestore `status` field, which the guest app's real-time listener will eventually pick up.
- **Rapid Status Toggling**: Uses a debounce/lockout mechanism in `onStatusChange` to prevent notification spam if a staff member accidentally toggles "Accept/Resolve" multiple times.

---

## 7. Validation Checklist ✅

- [x] Emergency Dispatch (`onCreate`) defined.
- [x] Scheduled Escalation logic (Scheduled Task) mapped.
- [x] Bi-directional Chat notification logic set.
- [x] Firestore status synchronization (`onUpdate`) documented.
- [x] FCM Priority levels assigned (High vs Normal).
- [x] Idempotency strategy for duplicate prevention confirmed.
