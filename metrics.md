# SafeStay Success Metrics Framework

This document defines the key performance indicators (KPIs) and the measurement strategy for the **SafeStay** emergency response system.

---

## 1. 8 Core KPIs & Benchmarks

| KPI | Description | Target Benchmark |
| :--- | :--- | :--- |
| **Alert-to-Notification Time** | Time from guest pressing SOS to staff receipt. | < 3 Seconds |
| **Staff Response Time** | Time from alert creation to staff "Accepting". | < 60 Seconds |
| **Resolution Time** | Total time from SOS to incident "Resolved". | < 120 Seconds |
| **System Uptime** | Availability of Firebase and PWA services. | > 99.9% |
| **Notification Delivery Rate** | Successful FCM/Push delivery per SOS event. | 100% |
| **User Completion Rate** | SOS flows finished without mid-way drop-off. | > 95% |
| **PWA Performance Score** | Core Web Vitals (Lighthouse Performance). | > 90 |
| **Error Rate** | Frequency of failed API calls or DB writes. | < 1% |

---

## 2. Measurement Methods (The "How")

| KPI | Trigger | Data Source | Calculation |
| :--- | :--- | :--- | :--- |
| **Alert-to-Notification** | `sos_trigger` | Firestore Timestamp (Created) vs FCM Log | `notification_delivered - sos_created` |
| **Staff Response** | `staff_accept` | Firestore `acceptedAt` vs `createdAt` | `acceptedAt - createdAt` |
| **Resolution** | `sos_resolved` | Firestore `resolvedAt` vs `createdAt` | `resolvedAt - createdAt` |
| **Uptime** | `health_check` | UptimeRobot or Firebase Console | `(Uptime / Total Time) * 100` |
| **Delivery Rate** | `notif_received` | Client-side feedback ping | `(Delivered / Triggered) * 100` |
| **Completion Rate** | `ui_step_3` | Funnel analytics (Step 1 -> Step 3) | `(Final Step / Start Step) * 100` |
| **PWA Score** | `lighthouse_run` | Chrome DevTools Lighthouse | Aggregate Score |
| **Error Rate** | `eval_catch` | Firebase Functions Logs / Sentry | `(Errors / Requests) * 100` |

---

## 3. Google Sheets Tracking System (Mock Data)

Create a spreadsheet with the following columns to track your test runs:

| Alert ID | SOS Created (ms) | Notif Sent (ms) | Staff Accepted (ms) | Resolved (ms) | Latency (A-to-N) | Resolution Duration |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| \#001 | 1711462000000 | 1711462000800 | 1711462015000 | 1711462080000 | 800ms | 80s |
| \#002 | 1711462100000 | 1711462101200 | 1711462120000 | 1711462150000 | 1200ms | 50s |

**How to log test cases:**
- **During Demo**: Perform a live SOS. Use `Console.log(Date.now())` in your local environment to capture precise timestamps.
- **Manual Input**: Copy these logs into the sheet after each run to show stability over multiple trials.

---

## 4. Hackathon Demo Strategy

To prove SafeStay's efficacy to judges, follow this storytelling flow:

1. **The "Wait Time" Shock**: Briefly mention that standard hotel phone calls take **2-3 minutes** just to explain the situation.
2. **The "Live Timing" Dash**:
   - Show a split-screen (Mobile + Dashboard).
   - Press SOS.
   - **Immediately** point to the dashboard where the notification appears.
   - Highlight: *"That was 1.2 seconds from guest to staff."*
3. **The Metrics Slide**: Show a screenshot or link to your **Google Sheets/KPI Dashboard** showing consistent performance over 10+ test cycles.
4. **Reliability Proof**: Mention the **100% Notification Delivery Rate** achieved during simulation.

---

## 5. Validation Checklist ✅

- [x] 8 KPIs defined with specific targets.
- [x] Measurement triggers and data sources mapped.
- [x] Tracking sheet layout finalized.
- [x] Demo "Speed & Trust" narrative established.
- [x] Edge cases considered (Network jitter handled by average-latency tracking).
