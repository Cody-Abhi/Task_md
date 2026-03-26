# SafeStay ETA Calculation Strategy

This document defines the mathematical and architectural approach for representing Estimated Time of Arrival (ETA) to both guests and responders, providing psychological reassurance during a crisis.

---

## 1. The Psychology of ETA
In an emergency, seconds feel like minutes. For a guest, knowing that help is **"2 minutes away"** is the difference between total panic and a controlled wait. For staff, it provides a benchmark for operational efficiency.

---

## 2. Core Data Inputs

The ETA engine requires three persistent data streams:
1. **Target Coordinates**: The `lat/lng` of the Guest (from the `alerts` document).
2. **Responder Coordinates**: The `lat/lng` of the Assigned Staff (from the `/staffLocations` collection).
3. **Movement Speed**: A constant value representing average indoor/outdoor walking speed (Set to **1.4 m/s** for a fast walk/jog).

---

## 3. Calculation Logic (The "Sprint" Model)

For the prototype, SafeStay uses the **Haversine Formula** to calculate the Great-Circle distance, followed by a time-over-velocity calculation.

### The Formula:
- **Distance ($d$)**: Haversine distance between Staff and Guest.
- **Time ($t$)**: $d / v$ (where $v = 1.4$ m/s).
- **Buffer**: Add a **30-second constant buffer** for "Door Negotiation" (entering elevator, opening room door).

### Example:
- **Distance**: 150 meters.
- **Calculation**: $150 / 1.4 = 107$ seconds.
- **Buffer**: $+30$ seconds = $137$ seconds.
- **Result**: ~2.5 Minutes.

---

## 4. Real-time Update Mechanism

1. **Trigger**: Every time the staff member's position updates in Firestore (throttled to every 15 seconds).
2. **Recalculation**: The client app triggers the ETA function.
3. **Broadcast**: The updated `eta` value is written to the active alert document.
4. **Display**: Direct sync to the Guest's Status Tracking screen.

---

## 5. UI Display & Uncertainty Strategy

| Recipient | Display Format | Rule |
| :--- | :--- | :--- |
| **Guest** | "Help arriving in ~2 mins" | Never show exact seconds. Use "minutes" for calm phrasing. |
| **Staff** | "ETA to Room: 90s" | Use seconds/minutes for precise operational tactical data. |
| **Uncertain** | "Staff Dispatched" | Fallback if GPS signal is lost; avoid displaying outdated ETA. |

---

## 6. Handling Edge Cases

- **Staff Static**: If the staff member hasn't moved for $>60$ seconds, the ETA displays as **"Staff delayed/en-route"** to manage expectations.
- **No Location**: If either party loses GPS signal, the ETA is hidden, replaced by the room-based manual instruction: *"Security is on Floor 3."*
- **Indoor Jitter**: If the distance jumps wildly, a **Moving Average filter** is applied to the last 3 samples to smooth the time-remaining value.

---

## 7. Future Roadmap: High Fidelity
- **Multi-Floor Verticality**: Calculate stair-climb time vs elevator-wait time based on floor delta.
- **Google Directions**: Use the `Directions API` for guests in outdoor public areas (e.g., Hotel Beach/Garden).
- **History-based Learning**: Adjust the speed constant based on actual historical response times for that specific staff member or hotel wing.

---

## 8. Validation Checklist ✅

- [x] Speed constant (1.4 m/s) and Door-buffer (30s) defined.
- [x] Haversine distance-based calculation logic set.
- [x] 15-second update throttle established for performance.
- [x] Visual phrasing strategy (~mins) for guest reassurance mapped.
- [x] Jitter-reduction protocol identified.
- [x] Fallback logic (Staff Static/No GPS) documented.
