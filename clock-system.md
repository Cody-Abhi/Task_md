# SafeStay Real-time Clock System

This document defines the implementation strategy for the **SafeStay Control Center Chronometer**, providing a constant temporal reference for emergency coordination.

---

## 1. The Temporal Anchor
In a command center, time is the primary axis of success. The real-time clock serves as:
- **Triage Context**: Calculating how long an alert has been "live".
- **Coordination Center**: Ensuring all staff are synchronized to the same second during a lockdown or evacuation.
- **Audit Foundation**: Providing a visual reference for "Current Time" when staff write manual logs or reports.

---

## 2. Display Format & Precision

SafeStay adopts a "Mission Control" visual style.

| Feature | Standard | Reasoning |
| :--- | :--- | :--- |
| **Time Format** | `HH:MM:SS` | 24-hour military time prevents AM/PM confusion. |
| **Precision** | 1-Second Ticks | Seconds provide the "Life" feeling, confirming the app isn't frozen. |
| **Typography** | Monospaced (e.g., `JetBrains Mono`) | Prevents layout "jitter" as numbers change width (e.g., 1 vs 0). |

**Example**: `20:06:45 IST`

---

## 3. Client-Side Update Engine

The clock is architected to be independent of backend latency.

- **Mechanism**: Use a standard JavaScript `setInterval` for 1000ms.
- **Sync**: On initialization, the app fetches the device's local system time.
- **Reliability**: Use `Intl.DateTimeFormat` to ensure localized formatting without external libraries like Moment.js.

---

## 4. UI Placement & Styling

### Location:
- **Staff Dashboard**: Fixed in the **Top-Right Header**, adjacent to the System Health Indicator.
- **PWA (Guest)**: Displayed on the "Help is Coming" screen to track response time.

### Visual Style:
- **Sentinel Glow**: A subtle white outer-glow for maximum legibility against the dark background.
- **Glassmorphism**: Encapsulated in a semi-transparent blur-container to maintain the "Sentinel" aesthetic.

---

## 5. Timezone & Localization

- **Primary**: Use the User's Local Timezone.
- **Suffix**: Display the 3-letter code (e.g., `IST`, `GMT`, `PST`).
- **Resilience**: If the user travels between timezones, the clock updates automatically based on OS events.

---

## 6. Edge Case Handling

- **Tab Inactivity**: Modern browsers throttle `setInterval` for inactive tabs. SafeStay uses the `Page Visibility API` to "Fast-Forward" the clock to the true current time immediately upon the user returning to the tab.
- **System Time Drift**: While rare, if the user's OS time is severely incorrect, a warning icon appears: *"Check System Time."*
- **Server Offset**: (Future) Calculate the delta between the Device Time and the Firebase Server Time to show a "Network Adjusted" clock.

---

## 7. Performance Considerations

- **DOM Minimization**: Update only the text node of the clock element to prevent layout repaints.
- **Battery**: On mobile devices, the seconds display can be toggled off to `HH:MM` if battery hits $<20\%$.

---

## 8. Validation Checklist ✅

- [x] 24-hour `HH:MM:SS` format established.
- [x] Monospaced font requirement for stable layout set.
- [x] 1-second `setInterval` update logic mapped.
- [x] Page Visibility API integration for tab-resume sync documented.
- [x] IST/Local timezone suffix inclusion verified.
- [x] Dashboard header placement (Top-Right) confirmed.
