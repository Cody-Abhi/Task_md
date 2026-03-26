# SafeStay Offline SOS Queue Strategy

This document defines the architecture for a resilient, offline-first SOS queue system, ensuring that life-saving alerts are captured and delivered even in network dead zones.

---

## 1. The Offline-First Mission

In emergency situations, network infrastructure often fails or becomes congested. An **Offline-First** approach ensures that the application remains functional without a live connection, prioritizing the local capture of data over immediate server acknowledgment. 

**Critical Rule**: No SOS signal must ever be lost due to a "Connection Error."

---

## 2. IndexedDB Storage Plan

We use **IndexedDB** instead of `localStorage` because it is asynchronous, supports structured data, and has a significantly higher storage limit—preventing the UI from freezing during heavy disk writes.

### Database: `safestay-db`
### Object Store: `offlineAlerts`

| Field | Type | Purpose |
| :--- | :--- | :--- |
| `id` | String | Unique UUID (Generated on client). |
| `type` | String | Fire, Medical, Security, etc. |
| `location` | Object | `{ lat, lng, acc }` (Last known or current). |
| `roomNumber`| String | Manual fallback input. |
| `createdAt` | Integer | Epoch timestamp of original trigger. |
| `status` | String | `queued` (Pending Sync) or `synced`. |

---

## 3. Offline SOS Flow

1. **Trigger**: User taps SOS -> SafeStay checks `navigator.onLine`.
2. **Detection**: If `false` OR if the Firestore write times out after 3 seconds:
3. **Capture**: The alert object is committed to the `offlineAlerts` store in IndexedDB.
4. **Notification**: The UI displays a high-visibility, calm notification: *"Connection weak. Your SOS is saved and will be sent automatically the moment signal returns."*

---

## 4. Sync Mechanism (The Lifeline)

### Reconnection Trigger:
The app listens for the `online` window event and the Firestore `onAuthStateChanged` event to verify reachability.

### Sync Logic:
1. **Fetch**: Retrieve all documents from `offlineAlerts` where `status == 'queued'`.
2. **Transmit**: Attempt to write these documents to the `/alerts` collection in Firestore.
3. **Validate**:
    - **Success**: Update local record to `status: 'synced'` and then delete from IndexedDB after 5 seconds.
    - **Failure**: Keep in queue; retry with **Exponential Backoff** (1s, 2s, 4s, etc.).

---

## 5. UI Feedback System

| State | UI Component | Message |
| :--- | :--- | :--- |
| **Active Offline** | Top Banner (Yellow) | "Limited Connectivity - Using Offline Mode" |
| **SOS Queued** | Modal Popup | "SOS Saved Locally. Stay calm." |
| **Syncing** | Pulsing Icon | "Re-sending Help Request..." |
| **Sync Success** | Toast (Green) | "SOS Delivered! Help is on the way." |

---

## 6. Data Consistency & Edge Cases

- **Duplicate Prevention**: Every alert uses a unique client-side `id`. Firestore rules will prevent a second write with the same `id`, ensuring that multiple sync attempts don't create multiple alerts.
- **App Closure**: Since IndexedDB is persistent, if the user closes the app, the sync mechanism will resume immediately upon the next app launch.
- **Partial Data**: If GPS fails *while* offline, the app prioritizes the `roomNumber` field to ensure staff know where to go even without a map coordinate.

---

## 7. Validation Checklist ✅

- [x] IndexedDB schema defined for persistent storage.
- [x] Automated sync trigger (`online` event) mapped.
- [x] Client-side UUID generation for duplicate prevention.
- [x] Clear UI microcopy for reassurance during dead zones.
- [x] Exponential backoff logic for sync retries.
- [x] Offline-priority for `roomNumber` fallback.
