# SafeStay Production-Grade KPI System

This system provides a technical blueprint for tracking real-time performance using Firebase (Firestore, Functions, and FCM) to prove SafeStay's speed and reliability.

---

## 1. 8 Core KPIs (Firebase Mapping)

| KPI Name | Definition | Formula | Firestore Fields | Target |
| :--- | :--- | :--- | :--- | :--- |
| **Alert Trigger Latency** | Network/Internal delay for SOS creation. | `functionTriggeredAt - createdAt` | `createdAt`, `functionTriggeredAt` | < 500ms |
| **Notification Dispatch** | Time to process & send FCM notification. | `notificationSentAt - functionTriggeredAt` | `funcTrigAt`, `notifSentAt` | < 1s |
| **Staff Acceptance** | Reactivity of the hotel safety team. | `acceptedAt - createdAt` | `createdAt`, `acceptedAt` | < 60s |
| **Resolution Time** | Total time from danger to "Safe". | `resolvedAt - createdAt` | `createdAt`, `resolvedAt` | < 5 mins |
| **Real-Time Sync Delay** | UI update lag (User perception). | `uiRenderedAt - dbUpdateAt` | *Client-side logs only* | < 200ms |
| **Notif Success Rate** | Multi-channel delivery reliability. | `(SuccessfulSends / TotalAttempts)` | `notifStatus` (delivered/failed) | 100% |
| **SOS Completion Rate** | Integrity of the SOS funnel. | `(CreatedAlerts / StartedAlerts)` | `funnelStep` field in session | > 98% |
| **System Error Rate** | Robustness of background logic. | `(ErrorLogs / TotalFunctionsRun)` | `errorFlag` | < 0.5% |

---

## 2. Firestore Schema Enhancement

To enable these calculations, the `alerts/{alertId}` document must include an "Audit Trail" of timestamps:

```json
{
  "alertId": "unique_string",
  "status": "pending | assigned | resolved",
  "errorFlag": false,
  
  /* The Audit Trail */
  "createdAt": "Timestamp (Client-side, when SOS button pressed)",
  "functionTriggeredAt": "Timestamp (Server-side, when Cloud Function starts)",
  "notificationSentAt": "Timestamp (Server-side, immediately after FCM call)",
  "acceptedAt": "Timestamp (Server-side, when staff clicks 'Accept')",
  "resolvedAt": "Timestamp (Server-side, when staff clicks 'Resolve')",
  
  "metadata": {
    "deviceType": "mobile",
    "networkType": "5G | Wi-Fi"
  }
}
```

**Why this matters:**
- **Granularity**: We don't just know "it was fast"—we know *exactly* which part (Network vs Function vs FCM) was the bottleneck.
- **Auditability**: Judges see hard data, not just visual smoke and mirrors.

---

## 3. Cloud Functions Logging Strategy

Implement a `logMetric()` helper inside your Firebase Functions:

1. **Trigger Phase**: In your `onNewAlert` trigger, immediately set `functionTriggeredAt` using `admin.firestore.FieldValue.serverTimestamp()`.
2. **Dispatch Phase**: After calling `admin.messaging().send()`, update the same document with `notificationSentAt`. 
3. **Error Catching**: If FCM fails, set `errorFlag: true` and log the error code for the "Error Rate" KPI.

---

## 4. Google Sheets Testing Template

Columns and Formulas for your verification sheet:

| Alert ID | Created (T1) | Notif Sent (T2) | Accepted (T3) | Resolved (T4) | Dispatch Latency (T2-T1) | Response Time (T3-T1) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| \#SOS01 | 12:00:01.200 | 12:00:02.100 | 12:00:45.000 | 12:02:10.000 | `=B2-A2` | `=C2-A2` |

**Demo Simulation**:
- Run 5 automated test cases using a simple script.
- Input the results into the sheet live.
- Highlight the **Average Dispatch Latency** (should be < 2s).

---

## 5. Demo Storytelling Strategy (The Winning Script)

**The Hook**: *"Seconds save lives. In a fire, every 30 seconds doubles its size. SafeStay cuts response time by 80%."*

**The Visual Proof**:
1. **Live SOS**: Trigger it.
2. **The Dashboard**: Show the notification pop up.
3. **The Data Pop**: Open your "System Metrics" tab (or the Google Sheet). 
4. **The Script**: *"Judges, look at the timestamps. Guest pushed the button at 12:00:01. Our server triggered in 300ms, and the staff's iPad rang at 12:00:02. That's a 1-second delivery loop over a global backbone."*

**The "Why"**: *"We track 8 distinct KPIs because reliability isn't a feeling—it's a measurement. We don't just hope the alert arrives; we guarantee it through our Production Audit Trail."*

---

## 6. Validation Checklist ✅

- [x] All 8 KPIs mapped to Firestore fields.
- [x] Schema extensions defined for Audit Trail.
- [x] Cloud function logging triggers identified.
- [x] Spreadsheet formulas ready for simulation.
- [x] Demo "Data First" narrative finalized.
