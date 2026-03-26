# SafeStay: Product Requirements Document (v2.0)

**Author**: Antigravity (Senior Product Manager)  
**Status**: Draft for Hackathon / Production Planning  
**Date**: March 26, 2026

---

## 1. Product Overview
**SafeStay** is a real-time, high-performance emergency response system designed specifically for the hospitality industry. It bridges the gap between guests in panic and hotel safety teams through a lightweight Progressive Web App (PWA) and a centralized Command Dashboard.

**Mission Statement**: To save lives by cutting emergency response latency in hotels from minutes to seconds through seamless real-time coordination.

---

## 2. Problem Statement
Emergency response in modern hotels is fundamentally broken:
- **Delayed Communication**: Guests must find a room phone or staff member, causing critical delays.
- **Location Ambiguity**: In large resorts or high-rises, pinpointing a guest’s exact floor/room is physically slow.
- **Coordination Gap**: Staff often rely on radios without a visual "Common Operating Picture," leading to triage errors during multiple concurrent incidents.
- **Panic Conditions**: Current systems ignore user psychology—users under stress cannot navigate complex menus.

---

## 3. Solution Overview
SafeStay provides a three-tier architecture for crisis management:
- **One-Tap SOS**: A no-friction guest interface that captures location and intent instantly.
- **Sentinel Dashboard**: A "Misson Control" interface for staff with live room grids and map overlays.
- **Real-Time Backbone**: Powered by Firebase for sub-second synchronization and multi-channel notifications.

---

## 4. Target Users
### Guests (The Affected)
- High-stress environment, often in unfamiliar surroundings.
- Objective: Instant reassurance and professional help.
### Staff (The Responders)
- Security, Medical, and Front Desk teams.
- Objective: Rapid triage, navigation, and incident resolution.

---

## 5. Core Features
### Guest-Facing PWA
- **Action-First SOS**: High-visibility trigger button.
- **Triage Selection**: Quick-tap icons for Fire, Medical, Security, or Other.
- **Status HUD**: Live progress bar (Sent -> Accepted -> Arriving).
- **Emergency Chat**: Direct text-link to responders for silent communication.
- **Exit Maps**: Static, offline-capable floor plans for safe evacuation.

### Staff Dashboard
- **Incident Grid**: Live, color-coded grid showing all rooms and their active status.
- **Sentinel Map**: Real-time GPS markers of active alerts on hotel blueprints.
- **Response Management**: Single-click to "Accept," "Assign Responder," or "Resolve."
- **Activity Log**: Immutable audit trail of every state change for legal compliance.
- **System Health HUD**: Real-time monitors for notification delivery and latency.

---

## 6. User Flow
### Guest Flow
1. **Trigger**: Opens PWA -> Taps "Activate SOS".
2. **Context**: Selects "Fire" -> System captures GPS + Room (fallback).
3. **Dispatch**: Alert appears on Staff Dashboard in <1s.
4. **Intervention**: Staff accepts; Guest sees "Help is on the way" + Staff ETA.
5. **Resolution**: Incident resolved; Guest invited to feedback.

### Staff Flow
1. **Awareness**: Incident alert (Audio + Visual) hits the Sentinel Dashboard.
2. **Action**: Staff reviews location/type -> Clicks "Accept".
3. **Navigation**: Staff views live map -> Proceed to guest location.
4. **Closure**: Staff clicks "Resolve" once guest is safe.

---

## 7. System Architecture
- **Frontend**: React-based PWA (Guest) and Desktop Dashboard (Staff).
- **Backend (Firebase)**:
    - **Firestore**: Real-time document syncing for alerts and messages.
    - **Functions**: Triggering notifications and server-side timestamping.
    - **FCM**: Push notifications for staff mobile devices.
    - **Auth**: Secure login for staff; anonymous/token access for verified guests.

---

## 8. Data Model Overview
- **`alerts`**: Core incident data (Id, status, timestamps, location, type, userId).
- **`messages`**: Real-time chat logs specific to each `alertId`.
- **`staff_locations`**: Heartbeats from staff devices for proximity-based dispatch.
- **`amenities/exits`**: Static data for safe-zone and equipment mapping.

---

## 9. Non-Functional Requirements
- **Performance**: Alert delivery to staff must be `< 3 seconds`.
- **Reliability**: System must utilize offline-first logic (IndexedDB) for network jitter.
- **Security**: Granular Firestore rules ensuring guests only see their active alert.
- **Scalability**: Capable of handling 100+ concurrent alerts within Firebase Spark limits.

---

## 10. Success Metrics (KPIs)
*Ref: stayed_production_kpis.md*
- **Dispatch Latency**: < 1.5s
- **Response Time**: < 60s
- **Completion Rate**: > 98%
- **Uptime**: > 99.9%

---

## 11. Constraints
- **Free-Tier Focus**: No heavy external APIs (Google Maps API limited; using Leaflet where possible).
- **Hardware-Lite**: No specialized IoT hardware; leveraging existing guest/staff smartphones.
- **iOS PWA**: Limitations on background push notifications (mitigated by focus-state polling).

---

## 12. Risk Summary
*Ref: staying_risk_register.md*
- **Network Failure**: Solved by Offline Queueing.
- **GPS Denial**: Solved by Room Number Fallback.
- **User Panic**: Solved by Minimalist UI/UX.

---

## 13. Future Roadmap
- **AI Triage**: Sentiment analysis on chat for automated severity escalation.
- **QR Entry**: QR codes in every room to instantly verify room number without GPS.
- **Voice SOS**: "Alexa-style" voice activation for hands-free emergency trigger.
- **Multi-Property**: Centralized control center for hotel chains.

---

## 14. Demo Strategy
**The "Sentinel Loop"**:
1. **Start**: Show the Dashboard (Staff view) and PWA (Guest view) side-by-side.
2. **Event**: Trigger a "Fire" alert on the Guest PWA.
3. **Reaction**: Highlight the sub-second appearance on the Staff side.
4. **Resolution**: Accept on Staff -> See Guest UI update instantly.
5. **Impact**: Point to the "Production KPI Console" showing the 1.2s dispatch time.

---

## 15. Conclusion
SafeStay isn't just a dashboard; it's a life-saving infrastructure. By transforming fragmented, analog communication into a unified, real-time response network, we reduce the most dangerous element of a crisis: **Time**. 
