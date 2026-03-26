# SafeStay Safe Exit Coordinate System

This document defines the architectural logic for guiding users to safety during a building-level emergency (Fire, Gas Leak, Structural Threat) within the hotel.

---

## 1. The Concept: Predefined Static Safety
In common high-stress emergencies, "Dynamic Routing" (like Waze) is dangerous because it assumes real-time knowledge of hazard locations which might not be available. 

SafeStay uses **Predefined Safe Exits**—static, vetted exit points that have the highest probability of being clear during a crisis. This ensures reliability over complexity.

---

## 2. Floor-wise Mapping Strategy

Hotel layouts are divided into floors. Navigation logic follows a **Floor-Isolation Model**.

### Sample Mapping:
| Floor | Rooms | Exit A (Primary) | Exit B (Secondary) |
| :--- | :--- | :--- | :--- |
| **Floor 1** | 101–110 | Lobby Main Entrance | Rear Pool Access |
| **Floor 2** | 201–210 | Left Wing Stairwell | Right Wing Stairwell |
| **Floor 3** | 301–310 | Left Wing Stairwell | Right Wing Stairwell |
| **Floor 4** | 401–410 | Roof Heli-pad / Fire Stairs | Right Wing Stairwell |

---

## 3. Firestore Data Structure (`/safeExits`)

A global collection of exit points allows for rapid rendering on the Google Maps UI.

```json
{
  "id": "exit-301-A",
  "floorNumber": 3,
  "name": "Left Wing Emergency Stairs",
  "coordinates": {
    "lat": 12.9716,
    "lng": 77.5946
  },
  "description": "Located next to Room 301. Non-elevator stairs.",
  "type": "STAIRWELL",
  "isAccessible": true
}
```

---

## 4. Exit Selection Logic (Triage Navigation)

When a Guest triggers an SOS, the app determines the "Best Case" exit path following this logic:

1. **Floor Detection**: 
   - Primary: Take the first digit of the `roomNumber` (e.g., 204 -> Floor 2).
   - Secondary: Use the mobile device's Barometer/Altimeter (if available).
2. **Filtering**: Fetch all exits where `floorNumber == userFloor`.
3. **Distance Check**: Calculate the distance between `guestLocation` and `exitCoordinates`.
4. **Result**: Recommend the exit with the lowest distance.

---

## 5. Map & UI Integration Plan

### Visual Layer:
- **Guest Marker**: Blue dot (current location).
- **Exit Marker**: Pulsing Green "Safe" icon.
- **Path**: A direct SVG/Canvas line or Directions API path from Guest -> Exit.

### UX Layer:
- **Prominent Label**: "Nearest Safe Exit: Left Wing Stairs"
- **Instruction Card**: "Exit your room, turn left, and head toward the end of the corridor. Do NOT use elevators."
- **One-Tap Navigation**: Opens Google Maps with coordinates if the user is in a large open area (e.g., Hotel Garden).

---

## 6. Edge Case Handling

- **GPS Drift**: Indoor GPS is notoriously inaccurate. SafeStay prioritizes **Room-Number Logic** over GPS coordinates for floor detection.
- **Multiple Equal Exits**: If distances are within 5%, the system suggests both but highlights the one closest to the Main Lobby.
- **Incorrect Room Input**: If the user enters the wrong room, a "Change Room" button is permanently available on the Navigation screen to recalibrate the exit path.

---

## 7. Future Roadmap: Dynamic Hazards
While the current version is static, PRD v2 envisages integrating **Smoke Sensor Metadata**. If a sensor at Exit A detects smoke, the system will automatically re-route all Floor 2 guests to Exit B.

---

## 8. Validation Checklist ✅

- [x] Initial floor-to-room mapping logic defined.
- [x] Firestore `safeExits` schema designed.
- [x] Distance-based triage logic established.
- [x] UI instructions and "Sentinel" green markers planned.
- [x] Room-number fallback for indoor navigation mapped.
- [x] No-Elevator safety policy enforced in UX microcopy.
