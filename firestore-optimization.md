# SafeStay Firestore Optimization Strategy

This document outlines the architectural plan to ensure **SafeStay** remains highly performant and cost-effective, staying within the **Firebase Spark (Free) Tier** during development and high-stakes demonstrations.

---

## 1. Firestore Free Tier Breakdown

| Metric | Spark Tier Limit (Free) | SafeStay Impact |
| :--- | :--- | :--- |
| **Reads** | 50,000 / day | Each room tile listener and alert sync consumes reads. |
| **Writes** | 20,000 / day | Triggering SOS, status updates, and chat messages. |
| **Deletes** | 20,000 / day | Archiving old alerts or daily cleanup. |
| **Storage** | 1 GB total | Minimal impact due to text-heavy data model. |

---

## 2. Usage Estimation (Per Alert Cycle)

Estimated cost for **1 Single Alert** from trigger to resolution:

| Action | Writes | Reads (Approx) | Notes |
| :--- | :--- | :--- | :--- |
| Trigger SOS | 1 | 1 | Initial document creation. |
| Staff Dashboard View | 0 | 5 | 5 Staff members listening to new alerts. |
| Staff Accept Alert | 1 | 1 | Status update from 'pending' to 'assigned'. |
| Live Chat (10 msgs) | 10 | 20 | Bidirectional sync (Guest + Staff). |
| Real-time Map (10 pos) | 10 | 10 | Geolocation pings during crisis. |
| Resolution | 1 | 1 | Closing the incident. |
| **Total per Alert** | **~23 writes** | **~38 reads** | Safe for ~800 full alerts/day. |

---

## 3. Optimization Strategies

### A. Defensive Listener Management
- **Unsubscribe on Hide**: Explicitly stop Firestore listeners when the dashboard tab is inactive or the Guest PWA is in the background.
- **Selective Listening**: Staff only listen to `alerts` where `status == "pending"` OR `staffId == currentUserId`. This avoids reading alerts managed by others.

### B. Efficient Data Modeling
- **Denormalization**: Instead of separate collections for room metadata, keep `roomNumber` and `floor` directly inside the `alert` document to save "Join" reads.
- **Document Compression**: Use short field names (e.g., [ts](file:///c:/Users/gg/Downloads/ai_studio_code.ts) instead of `timestamp`) to minimize bandwidth.

### C. Write Reductions
- **Debounced Geolocation**: Only write location updates to Firestore if the user has moved > 5 meters to prevent excessive write spikes.
- **Batching**: Use `writeBatch()` for daily archiving or multi-incident resolution.

---

## 4. Query Design & Indexing

To prevent "Full Collection Scans" (which are expensive and slow), we will implement targeted indexes.

### Core Queries:
1. **Queue View**: `collection("alerts").where("status", "==", "pending").orderBy("createdAt", "desc")`
2. **Staff Workflow**: `collection("alerts").where("staffId", "==", "{UID}").where("status", "==", "assigned")`
3. **Chat Feed**: `collection("alerts/{id}/messages").orderBy("timestamp", "asc")`

### Safety Rule:
Every query in the app *must* have a `.limit(number)` clause to prevent accidental mass-reads if the database scales unexpectedly.

---

## 5. Cost Safety & Demo Guidelines

### Cost Safety Checklist:
- [ ] Set "Budget Alerts" in Firebase Console at 50%, 80%, and 100% of free limits.
- [ ] Disable listeners immediately on `useEffect` cleanup in React/Vite.
- [ ] Monitor the "Usage" tab in Firebase console daily.

### Demo Execution Strategy:
- **Controlled Scale**: For hackathon demos, limit the "Staff" count to 3-5 users to keep concurrent reads low.
- **Pre-defined Data**: Use a "Reset Demo" button to batch-delete all alerts from the previous run to free up storage and reset quotas.
- **Avoid "Infinite Loops"**: Always check that `onSnapshot` updates do not trigger a fresh write that then triggers a fresh read.

---

## 6. Edge Case Handling

- **Sudden Traffic Spike**: If 100 guests press SOS at once, we will encounter write-rate limits. **Mitigation**: Use Cloud Functions for heavy logic to offload from the client.
- **Zombie Listeners**: A staff member leaves the dashboard open overnight. **Mitigation**: Implement a "System Idle" timeout that automatically stops real-time sync after 30 minutes of inactivity.
- **Recursive Reads**: A bug where a state update triggers a query re-render. **Mitigation**: Use `memo` and strict `useEffect` dependency arrays in the frontend.

---

## 7. Validation Checklist ✅

- [x] Free tier limits understood (50k/20k/20k).
- [x] Per-alert usage estimated (~60 units/alert).
- [x] Listener cleanup strategy defined.
- [x] Query limits and indexing planned.
- [x] Demo safety and IDLE timeout strategy in place.
