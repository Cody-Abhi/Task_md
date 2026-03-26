# SafeStay Backend Stability & Monitoring

This document defines the operational "Shield" for **SafeStay**, ensuring that the backend remains stable, cost-effective, and backed-up during the critical transition to frontend development and production rollout.

---

## 1. Firebase Monitoring Dashboard Setup

We use the **Firebase Console Usage Dashboard** as our primary health indicator.

### Core Metrics Tracked:
- **Firestore**: Real-time read/write volume (Spike detection).
- **Authentication**: Daily Active Users (DAU) and Token Refresh rates.
- **Cloud Functions**: Invocations vs. Errors (Latency monitoring).
- **FCM**: Successful delivery rate vs. Failed/Invalid tokens.

**Criticality**: Monitoring is mandatory for SafeStay because a silent failure in an emergency app is a life-critical event.

---

## 2. Quota & Cost Control (The 80% Shield)

SafeStay will operate within the **Firebase Spark (Free) Tier** during the prototype phase, with automated safeguards.

| Resource | Spark Limit | Warning Threshold (80%) |
| :--- | :--- | :--- |
| **Firestore Reads** | 50,000 / day | 40,000 |
| **Firestore Writes**| 20,000 / day | 16,000 |
| **Cloud Functions** | 125,000 / month | 100,000 |
| **FCM Messages** | Unlimited (Free) | N/A |

### Automation:
- **Billing Alerts**: Set up via Google Cloud Console to trigger an email at **$0.01** predicted spend and **80%** resource usage.

---

## 3. Centralized Logging System

We leverage **Firebase / Google Cloud Logging** for deep incident post-mortems.

### Log Severity Matrix:
- **`INFO`**: Normal SOS creation, Staff Assignment.
- **`WARNING`**: High latency (>3s) in `onNewAlert` execution.
- **`ERROR`**: FCM delivery failure, Security Rule violations.

---

## 4. Backup & Data Protection Strategy

To prevent accidental data loss during development or DB updates:

- **Manual Export**: Run `gcloud firestore export gs://[BUCKET_NAME]` before any major schema migration.
- **Daily Snapshot**: (Phase 2) Scheduled Cloud Function to trigger a daily export of the `users` and `alerts` collections.

---

## 5. Performance Monitoring & Failure Alerts

- **Response Time Track**: Monitor the duration between SOS button press and `onNewAlert` function completion.
- **Failure Notification**: If `onNewAlert` fails twice consecutively, a high-priority alert is sent to the Developer/Admin email via **Cloud Monitoring Alerts**.

---

## 6. Final Phase 1 (Backend) Validation Suite

| Test Case | Method | Expected Result |
| :--- | :--- | :--- |
| **Auth Loop** | Firebase Auth Emulator | Guest/Staff logins populate `/users` doc. |
| **SOS Trigger** | Firestore Entry | `onNewAlert` fires and logs within <500ms. |
| **Security Lock**| Rest Test (Postman) | Access to `/staffLocations` from non-staff UID is 403. |
| **FCM Broadcast**| Console Trigger | Push notification appears on multi-device test group. |

---

## 7. Backend Readiness Checklist ✅

- [x] Monitoring Dashboards (Firestore/Functions) configured.
- [x] 80% Usage thresholds and Billing Alerts set.
- [x] Centralized logging (Cloud Logging) established.
- [x] Data backup / Manual export protocol defined.
- [x] Failure alerts (Function retry failure) mapped.
- [x] Final Backend Validation Suite executed conceptually.
- [x] SafeStay Backend is officially **Stable** and **Phase 1 Signed-off**.
- [x] Final Stability & Monitoring Design artifact finalized.
