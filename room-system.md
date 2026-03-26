# SafeStay Room Numbering & Mapping System

This document defines the data model and visual logic for mapping guest rooms to the hotel's physical structure, enabling rapid triage and situational awareness for the security team.

---

## 1. Room Numbering Architecture

SafeStay uses a **Hierarchical 3-Digit Format** for internal data consistency and ease of user input.

- **Range**: 101 – 410 (Example Prototype)
- **Floor Digit**: The first digit represents the floor (e.g., **2**04 = Floor 2).
- **Index Digits**: The trailing digits represent the specific room location on that floor.

**Why this format?** It allows for instant client-side floor detection without needing a complex lookup table.

---

## 2. Floor Detection Logic

The system uses a simple string extraction method to group alerts during triage.

### Implementation:
```javascript
const getFloor = (roomNumber) => {
    const str = roomNumber.toString();
    return parseInt(str.charAt(0)); // Extracts '3' from '305'
}
```
**Reliability**: This logic handles all standard hotel structures and requires zero backend processing for basic grouping.

---

## 3. Firestore Data Structure (`/rooms`)

The `/rooms` collection acts as the **Ground Truth** for the Staff Dashboard Grid.

```json
{
  "roomNumber": "203",
  "floor": 2,
  "status": "alert", 
  "latestAlert": {
    "type": "FIRE",
    "alertId": "fire-abc-123",
    "guestId": "guest-456"
  },
  "isOccupied": true,
  "metadata": {
    "isVIP": false,
    "hasDisabledAccess": true
  }
}
```

---

## 4. Dashboard Grid Visualization

The Staff Dashboard converts the `/rooms` collection into a **Tactical Floor Map**.

### Grid Layout:
- **Rows**: Grouped by Floor (Floor 4 at top, Floor 1 at bottom).
- **Tiles**: Individual room numbers.

### Color-Coding System (Emergency Triage):
| Color | Status | Definition |
| :--- | :--- | :--- |
| **Danger Red** | `FIRE` | Immediate structural or life threat. |
| **Amber Yellow** | `SECURITY` | Suspicious activity or physical threat. |
| **Pulse Green** | `MEDICAL` | Health emergency requiring immediate AED/Staff. |
| **Sentinel Grey** | `NORMAL` | No active alerts. |

---

## 5. Alert-to-Room Mapping Flow

1. **Trigger**: Guest taps SOS and enters/confirms `roomNumber: 304`.
2. **Append**: The alert document is created with a `roomNumber` field.
3. **Transaction**: A background Cloud Function updates the `/rooms/304` document:
   - Sets `status` to `alert`.
   - Links the `alertId`.
4. **Broadcast**: Dashboard listeners instantly turn the Tile **Red** and scroll to the correct Floor row.

---

## 6. Edge Case Handling

- **Invalid Room Input**: If the user enters a room that doesn't exist (e.g., 999), the system flags the alert as **"UNMAPPED"** and places it in a special "General Alerts" sidebar.
- **Guest Outside Room**: If the user is in the lobby or garden, they can select "Public Area." The map then uses pure GPS coordinates instead of the Room Grid.
- **Duplicate Room Alerts**: If two guests in the same room trigger an SOS, the system merges them under the same Room Tile, showing an indicator: "2 Active Residents."

---

## 7. Validation Strategy Checklist ✅

- [x] Standard 3-digit numbering logic defined.
- [x] First-digit floor detection algorithm mapped.
- [x] Firestore `rooms` collection schema designed.
- [x] Dashboard Grid Triage (Red/Yellow/Green) color-codes set.
- [x] Unmapped/Public Area fallback workflow identified.
- [x] Metadata support for "Disabled Access" included in schema.
