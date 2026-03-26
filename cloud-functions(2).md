# SafeStay Logic & Automation Design

This document defines the automated emergency engine for **SafeStay**, bridging frontend route security with server-side automation for zero-delay dispatch and responder coordination.

---

## 1. Frontend Route Protection Strategy

We use a "Guard Component" pattern in React to wrap sensitive view trees.

| Route Group | Path | Guard Logic | Failure Action |
| :--- | :--- | :--- | :--- |
| **Guest UI** | `/guest/*` | `isAuth` (Auto-Anon) | Auto-login Anonymous. |
| **Staff Portal**| `/staff/*` | `isAuth && role == 'staff'` | Redirect to `/login`. |
| **Management** | `/admin/*` | `isAuth && role == 'admin'` | Show "Access Denied" (403). |

---

## 2. Cloud Functions Engine (Backend Automation)

We use **Firebase Cloud Functions (Node.js)** to handle events that are too critical or sensitive for client-side execution.

### Function 1: `onNewAlert` (High Priority)
- **Trigger**: `onCreate` on `alerts/{alertId}`.
- **Action**: 
  1. Fetch all `staff` FCM tokens.
  2. Send a "Critical Alert" push notification with `type: emergency`.
  3. Log event to `activityFeed`.

### Function 2: `notifyStatusChange`
- **Trigger**: `onUpdate` on `alerts/{alertId}` when `status` changes.
- **Action**:
  1. Notify the reporting guest: "Help is on the way!" or "Incident Resolved."
  2. Update the system-wide `activeEmergencies` counter.

### Function 3: `autoEscalate` (Safety Net)
- **Trigger**: `onSchedule` (Every 5 minutes).
- **Action**:
  1. Query `alerts` where `status == 'pending'` AND `createdAt < 5min ago`.
  2. Update `priority` to `Critical` and notify Admin/Head of Security.

---

## 3. FCM Notification Design (Payloads)

| Notification Type | Title | Body | Data Payload |
| :--- | :--- | :--- | :--- |
| **New SOS** | 🚨 NEW EMERGENCY | SOS from Room [ID]. Responders needed! | `{ alertId, type, lat, lng }` |
| **Assignment** | Help is coming | A responder is moving to your location. | `{ status, staffId }` |
| **Escalation** | ⚠️ UNRESOLVED ALERT | Room [ID] has been pending for 5 mins. | `{ code: 'ESCALATION' }` |

---

## 4. Error Handling & Reliability

- **Function Retries**: Enabled for `onNewAlert` to handle transient network blips.
- **FCM Cleanup**: Auto-delete invalid/expired tokens from `tokens` collection on `messaging/invalid-registration` errors.
- **Logging**: All function executions are streamed to **Google Cloud Logging** with severity levels (`INFO`, `WARNING`, `ERROR`).

---

## 5. Testing & Validation Strategy

1. **Route Test**: Log in as anonymous guest -> Try to navigate to `/staff/dashboard` -> Verify redirect.
2. **Notification Test**: Manually add a dummy doc to `alerts` via Firebase Console -> Verify staff device receives push.
3. **Escalation Test**: Create an alert -> Wait 6 minutes -> Verify `priority` changes to `Critical`.
4. **Log Review**: Trigger an error (e.g., delete a required field) -> Verify stack trace in Cloud Logs.

---

## 6. Validation Checklist ✅

- [x] Frontend Route Guards (Staff/Guest/Admin) defined.
- [x] Redirect logic and "Access Denied" states mapped.
- [x] `onNewAlert` real-time dispatch logic established.
- [x] `notifyStatusChange` guest feedback loop defined.
- [x] `autoEscalate` five-minute safety net mapped.
- [x] FCM notification payloads (Alert/Update/Escalation) designed.
- [x] Error retry and token cleanup protocols included.
- [x] Cloud Logging strategy established.
- [x] Final Logic & Automation Design artifact finalized.
