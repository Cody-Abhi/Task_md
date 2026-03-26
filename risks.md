# SafeStay Risk & Edge Case Register

This register identifies 25+ failure scenarios for the **SafeStay** emergency system, providing mitigation strategies for a robust, "SRE-grade" implementation.

---

## 1. Top 10 Critical Risks (Immediate Focus)

| Risk ID | Scenario | Priority | Mitigation |
| :--- | :--- | :--- | :--- |
| **R-01** | **No Internet during SOS** | **Demo-Critical** | Offline Queue (IndexedDB) + Local UI feedback. |
| **R-02** | **GPS Permission Denied** | **Demo-Critical** | Mandatory "Enter Room Number" fallback modal. |
| **R-03** | **Firebase Quota Exceeded** | **Hack-Critical** | Limit data frequency + Multi-project failover plan. |
| **R-04** | **Staff Not Available** | **Strategic** | Automatic SMS/Call escalation after 60s. |
| **R-05** | **App Closed mid-SOS** | **Critical** | Service Worker sync + "Still Active" notification. |
| **R-06** | **Duplicate SOS Alerts** | **Demo-Critical** | Debouncing SOS button for 10s after first press. |
| **R-07** | **Wrong Location Accuracy** | **Critical** | "Low Accuracy" warning + Request manual location. |
| **R-08** | **iOS Notif Blocks** | **Technical** | Focus on standard PWA push + In-app polling. |
| **R-09** | **Battery Low/Shutdown** | **Environmental** | Energy-efficient mode (reduced GPS frequency). |
| **R-10** | **Staff overload** | **Strategic** | Queue-based triage (Fire > Medical > Security). |

---

## 2. Comprehensive Risk Register

| ID | Category | Scenario | Severity | Mitigation | Implementation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| R-11 | Network | Intermittent Packet Loss | High | Exponential Backoff for Firestore writes. | SDK Config |
| R-12 | Network | Backend Delay | High | Optimistic UI updates (Show "Sent" before DB confirm). | Frontend |
| R-13 | User | User Confused/Panic | Critical | Large, high-contrast, one-tap buttons only. | UI/UX |
| R-14 | User | Multiple Clicks in Panic | Medium | Visual Lockout + "Help is on the way" message. | UI |
| R-15 | User | SOS accidental trigger | Low | 3-second "Cancel" countdown. | UI |
| R-16 | Device | Slow/Laggy Device | Medium | Lightweight CSS/JS (No heavy JS frameworks). | Frontend |
| R-17 | Device | Low storage | Low | Cache management (Limit images/logs storage). | SW |
| R-18 | Device | No GPS Hardware | High | IP-based city location + Room Number demand. | Frontend |
| R-19 | System | Firebase Down | Critical | Backup server (Secondary cloud) for SOS relay. | Backend |
| R-20 | System | FCM Failure | High | Backup Polling (App checks DB every 5s if IDLE). | Frontend |
| R-21 | System | Large Image Upload Fail | Medium | Progressive thumbnail upload first. | Backend |
| R-22 | Security | Data Interception | High | End-to-end HTTPS/TLS + Token Auth. | Infrastructure |
| R-23 | Security | DDOS on SOS function | High | Rate Limiting (One SOS per user every 5 mins). | Firebase |
| R-24 | Security | Unauthorized Access | Critical | Firebase Security Rules: User can only see OWN SOS. | Firestore |
| R-25 | UX | Wrong Room Entered | Medium | Interactive Map confirmation or "Verify" step. | UI |

---

## 3. Implementation Mapping

| Mitigation Type | Primary Level | Tech Recommendation |
| :--- | :--- | :--- |
| **Offline Cache** | Frontend (SW) | Use Workbox for IndexedDB/Sync background. |
| **Room Fallback** | UI | Overlay modal if Geolocation API fails. |
| **Retry Logic** | Firebase SDK | Enable `enablePersistence` in Firestore/JS. |
| **Rate Limiting** | Backend | Cloud Functions: Verify `lastTriggered` time before write. |
| **UI Reassurance** | UI | "Connecting..." -> "Alert Sent" -> "Staff Responding" status bar. |

---

## 4. Priority Plan: Hackathon vs production

### Phase 1: Hackathon (The "Must-Haves")
- **R-01, R-02, R-08**: Internet/GPS fallbacks and Notification delivery.
- **R-13, R-15**: Panic UI and Accidental trigger handling (3s cancel).
- **R-24**: Basic Security Rules.

### Phase 2: Production (The "Scaling-Haves")
- **R-04, R-10**: Escalation protocols and load balancing.
- **R-19, R-23**: Multi-cloud failover and API Guarding.
- **R-09**: Battery/Energy optimization strategies.

---

## 5. Validation Checklist ✅

- [x] 25 distinct failure scenarios identified.
- [x] Multi-tier mitigation strategies (Offline, Fallback, Retry).
- [x] Severity classification (Critical/High/Medium/Low).
- [x] Implementation mapping (Frontend vs Backend).
- [x] Clear prioritization for the hackathon demo.
