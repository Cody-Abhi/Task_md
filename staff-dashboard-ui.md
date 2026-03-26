# SafeStay Staff Dashboard UI Design

This document defines the interface architecture for the **SafeStay Control Center**, the central nervous system for hotel security and emergency responders.

---

## 1. Dashboard Layout: The "Command Triad"

- **Sidebar (Left, 80px)**: 
  - Minimalistic vertical navigation.
  - Icons: Dashboard (🏠), Alerts (🚨), Map (🗺️), Settings (⚙️).
- **Main Grid (Center, Flexible)**: 
  - Primary operating area for the Floor Grid and Room Tiles.
  - Tonal layering: Dark grey base with glass overlay.
- **Map Panel (Right, 400px)**: 
  - High-precision GIS view for live staff tracking and exit management.

---

## 2. "Sentinel" Glassmorphism UI System

- **Card Texture**: `background: rgba(255, 255, 255, 0.05); backdrop-filter: blur(12px);`.
- **Borders**: `1px solid rgba(255, 255, 255, 0.1)`.
- **Depth**: Suble `box-shadow` with 0px blur for a "cut-out" high-tech feel.
- **Header**: Sticky glass bar with Logo, Real-time Clock, and System Health (Green Pulse).

---

## 3. Floor Grid & Room Tile System

- **Structure**: 
  - Vertical scrollable floors (Floor 1 to Floor 4).
  - Each floor header: "FLOOR [N] - [X] ACTIVE ALERTS".
- **Room Tile Logic**:
  - **Size**: 120x120px square.
  - **Content**: Large room number + optional resident status icon.
  - **Interactions**:
    - **Hover**: 1.05x scale + border glow.
    - **Click**: Opens "Incident Detail Modal" (Room context).

---

## 4. Alert Visualization Color Logic

When an SOS is triggered, the room tile and grid-header adapt instantly:

| Incident Type | Glow Color | CSS Behavior |
| :--- | :--- | :--- |
| **Fire** | #FF3B30 (Red) | Rapid 0.5s Pulse Animation |
| **Medical** | #34C759 (Green) | Steady 1s Breathe Effect |
| **Security** | #FFD60A (Yellow) | Sharp 0.3s Strobe (Priority) |
| **Other** | #0A84FF (Blue) | Tonal Backlight |

---

## 5. Map Panel Container

- **Purpose**: A persistent right-hand pane for the Google Map component.
- **Behavior**: Collapsible to increase Grid visibility for mass-incident management.

---

## 6. Interaction Framework

- **Real-time Sync**: Tiles transition color states via Firestore `onSnapshot` listeners.
- **Modal Entry**: High-speed slide-in from right for "Incident Focus" view.
- **Haptics (Staff Device)**: Vibration trigger on new Red/Yellow alerts.

---

## 7. Validation Checklist ✅

- [x] Command Triad (Sidebar/Grid/Map) layout defined.
- [x] Glassmorphism component tokens (Blur/Transparency) mapped.
- [x] 4-floor room-tile grid system designed.
- [x] Incident-specific color logic (Red/Green/Yellow) established.
- [x] Pulsing/Strobing animation CSS triggers mapped.
- [x] Persistent Map Panel behavior defined.
- [x] Final Staff Dashboard UI Design artifact finalized.
