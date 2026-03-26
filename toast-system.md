# SafeStay Toast Notification Strategy

This document defines the real-time feedback architecture for **SafeStay**, ensuring that users and staff receive instantaneous, non-intrusive confirmation for every critical system event.

---

## 1. The Reactive Feedback Layer
In a high-stress emergency, the user needs to *know* their actions worked without leaving their current screen. **Toast Notifications** provide a brief, high-visibility confirmation of background processes.

---

## 2. Notification Taxonomy

SafeStay uses a semantic 4-tier model aligned with the Sentinel design tokens.

| Type | Color | Icon | Use Case Example |
| :--- | :--- | :--- | :--- |
| **🚀 Success** | Green (`#30D158`) | ✅ | "SOS Signal Received by Security" |
| **⚠️ Warning** | Yellow (`#FFD60A`)| ⚠️ | "Low Battery Detected - Switch to Power Save" |
| **🚫 Error** | Red (`#FF3B30`) | ❌ | "Failed to send message. Retrying..." |
| **📢 Info** | Blue (`#0A84FF`) | ℹ️ | "Officer Abhi is now handling your alert" |

---

## 3. UI Design & Placement

### Positioning:
- **Guest PWA**: Bottom-Center (within thumb-reach).
- **Staff Dashboard**: Top-Right (near the System Health Indicator).

### Visual DNA:
- **Glass-Card**: Semi-transparent background with a `15px` blur.
- **Progress Bar**: A thin line at the bottom of the toast that depletes as time runs out.
- **Interactive**: Allows a single-tap action (e.g., `[ VIEW ]` or `[ RETRY ]`).

---

## 4. Behavior & Queue Logic

To prevent "Notification Fatigue," SafeStay implements a strict management engine.

1. **Auto-Dismiss**: Success/Info toasts disappear after `3s`. Warnings/Errors stay for `7s`.
2. **The 3-Stack Rule**: Maintain a maximum of 3 visible toasts.
3. **FIFO Queue**: If a 4th event occurs, the oldest toast is pushed out immediately.
4. **Deduplication**: If the same error happens 5 times (e.g., network retry), it only shows one persistent toast rather than flooding the screen.

---

## 5. Event Trigger Mapping

| Trigger Source | Event | Toast Message |
| :--- | :--- | :--- |
| **Firebase Auth** | Sign In | "Welcome, {Name}. System Ready." |
| **Firestore** | New Message | "New message from Security." |
| **Network** | Offline | "Viewing Offline. Changes will sync later." |
| **Alert-Engine** | Assigned | "Staff assigned to Room {Number}." |

---

## 6. Accessibility & Reliability

- **ARIA Live**: Use `role="status"` or `aria-live="polite"` so screen readers announce the message without interrupting the user's current task.
- **Focus Management**: Toasts should not steal keyboard focus but should be dismissable via `Esc`.
- **Contrast**: Ensure text inside the toast maintains a `4.5:1` ratio against the glass background in both Dark and Light modes.

---

## 7. Performance Considerations

- **Portal Rendering**: Use a React Portal to render toasts at the root of the DOM to avoid CSS `z-index` or `overflow` issues.
- **Re-render Guard**: The Toast Context should be independent so that adding a toast doesn't re-render the heavy Map or Dashboard grid.

---

## 8. Validation Checklist ✅

- [x] Success/Error/Warning/Info types and color tokens mapped.
- [x] Placement (Bottom vs Top-Right) established.
- [x] 3-Stack FIFO queue logic defined.
- [x] Auto-dismiss timers (3s/7s) set.
- [x] Deduplication and ARIA-live protocols verified.
- [x] Action button support (`RETRY`) included.
- [x] Performance-optimized Portal strategy confirmed.
