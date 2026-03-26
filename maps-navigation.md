# SafeStay Guest Maps & Navigation Design

This document defines the spatial awareness and evacuation guidance system for the **SafeStay Guest PWA**, ensuring users can visualize their safety path in real-time.

---

## 1. Google Maps SDK Integration

- **Core Engine**: Google Maps JavaScript API.
- **Why Maps?**: Visual spatial orientation is faster than text in panic situations; bypasses language barriers.
- **Styling**: "Dark Sentinel" custom Map ID (Silver/Dark grey tones to reduce eye strain).

---

## 2. Real-Time Positioning & Accuracy

- **Mechanism**: `navigator.geolocation.watchPosition` with `enableHighAccuracy: true`.
- **User Marker**: Blue dot with a translucent "Accuracy Circle" (shows GPS confidence).
- **Behavior**: Auto-centers map on the user when they are within 100m of a safe exit.

---

## 3. Emergency & Safety Markers

### The SOS Pulse (Primary):
- **Visual**: Red circular marker (#FF3B30) with a recursive CSS pulse animation.
- **Data**: Points to the `alert.location` coordinates.

### Safe Exits (Secondary):
- **Visual**: Green shield icon.
- **Source**: Static `safeExits` Firestore collection.
- **Interactivity**: Tapping an exit shows "Nearest Exit: [Name] - [Distance]".

---

## 4. Evacuation Routing Logic

### Navigation Flow:
1. **Trigger**: Handled automatically when an alert is active.
2. **Visual Path**: A polyline from the User's LatLng to the nearest `safeExit`.
3. **Color**: High-visibility Green (#34C759).
4. **Fallback**: If GPS is weak, show a simple "Arrow" component pointing towards the exit based on compass heading.

---

## 5. Nearby Critical Services (Places API)

- **Search Radius**: 5km.
- **Categories**: `hospital`, `police`.
- **Display**: Small, non-intrusive icons at the edge of the map.
- **CTA**: Tapping opens the native device Maps app for deep-navigation.

---

## 6. UI Controls & Legend

- **Controls**:
  - `[+] / [-]` Zoom.
  - `[Target]` Re-center on me.
  - `[Exit List]` Bottom drawer showing addresses of exits.
- **Map Legend**: Simple overlay: 🔴 My SOS | 🟢 Safe Exit | 🏥 Hospital.

---

## 7. Performance & Resilience

- **Lazy Loading**: Map scripts initialized only after SOS is triggered or user enters the Map tab.
- **Throttling**: WatchPosition updates restricted to once every 2 seconds to save battery.
- **Fail-safes**:
  - **Map Load Failure**: Prompt "Switch to Text Directions" + show Room Number fallback.
  - **Location Off**: Overlay "Enable GPS for Evacuation Guidance" button.

---

## 8. Validation Checklist ✅

- [x] Google Maps SDK "Dark Sentinel" integration defined.
- [x] Live position watch with accuracy circle mapped.
- [x] Pulsing Red SOS marker UI established.
- [x] Safe Exit Green Shield markers and legend defined.
- [x] Nearest-exit Polyline routing logic mapped.
- [x] Nearby Places (Police/Hospital) integration set.
- [x] Location-off and Load-failure fail-safes designed.
- [x] Final Guest Maps & Navigation Design artifact finalized.
