# SafeStay Guest Chat UX Enhancements

This document defines the high-fidelity interaction layer for the **SafeStay Guest Chat System**, focusing on responsiveness, human-centric feedback, and usability under stress.

---

## 1. Intelligence-Driven Auto-Scroll

To ensure the latest information is always visible without interrupting a user's manual review:

- **Logic**: 
  - If `(container.scrollHeight - container.scrollTop) <= (container.clientHeight + threshold)`, then `scrollToBottom()`.
  - **Threshold**: 150px.
- **Trigger**: New incoming message.
- **UX Goal**: If the guest is reading an older message, do NOT snap them to the bottom.

---

## 2. Temporal Context: Smart Timestamps

- **Format**:
  - **< 1 min**: "Just now"
  - **Current Day**: "10:32 AM"
  - **Previous Day**: "Yesterday, 9:15 PM"
- **Update Frequency**: Components re-render every 60 seconds to ensure "Just now" transitions to relative time accurately.

---

## 3. Empty State: The "Sentinel Reassurance"

- **Visual**: Subtle icon of a shield with a chat bubble.
- **Messaging**: "No messages yet. Our response team is monitoring your status and will reach out if more details are needed."
- **UX Goal**: Confirm the system is *live* even when silent.

---

## 4. Message Input & Sending UX

### Input Box:
- **State**: Dynamic height (expands up to 4 lines).
- **Placeholder**: "Type an update..."
- **Disabled State**: When `isSending` is true OR input is empty (prevents accidental sends).

### Sending Feedback:
1. **Sending**: Text is rendered in chat bubble with 50% opacity and a "..." indicator.
2. **Delivered**: Opacity transitions to 100%, and a small "Delivered" text/icon appears briefly.

---

## 5. Reliability: Duplicate Prevention

- **Mechanism**:
  1. Disable the SENDER button immediately on click.
  2. Generate a local `tempId`.
  3. If another click happens before Firestore confirmation, ignore it.
  4. Enable button only after Firestore success or `timeout`.

---

## 6. Real-Time Human Presence (Typing Indicator)

- **UI Implementation**: A small floating text below the latest message.
- **State**: "Staff is typing..." (Animated 3-dot pulse).
- **Trigger (Phase 1 Placeholder)**: Show for 2 seconds whenever the Guest sends a message (simulates life).
- **Trigger (Phase 2 Logic)**: Linked to a `presence/staff_is_typing` Firestore boolean.

---

## 7. Micro-Animations & Performance

- **Message Entry**: `opacity: 0` -> `1` + `translateY(10px)` -> `0`. (Duration: 300ms).
- **List Rendering**: Use `memo` on Message items to prevent re-rendering the entire history on every new tick.
- **Scroll Container**: `overscroll-behavior: contain` to prevent browser pull-to-refresh during chat scrolling.

---

## 8. Validation Checklist ✅

- [x] Conditional Auto-Scroll (150px threshold) logic defined.
- [x] Smart relative timestamps ("Just now") mapped.
- [x] Reassurance-focused Empty State designed.
- [x] Message Sending Feedback (Opacity/Indicators) established.
- [x] Duplicate prevention logic (Button lockout) defined.
- [x] "Staff is typing..." placeholder UI designed.
- [x] Fade-in micro-animations and render-memoization strategy set.
- [x] Final Guest Chat UX Enhancements artifact finalized.
