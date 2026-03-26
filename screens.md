# SafeStay Screen Inventory

This document serves as the complete inventory of screens required for the **SafeStay** platform. 

---

## 👤 Guest PWA Screens (Mobile-First)

### 1. Home / SOS Screen
- **Purpose**: High-stakes starting point for the app.
- **UI Elements**: Large center "SOS" button (pulsating), "Need Help Right Now?" microcopy, Quick-access Map preview.
- **Trigger**: App Launch / URL Access.
- **Exit Action**: Tap SOS (Goes to S2).

### 2. Emergency Type Selection
- **Purpose**: Rapid classification for triage.
- **UI Elements**: 4 High-contrast Cards (Fire, Medical, Security, Other), Back button.
- **Trigger**: Tap SOS Button from S1.
- **Exit Action**: Tap Category (Goes to S3).

### 3. Location Permission / Room Input
- **Purpose**: Establishing the "Where" of the crisis.
- **UI Elements**: "Detecting Location" spinner, "Enter Room Number" manual input fallback.
- **Trigger**: Automated after S2 selection.
- **Exit Action**: Proceed after capture (Goes to S4).

### 4. SOS Loading Screen
- **Purpose**: Maintaining calm during server sync/handshake.
- **UI Elements**: "Sentinel Pulse" animation, "Transmitting Alert..." text.
- **Trigger**: Location captured from S3.
- **Exit Action**: API Success (Goes to S5).

### 5. Confirmation Screen
- **Purpose**: Instant reassurance that help is dispatched.
- **UI Elements**: Persistent success checkmark, "Help is coming" text, "Cancel SOS (3s)" countdown.
- **Trigger**: Backend acknowledgment of SOS.
- **Exit Action**: Countdown ends (Goes to S6).

### 6. Status Tracking Screen
- **Purpose**: Real-time updates on staff arrival.
- **UI Elements**: Vertical progress stepper (Sent -> Accepted -> Arriving), Staff Name, ETA ticker.
- **Trigger**: Auto-transition after 3s from S5.
- **Exit Action**: Tap "Chat" (Goes to S7) or Tap "Map" (Goes to S8).

### 7. Chat Screen
- **Purpose**: Low-bandwidth, non-verbal coordination.
- **UI Elements**: Thread view, Keyboard, "Safe/Not Safe" quick-chips, Media/Photo attachment button.
- **Trigger**: Active SOS status bar / Chat icon.
- **Exit Action**: Back button / Resolves from S6.

### 8. Map & Navigation Screen
- **Purpose**: Guidance and safe-path extraction.
- **UI Elements**: Floor-plan overlay, Live "You" pin, Nearest Exit highlighted, Staff arrival marker.
- **Trigger**: Map icon on S6.
- **Exit Action**: Standard Back nav.

### 9. Settings / Language Toggle
- **Purpose**: Preference management for non-emergency states.
- **UI Elements**: Theme Toggle (Dark first), Language selection (English/Hindi), Legal Links (Privacy).
- **Trigger**: Profile/Cog icon on S1.
- **Exit Action**: Save & Back to S1.

---

## 🖥️ Staff Dashboard Screens (Desktop-First)

### 10. Dashboard Main View
- **Purpose**: Primary mission control and situational awareness.
- **UI Elements**: Sidebar Nav, Global Statistics Header, Room Tile Grid (100% width), Mini-map sidebar.
- **Trigger**: Dashboard Login / Sentinel Home.
- **Exit Action**: Click Alert Tile (Goes to S11).

### 11. Alert Details Modal
- **Purpose**: Focused response management for a specific room.
- **UI Elements**: Alarm Type, Room Context, Timestamps (KPI tracking), "Accept Alert" primary button.
- **Trigger**: Click any active Alert Tile on S10.
- **Exit Action**: Accept (Closes and updates grid) or Close.

### 12. Staff Chat Panel
- **Purpose**: Coordination with Guest and Dispatch team.
- **UI Elements**: Multi-pane chat (active incidents), Status Toggles (In-progress/Resolved), Activity Log.
- **Trigger**: Left Sidebar "Communications" icon or S11 Chat button.
- **Exit Action**: Sidebar Navigation.

### 13. Reports / Export Screen
- **Purpose**: Post-incident auditing and KPI review.
- **UI Elements**: Date range picker, Incident List, "Export PDF/CSV" button, KPI Performance Charts.
- **Trigger**: Sidebar "Reports" icon.
- **Exit Action**: Sidebar Navigation.

### 14. Settings / System Config
- **Purpose**: Operational setup (Staff roles, Floor plan uploads).
- **UI Elements**: User management, Notification Sound volume, Google Maps API key config, Hotel metadata.
- **Trigger**: Sidebar "Settings" icon.
- **Exit Action**: Sidebar Navigation.

---

## 🛡️ Edge Case Overlays (Stateless)

These are not full screens but **Universal UI Components**:
- **Offline Mode Overlay**: A non-intrusive red banner at the top: "Offline - Alerts will queue locally."
- **Network Timeout Error**: A modal popup with a "Retry Connection" primary action.
- **Permission Blocked Alert**: Inline warning text instructing the user to enable GPS via browser settings.

---

## ⚡ Inventory Summary ✅

- **Total Screens**: 14 (9 Guest, 5 Staff).
- **Primary Design Principle**: Emergency triage is reachable in ≤ 2 taps on mobile and ≤ 1 click on desktop.
- **Technology Stack**: React/Vite (Frontend), CSS Variables (Tokens), Firestore (Sync).
