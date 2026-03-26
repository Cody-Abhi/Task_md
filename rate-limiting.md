# SafeStay Rate Limiting & Debounce Strategy

This document defines the protection layers for the SOS trigger mechanism, ensuring that user panic doesn't lead to system instability or staff triage fatigue.

---

## 1. The Panic Multiplier Problem
In a crisis, a user's natural instinct is to tap the SOS button repeatedly if "nothing seems to happen" in the first 2 seconds.
- **Accidental Triggers**: Duplicate alerts create noise for staff.
- **Backend Overload**: 1,000 taps in 1 minute can hit Firestore read/write limits and FCM notification quotas.
- **Triage Fatigue**: Staff shouldn't have to "dismiss" 5 identical alerts from the same room.

---

## 2. Frontend Debounce Strategy (30s Cooldown)

SafeStay implements a **Hard Debounce** with a 30-second cooldown period.

### Logic Flow:
1. **Tap SOS**: The system triggers the SOS event.
2. **Lockout**: The button immediately transitions to a `disabled` state.
3. **Countdown**: A visual timer appears on the button or nearby: *"Ready again in 29s"*.
4. **Resurrection**: The button re-enables only after 30 seconds have passed.

**Why 30s?** It's long enough to prevent accidental double-taps, but short enough that if a second, different emergency occurs (e.g., Fire followed by a Medical collapse), the user isn't locked out indefinitely.

---

## 3. Rate Limiting: "One Active Alert per User"

SafeStay enforces a **Single Incident Context**.

### Rule:
If the user currently has an alert in the `pending` or `active` status, the SOS button will stay hidden or disabled, replaced by a "Status Tracker" view.

### UX Message:
*"Emergency Team Alerted. Your current request is active. Please use the chat for more details."*

---

## 4. Backend Protection Layer (The Fail-Safe)

Frontend logic can be bypassed (e.g., by a malicious user or a bug). We must enforce these limits in **Firestore Security Rules / Cloud Functions**.

- **Firestore Validation**: Before creating a new document in `/alerts`, the system must query if a document already exists with `guestId == auth.uid` and `status != 'resolved'`.
- **Atomic Writes**: Every alert creation should be an atomic operation that checks state first.

---

## 5. UI Feedback & Interaction

| State | Button UI | Reassurance Text |
| :--- | :--- | :--- |
| **Idle** | Large Red Pulse | "Press for Help" |
| **Pressed** | Spinner / Loading | "Connecting to Security..." |
| **Cooldown** | Grey / Disabled | "Alert Sent. Help on the way." |
| **Rate Limited** | Hidden | "Follow Status Below" |

---

## 6. Edge Case Handling

- **Page Refresh**: The 30s cooldown and the "One Active Alert" rule must persist across refreshes. The app will fetch the user's latest alert status during the "Sentinel Pulse" initialization.
- **Multiple Devices**: If the user opens the app on a second device, the backend rate-limit ("One Active Alert per UID") will prevent them from triggering a second SOS.
- **Offline Mode**: If an SOS is queued in IndexedDB, the button is immediately disabled until that specific alert is successfully synced and/or resolved.

---

## 7. UX Rules for High Stress
- **Never be "Silent"**: If the button is disabled, the user must know *exactly* why and be reassured that help is already coming.
- **Visibility**: The "Alert Sent" confirmation must be the most prominent element on the screen to prevent the user from looking for a "Retry" button.

---

## 8. Validation Checklist ✅

- [x] 30s Frontend Debounce timer defined.
- [x] "One Active Alert per User" logic mapped.
- [x] Backend state-check (Status != 'resolved') identified.
- [x] Persistence logic across refreshes mapped.
- [x] High-visibility "Help is on the way" messaging enforced.
- [x] Multi-device UID rate-limiting strategy confirmed.
