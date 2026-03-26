# SafeStay Staff Dashboard UI Flow

This document defines the high-end, real-time control system architecture for the **SafeStay Staff Dashboard**, optimized for situational awareness and rapid decision-making.

---

## 1. Dashboard Structure Overview

The dashboard follows a **"Command Center"** layout to maximize info-density without clutter.

- **Sidebar (Utility & Nav)**: Minimalist icons for Dashboard, Reports, Staff Management, and Settings.
- **Top Header (System Health)**: Title "SafeStay Sentinel", Live Digital Clock, "Active Emergencies" counter, and System Health indicator (Green dot for "Connected").
- **Main Grid (Vigilant Tile System)**: A dynamic grid of 100+ room tiles. Tiles are neutral until an alert is triggered.
- **Right Panel (Situational Map)**: Interactive hotel floor plan showing live guest and staff positions.
- **Bottom/Side Panel (Live Activity Feed)**: A scrolling log of every system event (Alerts, Assignments, Resolutions).

---

## 2. Component Flows & Interaction

### A. Room Grid & Alert Discovery
- **Idle State**: Room tiles are deep obsidian (#0B0F14) with subtle grey numbers.
- **Active Alert**: Tile background shifts to alert color (Red/Yellow/Green) and starts a **Pulse Animation**.
- **User Action**: Click Tile.
- **Result**: Transition to **Alert Details Modal**.

### B. Alert Details Modal (The Decision Hub)
- **Data Display**: Emergency Type (e.g., FIRE), Room Number, Guest Name, Time Elapsed, GPS Accuracy.
- **Primary Actions**:
    - **Accept**: Assigns current user to the incident.
    - **Navigate**: Expands Right Map Panel and plots the route.
    - **Chat**: Opens the "Silent Link" comms window.

### C. Status Progression Logic
- **Pending (Red)**: Alert is unassigned. Audio siren plays every 30s.
- **Assigned (Blue)**: Staff has clicked "Accept." Guest is notified. Siren stops.
- **In-Progress (Pulsating Blue)**: Staff is at the room (Location-based trigger or manual toggle).
- **Resolved (Green -> Hidden)**: Staff clicks "Resolve." Tile reverts to neutral after 5s.

### D. Map & Navigation Synergy
- **Staff Markers**: Blue icons showing real-time location.
- **Guest Markers**: Red pulsing pin at the alert source.
- **Interaction**: Clicking a Map Marker also opens the Alert Details Modal, unifying the Grid and Map views.

---

## 3. Mermaid Dashboard Flow

```mermaid
graph TD
    %% Core Dashboard View
    DB[Sentinel Dashboard] -->|Real-time Incoming| AT[Alert Tile: PULSING]
    
    %% Alert Actions
    AT -->|Click Tile| AM[Alert Modal]
    AM -->|Click Accept| AS[Status: ASSIGNED]
    AS -->|Auto-Open| MP[Map Panel: Live Route]
    
    %% Communication & Navigation
    AS <-->|Open Chat| CH[Chat Interface]
    MP -->|Staff Arrival| IP[Status: IN-PROGRESS]
    
    %% Resolution Flow
    IP -->|Click Resolve| RS[Resolution Screen]
    RS -->|Save Summary| DB
    
    %% Branches & Edge Cases
    AT -->|Multi-Alert| TG[Triage List: Severity Sorted]
    TG --> AM
    
    AS -->|Logout/Disconnect| ER[Alert Queue: Re-enters Pending]
    ER --> DB

    %% Styling
    style DB fill:#0B0F14,stroke:#4DA3FF,color:#fff
    style AT fill:#FF3B30,stroke:#fff,color:#fff
    style AM fill:#121821,stroke:#fff,color:#fff
    style RS fill:#30D158,color:#fff
```

---

## 4. Edge Case Handling

- **Multiple Alerts at Once**: The Room Grid automatically floats "Active Alerts" to the top-left using a priority algorithm (Fire > Security > Medical).
- **No Staff Available**: If an alert is unassigned for > 60s, the "System Health" indicator flashes **Orange**, and an automated SMS escalation is triggered.
- **Alert Already Assigned**: If a second staff member clicks an assigned tile, the UI shows **"Assigned to: [Name]"** and disables the "Accept" button, allowing only "Assist" (opens chat).
- **Staff Logout mid-task**: If a staff member disconnects during an active SOS, the server detects the socket closure and reverts the alert to **"Pending"** for other staff to see.

---

## 5. UX Microcopy

- **Notification**: "URGENT: Room 402 - FIRE ALERT"
- **Interaction**: "Assigning yourself to Room 402..."
- **Confirmation**: "Successfully assigned. Open Navigation?"
- **Closure**: "Case #102 resolved. Room status cleared."
- **Clock**: "Sentinel Time: 19:42:05"

---

## 6. UX Rules for High-Stakes Dashboards

1. **The 1-Click Accept**: Staff must be able to take ownership of an incident with exactly **one click** from the home screen.
2. **Visual Dominance**: Active alerts must use 100% saturation and motion (Pulse) to ensure they are never missed among 100+ neutral tiles.
3. **Information Density vs. Clarity**: Use **"Hover Disclosure"** for secondary data (like guest check-in date) to keep the initial view focused strictly on the crisis.
4. **Immediate Sync**: Every state change (Accept/Resolve) must reflect on ALL staff dashboards in **< 500ms** to prevent double-assignment.

---

## 7. Validation Checklist ✅

- [x] Full "Command Center" dashboard structure defined.
- [x] Room Grid triage and priority logic mapped.
- [x] Alert Detail Modal and Status Flow finalized.
- [x] Map interaction and staff tracking integrated.
- [x] Mermaid diagram covers multi-alert and resolution branches.
- [x] Edge cases (Staff logout/Network lag) addressed.
