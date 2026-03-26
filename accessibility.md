# SafeStay Accessibility (WCAG) Strategy

This document defines the inclusivity framework for **SafeStay**, ensuring that the platform is reliable and usable for every guest and staff member, especially during the cognitive and physical load of an emergency.

---

## 1. The Inclusivity mandate
In a crisis, a "difficult to use" app is a disconnected app. Accessibility in SafeStay isn't just a compliance check; it is a **safety requirement**.
- **Universal Access**: Ensuring guests with visual, motor, or cognitive impairments can trigger SOS.
- **Stress-Resilient UX**: Designing for "Situational Disability" (e.g., trying to use a phone while running or with shaking hands).

---

## 2. Core WCAG Principles in Emergency Context

### P - Perceivable
- **Redundancy**: Information must be available through multiple senses. If the screen flashes red (visual), the phone must vibrate (tactile) and play an alarm (audio).
- **Contrast**: Maintain a 4.5:1 ratio for text and 3:1 for critical UI components (SOS button).

### O - Operable
- **Safe Targets**: Buttons must be at least **44x44 points** (minimum touch target).
- **Keyboard Control**: Staff must be able to navigate the dashboard using only Tab and Enter keys for maximum speed.

### U - Understandable
- **Clear Status**: Avoid technical jargon. Instead of "Auth Token Expired," use "Please Sign In again."
- **Consistent Navigation**: The SOS button always stays in the same screen location.

### R - Robust
- **Cross-Platform**: Ensure PWA features work across iOS, Android, and Desktop screen readers (VoiceOver/TalkBack).

---

## 3. Screen Reader & ARIA Strategy

SafeStay uses semantic HTML and ARIA labels to provide a "Spoken Interface" for blind or low-vision users.

| Element | ARIA Attribute | Spoken Description |
| :--- | :--- | :--- |
| **SOS Button** | `aria-label` | "Emergency Button. Double tap to send an SOS alert to hotel security." |
| **Status Dot** | `aria-live` | "System status updated: Help is 2 minutes away." |
| **Alert List** | `role="alert"` | Automatically announce new incoming emergencies to staff. |

---

## 4. Multi-Channel Signal Logic (Color Usage)

SafeStay never relies on color alone to convey meaning.

- **Rule**: Every color signal must have a corresponding icon or text label.
- **Example**: 
    - ❌ Red Box (No Label)
    - ✅ Red Box + ❌ Icon + "Fire Alert" Text.

---

## 5. Interaction & Motion

- **Reduced Motion**: Respect `prefers-reduced-motion`. Disable background pulses or glassmorphism blurs if the user has this OS setting enabled (to prevent vertigo/seizures).
- **Focus Indicators**: Use high-contrast "Sentinel Blue" outline for the currently focused element during keyboard navigation.

---

## 6. Language & Cognitive Load

In a panic, reading comprehension drops by 50%.
- **Simple Phrasing**: Use 3-5 word sentences.
- **Direct Commands**: Use "STAY IN ROOM" instead of "We recommend remaining in your current location until further notice."

---

## 7. Edge Cases & Situational Disability

- **Shaking Hands**: Implement a "Long Press" (500ms) or "Large Tapping Zone" for SOS to prevent accidental triggers while running.
- **Low Light/Fog**: High-contrast mode automatically engages if the light sensor detects darkness (if platform supported).
- **Audio Overload**: Support **Haptic Feedback** for noisy environments where alarms can't be heard.

---

## 8. WCAG Testing Checklist ✅

- [x] **Contrast Audit**: All text passes 4.5:1 ratio against background.
- [x] **Screen Reader Walkthrough**: Can the entire SOS flow be completed with eyes closed?
- [x] **Keyboard-Only Test**: Can staff assign and resolve alerts without touching a mouse?
- [x] **Target Size Audit**: All interactive elements $\geq$ 44x44px.
- [x] **Language Audit**: All messages written at a 5th-grade reading level.
- [x] **No-Color-Only Test**: Verify system works in Grayscale mode.
