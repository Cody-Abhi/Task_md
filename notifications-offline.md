# SafeStay Guest Notifications & Offline System

This document defines the reliability layer for the **SafeStay Guest PWA**, ensuring critical updates reach the user and SOS signals are never lost, even in connectivity dead-zones.

---

## 1. Firebase Cloud Messaging (FCM) Integration

- **Token Registration**:
  - Automatically requested *after* the first SOS trigger (context-aware permission).
  - Stored in `users/{uid}/fcmTokens` array (supports multiple devices).
- **Lifecycle**: Tokens are refreshed on every app load to ensure high delivery rates.

---

## 2. Notification Handling Strategy

### Foreground (App Open):
- **Mechanism**: `onMessage` listener.
- **UI**: High-priority **Toast Notification** (Red for SOS updates, Blue for Chat).
- **Sound**: Subtle digital "Sentinel" chime.

### Background/Killed (App Closed):
- **Mechanism**: Service Worker `setBackgroundMessageHandler`.
- **UI**: Native System Notification with Action Buttons (e.g., "Open SOS Dashboard").
- **Types**:
  1. **Staff Assigned**: "Help is on the way! Officer [Name] is responding."
  2. **Help Arriving**: "Security has reached your location."
  3. **New Message**: "Security: [Message Snip...]"

---

## 3. Offline SOS System (Panic Protection)

### IndexedDB Storage:
- **Database Name**: `safestay_offline_store`.
- **Table**: `pending_alerts`.
- **Fields**: `incidentType`, `roomNumber`, `latLng`, `timestamp`, `status: 'queued'`.

### Offline Flow:
1. User presses SOS while offline.
2. Alert is saved to IndexedDB immediately.
3. UI updates to "Offline Alert Saved" with a pulsing yellow status.
4. User remains in the dashboard; reassurance message: "Signal stored. We will transmit the instant your connection returns."

---

## 4. Transmission & Sync Engine

- **Mechanism**: `navigator.onLine` event + Service Worker `sync` event.
- **Sync Logic**:
  - On reconnection, the Sync Engine queries `pending_alerts`.
  - Iteratively posts each alert to Firestore.
  - On success, deletes the record from IndexedDB.
  - Updates UI with "SOS Successfully Transmitted!" toast.

---

## 5. Offline UX & Reassurance

- **Banner**: Persistent bottom-sheet: "📡 Running in Offline Mode (Sync Active)".
- **Visuals**: Saturation decreases slightly (Greyscale tones) to signify "Low Connectivity" while keeping the Red SOS button functional.
- **Copy**: "SafeStay is ready. Your SOS will sync automatically once signal is found."

---

## 6. Edge Cases & Reliability

| Scenario | Mitigation Strategy |
| :--- | :--- |
| **Notification Blocked** | Show in-app prompt: "Enable notifications to track your responder." |
| **Sync Failure** | Exponential backoff (retry after 5s, 10s, 30s). |
| **Multiple Offline SOS** | Overwrite existing `queued` alert to prevent duplicate dispatches. |
| **Device Shutdown** | Data persists in IndexedDB; sync resumes on next power-on. |

---

## 7. Validation Checklist ✅

- [x] FCM token lifecycle (Register/Store/Refresh) defined.
- [x] Foreground (Toast) and Background (Worker) handling mapped.
- [x] IndexedDB 'pending_alerts' schema and offline logic designed.
- [x] Network-reconnect Sync Engine and cleanup logic established.
- [x] Offline UI states (Banner/Desaturation/Reassurance) mapped.
- [x] Notification blocks and Sync failure retries mitigated.
- [x] Final Guest Notifications & Offline design artifact finalized.
