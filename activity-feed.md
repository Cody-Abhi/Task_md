# SafeStay Real-time Activity Feed Strategy

This document defines the architecture and UX for the **Sentinel Activity Feed**, a live stream of system-wide events designed to provide staff with a "Pulse" of the hotel's safety status.

---

## 1. The Pulse: Why an Activity Feed?
In high-pressure control rooms, staff often focus on a single active ticket. The **Activity Feed** ensures they maintain secondary awareness of the entire building.
- **Audit Trail**: Provides a clear, non-editable timeline of actions.
- **Team Coordination**: Staff can see when a colleague accepts an alert or starts a chat.
- **Situational Awareness**: Instant visibility of escalations or system failures.

---

## 2. Event Types & Payloads

Every major system action triggers a log in the `activityLogs` collection.

| Event Key | UI Message Template | Color Code |
| :--- | :--- | :--- |
| `alert_created` | "🚨 New {type} Alert: Room {room}" | **Red** |
| `alert_assigned` | "👤 {staffName} accepted Room {room}" | **Blue** |
| `status_updated` | "⚙️ Room {room} status set to {status}" | **Amber** |
| `message_sent` | "💬 New message in Room {room}" | **White** |
| `alert_resolved` | "✅ Emergency Resolved: Room {room}" | **Green** |
| `escalation` | "⚠️ ALERT EXPIRED: Room {room} escalated" | **Purple** |

---

## 3. Data Model (`/activityLogs`)

```json
{
  "id": "log-xyz-789",
  "type": "alert_created",
  "message": "New FIRE Alert: Room 402",
  "alertId": "fire-abc-123",
  "timestamp": "2026-03-26T20:00:15Z",
  "actor": {
    "uid": "guest-456",
    "name": "Guest 402",
    "role": "guest"
  },
  "metadata": {
    "roomNumber": "402",
    "severity": "CRITICAL"
  }
}
```

---

## 4. UI Design & Visual Styling

### Layout:
- **Location**: Fixed Right-Panel on the Staff Dashboard.
- **Interaction**: Scrollable container with `overflow-y: auto`.
- **Sentinel Theme**: Glassmorphic cards with thin tonal borders.

### Component Logic:
- **Iconography**: SVG icons (Flame, Shield, Heart, Check) matched to the Event Type.
- **Time-ago**: Relative timestamps (e.g., "Just now," "2m ago") that update every minute.
- **Selection**: Clicking a feed item automatically zooms the Map to that location and opens the Alert Modal.

---

## 5. Real-time Implementation Logic

1. **Listener**: The dashboard initializes a Firestore `onSnapshot` listener on the `activityLogs` collection.
2. **Query Parameters**:
    - `orderBy("timestamp", "desc")`
    - `limit(50)` (To keep the DOM footprint small).
3. **Animations**: New events slide in from the top with a subtle "Sentinel Pulse" fade-in.

---

## 6. Performance & Optimization

- **Flat Structure**: The collection is top-level to ensure rapid reads without nested sub-collection overhead.
- **Virtualization**: If logs exceed 50, use simple list virtualization to prevent browser lag during high-frequency emergencies.
- **Pagination**: "Load More" button at the bottom replaces the listener with a larger historical query if staff need to review past events.

---

## 7. Edge Cases

- **"Dead Air" (Empty State)**: If no logs exist, show a calm "Sentinel Active" message with a green heartbeat animation.
- **Event Burst**: If 20 alerts happen at once, the feed will use a "Batch Render" approach to avoid UI stuttering.
- **System Updates**: Backend maintenance or connectivity issues are logged as "SYSTEM" type events in Blue.

---

## 8. Validation Checklist ✅

- [x] All 6 core event types defined with templates.
- [x] Firestore `activityLogs` schema mapped.
- [x] Right-panel UI layout configured.
- [x] Color-coding (Red/Amber/Green/Purple) strategy set.
- [x] Relationship mapping (`alertId` link) included.
- [x] Real-time listener limit (50 items) established for performance.
