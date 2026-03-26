# SafeStay Error Handling Strategy

This document defines the reliability framework for **SafeStay**, ensuring that unexpected software failures do not compromise the "Digital Sentinel" during a life-critical emergency.

---

## 1. The "Safety Net" Architecture
SafeStay uses **React Error Boundaries** to contain failures. If one component (e.g., the Map) crashes, the rest of the app (e.g., the SOS button and Chat) must stay alive.
- **Goal**: Prevent the "White Screen of Death" at all costs.
- **Mechanism**: Use high-level and component-level `getDerivedStateFromError` and `componentDidCatch` lifecycle methods.

---

## 2. Error Classification

| Type | Examples | Mitigation |
| :--- | :--- | :--- |
| **Logic/Runtime** | `undefined` properties, JS crashes. | Catch via Error Boundary; Reset state. |
| **Network** | Offline, Timeout, 500 Errors. | Retry logic; Switch to Offline Queue. |
| **Firebase** | Permission Denied, Quota Exceeded. | System Health Indicator (🔴); Notify Admin. |
| **Asset** | Map fails to load, Images 404. | Show local fallback icon/text. |

---

## 3. Strategic Boundary Placement

SafeStay employs a "Zoned" containment strategy:

- **Root Boundary**: Catches app-wide bootstrap failures.
- **Module Boundary**: Wraps the `Guest` or `Staff` routes independently.
- **Component Boundary**: High-risk items (Map, Chat window, Activity Feed) are wrapped individually so their failure is isolated.

---

## 4. UI Fallback & Recovery UX

In an emergency, the user shouldn't see a technical stack trace.

- **The Sentinel Fallback**: A clean, glassmorphed card appearing in place of the crashed component.
- **Messaging**: "Something went wrong with this feature. Your SOS signal is still active."
- **Actions**:
    - `[ RETRY ]`: Attempts to re-mount the component.
    - `[ RELOAD APP ]`: Forces a fresh state reset and data fetch.

---

## 5. Professional Logging Strategy

SafeStay tracks every failure for rapid post-incident analysis.

1. **Development**: Detailed `console.error` with component stack trace.
2. **Production**: Automated log entry to the `systemLogs` collection in Firestore.
    - **Payload**: `{ errorMsg, componentStack, userId, timestamp, deviceType }`.
3. **Criticality**: If a failure happens during an active SOS, a high-priority "System Warning" is sent to the Staff Alert Grid.

---

## 6. Automated Recovery Mechanisms

- **Circuit Breaker**: If a component crashes $>3$ times in 60 seconds, it stays in the fallback state to prevent infinite reload loops.
- **State Sanitization**: On crash, the app attempts to clear local state variables that might have caused the issue while preserving the active SOS token.

---

## 7. Edge Cases & Situational Safety

- **Map Crash during SOS**: The PWA immediately hides the map and displays "Manual Exit Instructions" (Floor mapping logic) to ensure navigation continues.
- **Auth Failure**: If a session expires mid-crisis, the app uses **"Emergency Guest Persistence"** (Anonymous session) to keep the SOS channel open.

---

## 8. Performance Considerations

- **Passive Catching**: Error boundaries have zero performance impact until an actual error occurs.
- **Log Throttling**: System logs are limited to 1 per minute for identical errors to prevent Firestore write-flooding during a crash-loop.

---

## 9. Validation Checklist ✅

- [x] Multi-level Error Boundary placement (Root/Module/Component) defined.
- [x] Error classification (Logic/Network/Firebase/Asset) mapped.
- [x] "Sentinel Fallback" UI with Retry/Reload options designed.
- [x] Firestore-based production logging logic set.
- [x] Circuit breaker (3-strike rule) for infinite loops established.
- [x] Manual fallback instruction path (for Map failure) identified.
- [x] Low-literacy error messaging ("Something went wrong") confirmed.
