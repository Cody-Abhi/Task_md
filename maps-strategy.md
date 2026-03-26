# SafeStay Google Maps Integration Strategy

This document outlines the architectural and design approach for integrating real-time geolocation and navigation features into the **SafeStay** platform using the Google Maps Platform.

---

## 1. API Overview & Setup

The **Google Maps JavaScript API** is the visual engine for SafeStay, providing the spatial context required for life-saving coordination.

### Required APIs to Enable:
1. **Maps JavaScript API**: Renders the core map and markers.
2. **Directions API**: Calculates the quickest pedestrian route to exits or guest rooms.
3. **Places API**: Potentially used for identifying nearby hospitals/police stations during "Other" emergencies.

### API Key Security (Critical)
To prevent unauthorized usage and quota theft:
- **HTTP Referrer Restrictions**: Limit usage only to `safestay-pwa.web.app` (production) and `localhost` (development).
- **API Restrictions**: Specifically restrict the key to only call the 3 APIs listed above.
- **Budget Alerts**: Set a $50 hard-limit cap in the Google Cloud Console to avoid unexpected bills.

---

## 2. Core Features by User Type

### 👤 Guest PWA Map Features
- **My Location**: Real-time blue "Pulse" dot showing currently detected position.
- **Safe Exits**: Green "Shield" markers indicating fire-safe stairwells and evacuation points.
- **Dynamic Pathing**: Visual blue line showing the route from user position to the nearest exit.
- **Native Link**: "Open in Google Maps" button for deep-linking to native GPS if PWA map fails.

### 🖥️ Staff Dashboard Map Features
- **Crisis Visualization**: Red pulsating "SOS" icons at the exact coordinates of active alerts.
- **Sentinel Tracking**: Blue "Staff" markers showing where all security personnel are positioned.
- **Dispatch Route**: A high-visibility route overlay from the assigned staff member to the guest room.
- **Clustering**: Automatically groups multiple alerts in close proximity to prevent UI clutter.

---

## 3. Map UI & Design Plan

### Custom Styling: "Dark Sentinel"
The map will use a custom JSON style to match SafeStay’s dark aesthetics, removing distracting labels (shops, transit) and focusing strictly on architecture and room numbers.

### Marker Legend:
- **Red Marker**: Active Emergency (Pulsating).
- **Green Marker**: Safe Assembly Point / Exit.
- **Blue Marker**: Active Staff Member.
- **Yellow Marker**: Security Concern / Suspicious Activity.

### UI Overlays:
- **Zoom Level Lock**: Automatically zooms to the relevant floor plan when an alert is selected.
- **Compass Header**: High-contrast direction indicator.
- **Accuracy Radius**: A faint translucent circle around the user's pin to indicate GPS margin of error.

---

## 4. Real-Time Sync & Performance Logic

### Firestore Integration:
- Whenever a user’s position changes, it is written to `rooms/{id}/location` or `staff/{id}/location`.
- The Map component listens to these specific document changes and calls `marker.setPosition()` in the browser—avoiding a full map re-render.

### Quota & Cost Optimization:
1. **Throttling**: Limit position updates to once every 10 seconds unless the user is "Active" in a crisis.
2. **Lazy Loading**: Initialize the Map API only when the user navigates to the Map Screen (S8/S10).
3. **Data Caching**: Store evacuation static maps in IndexedDB to show a basic floor plan if the Google Maps API fails to load due to network.

---

## 5. Edge Case Handling

- **Permission Denied**: Immediately show the "Enter Room Number" modal and a static text-based evacuation guide.
- **Low Accuracy**: If accuracy > 50 meters, display a warning: "Precise location unavailable. Please verify room number."
- **Indoor Blind-spots**: Use the last-known "Good Accuracy" point as the starting coordinate for evacuation guidance.
- **API Load Failure**: Fallback to a SVG-based static floor plan hosted on Firebase Hosting.

---

## 6. Validation Checklist ✅

- [x] Maps, Directions, and Places APIs identified.
- [x] Security restrictions defined (HTTP + API level).
- [x] Custom "Dark Sentinel" map theme planned.
- [x] Triage marker logic (Red/Green/Blue) set.
- [x] Real-time movement logic via Firestore defined.
- [x] Cost optimization strategy (Throttling/Lazy-Loading) implemented.
