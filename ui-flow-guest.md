# SafeStay Guest SOS UI Flow

This document defines the zero-friction, panic-friendly user interface flow for guests activating an emergency SOS through the **SafeStay** PWA.

---

## 1. Screen-by-Screen Breakdown

### S1: Home Screen (The Vigilant Base)
- **Purpose**: Baseline readiness and quick-access trigger.
- **UI Elements**: Large center "SOS" button (Pulsating Red), "Need Help Right Now?" text, Profile/Settings icons.
- **User Actions**: Tap "SOS" button.
- **System Response**: Haptic feedback (Vibration); immediate transition to S2.

### S2: Type Selection (The Triage HUB)
- **Purpose**: Rapid classification of the emergency.
- **UI Elements**: 4 Large Cards (Fire, Medical, Security, Other) with high-contrast icons.
- **User Actions**: Tap one category.
- **System Response**: Captures selection; triggers automatic geolocation request.

### S3: Location Logic (The Stealth Layer)
- **Purpose**: Accurate positioning without slowing down the user.
- **UI Elements**: "Detecting your location..." spinner, "Help is being summoned" subheading.
- **Transition**: 
    - If Success: Clear to S4.
    - If Denied: Show **Modal M1** (Room Number Fallback).

### S4: Confirmation HUD (The Reassurance Screen)
- **Purpose**: Confirm alert sent and provide instant comfort.
- **UI Elements**: Green Checkmark, "Alert Sent to Security," "3s Countdown to Cancel" (to avoid false alarms).
- **User Actions**: Wait (proceed) or Tap "Cancel" (abort).

### S5: Status Tracking (The Active HUD)
- **Purpose**: Real-time situational awareness.
- **UI Elements**: Progress bar (Sent -> Accepted -> Arriving), "Staff [Name] is on the way" text, "Staff ETA: 2m".
- **User Actions**: View status or Tap "Open Chat".

### S6: Emergency Chat (The Silent Link)
- **Purpose**: Non-verbal coordination.
- **UI Elements**: Message display area, Quick-reply chips ("Safe", "Injured", "Locked in"), Text input.
- **User Actions**: Type message or tap chip.

### S7: Incident Resolved (The Safety Screen)
- **Purpose**: Closure and post-incident cleanup.
- **UI Elements**: "You are safe", "Staff has closed this incident", "Report Feedback" button.
- **User Actions**: Close app or tap Feedback.

---

## 2. Mermaid UI Flow Diagram

```mermaid
graph TD
    %% Core Screens
    S1[S1: Home Screen] -->|Tap SOS| S2[S2: Type Selection]
    S2 -->|Choose Emergency| S3{S3: Location Check}
    
    %% Branch: Location
    S3 -->|Success| S4[S4: Confirmation HUD]
    S3 -->|Denied/Failed| M1[M1: Room Number Modal]
    M1 -->|Enter Room| S4
    
    %% Branch: Internet
    S4 -->|Offline| M2[M2: Queue & Retry]
    M2 -->|Sync Success| S4
    
    %% Flow Continuation
    S4 -->|Wait 3s| S5[S5: Status Tracking]
    S4 -->|Tap Cancel| S1
    
    %% Interaction Loop
    S5 <-->|Tap Chat| S6[S6: Emergency Chat]
    S5 -->|Staff Resolves| S7[S7: Resolution Screen]
    S7 -->|Close| S1

    %% Edge Cases
    P1[Panic Tapping] -.->|Debounce Logic| S2
    E1[No Internet] -.->|Store in IndexedDB| M2

    %% Styling
    style S1 fill:#0B0F14,stroke:#FF3B30,stroke-width:2px,color:#fff
    style S4 fill:#0B0F14,stroke:#30D158,stroke-width:2px,color:#fff
    style S2 fill:#121821,color:#fff
    style S5 fill:#121821,color:#fff
```

---

## 3. UX Optimization Rules (Panic Logic)

1. **The 2-Tap Rule**: A critical alert (SOS -> Type) must never exceed two taps to reach the server.
2. **Visual Hierarchy**: Active alerts must use **#FF3B30** (Fire Alert Red) or **#4DA3FF** (Active Blue) to drown out secondary UI.
3. **No Keyboards during SOS**: Minimize typing. Use Room Number fallback *only* if GPS fails.
4. **Haptic Assurance**: Every tap in the SOS sequence must trigger a physical vibration on the phone.
5. **Progressive Reassurance**: The UI should never be "silent." Use pulsing animations to show the app is "thinking" or "communicating."

---

## 4. UX Microcopy Examples

- **Trigger**: "Emergency SOS" (Bold, 32px)
- **Selection**: "What is the emergency?" (Calm, 18px)
- **Wait State**: "Detecting your location... hang tight."
- **Confirmation**: "Help is on the way. Don't close this window."
- **Status Update**: "Security Team Alpha has accepted your call."
- **Fallback**: "GPS Failed. Please enter your Room Number."

---

## 5. Edge Case UX Handling

- **Panic Tapping**: Buttons are disabled for 500ms after a tap to prevent accidental double-jumps.
- **Slow Loading**: A skeleton screen or "Sentinel Pulse" loading animation is used to prevent the user from thinking the app has crashed.
- **Permission Denial**: A non-dismissible modal (M1) appears with a simple numeric keypad for room entry.
- **Offline Mode**: A "No Internet - Retrying..." toast appears at the top, but the UI keeps the user in the "Alert Sent" state to maintain calm.

---

## 6. Validation Checklist ✅

- [x] Full step-by-step journey defined.
- [x] < 2 taps to initiate triage.
- [x] Fallback modal (M1) for location handled.
- [x] Offline state (M2) handled.
- [x] Mermaid diagram shows all branches and transitions.
- [x] Panic-proof copy and rules in place.
