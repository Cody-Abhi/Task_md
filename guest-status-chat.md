# SafeStay Guest Status & Chat Design

This document defines the real-time feedback and communication ecosystem for the **SafeStay Guest PWA**, ensuring transparency and reassurance after an emergency signal is triggered.

---

## 1. Status Tracking UI (The "Sentinel" Timeline)

### Design: Vertical Step-Based UI
- **Visuals**: Glassmorphic cards with vertical connector lines.
- **States**:
  - **[Step 1] Alert Sent**: Icon: 📡. Status: "We have received your SOS."
  - **[Step 2] Staff Assigned**: Icon: 👤. Status: "Officer [Name] is responding."
  - **[Step 3] Help Arriving**: Icon: 🏃. Status: "Help is outside your room."
- **Active State**: Glowing pulse on the current step's icon.

---

## 2. Real-Time Logic: Firestore Status Sync

- **Mechanism**: `onSnapshot` listener on the active `alert` document.
- **Trigger**: When `status` changes in the DB, the UI immediately updates the timeline and triggers a **Toast Notification**.
- **Payload**:
  ```json
  { "status": "assigned", "staffId": "uid_123", "eta": "2 mins" }
  ```

---

## 3. Chat Interface Design

### Bubble Layout:
- **Guest Messages (Right)**: Blue/Primary background, white text.
- **Staff Messages (Left)**: Glassy Grey background, dark text.
- **Aesthetics**: Rounded (16px) with dynamic tail-masking.
- **Meta**: Small timestamps below each bubble.

### Quick Reply Options (Pinned above Input):
- `[I'm safe]` | `[Still waiting]` | `[Need urgent help]`

---

## 4. Messaging Flow

### Write Path:
1. Guest types message -> Writes to `/messages` collection.
2. Document includes `alertId` and `senderId`.
3. Auto-scroll to bottom of list.

### Listen Path:
1. `useEffect` establishes `onSnapshot` query filtered by `alertId`.
2. Messages are sorted by `createdAt`.
3. New messages trigger a subtle haptic feedback (if supported).

---

## 5. UX Reassurance Features
- **Auto-Scroll**: `messagesEndRef.current.scrollIntoView({ behavior: 'smooth' })`.
- **Empty State**: Reassurance icon (Shield) with text: "Your connection to hotel security is active. Feel free to message us."
- **Loading State**: Shimmer skeleton for chat bubbles while Firestore initial fetch completes.

---

## 6. Edge Cases & Mitigations

| Scenario | UX Mitigation |
| :--- | :--- |
| **No Messages** | Display the "Sentinel Reassurance" empty state. |
| **Slow Network** | Show "Sending..." local state; retry Firestore write automatically. |
| **Duplicate Messages**| Enforce unique `messageId` (Firestore default) to prevent race conditions. |
| **Staff No-Response** | Auto-escalate status after 2 mins of silence (Backend Function). |

---

## 7. Future Roadmap
- **Typing Indicator**: Real-time `isTyping` status in a shared `presence` collection.
- **Voice Notes**: Integrated audio recorder for hands-free emergency updates.

---

## 8. Validation Checklist ✅

- [x] Step-based timeline (Sent/Assigned/Arriving) designed.
- [x] `onSnapshot` listener logic for status sync defined.
- [x] Right/Left chat bubble UI with metadata mapped.
- [x] High-priority Quick Replies (Safe/Waiting/Urgent) included.
- [x] Smooth Auto-scroll and Empty State UX established.
- [x] Shimmer skeleton for message loading defined.
- [x] Duplicate and delay edge cases mitigated.
- [x] Final Guest Status & Chat Design artifact finalized.
