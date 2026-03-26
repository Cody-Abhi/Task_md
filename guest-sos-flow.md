# SafeStay Guest Home & SOS Flow Design

This document defines the high-fidelity UI and interaction logic for the **SafeStay Guest PWA Home Screen**, focusing on zero-friction emergency triggers and rapid responder dispatch.

---

## 1. UI Layout: The "Sentinel" Home Screen

### Visual Hierarchy:
- **Header**: Subtle "Sentinel" logo + Status Indicator (Green = System Active).
- **Core Section**: 
  - **Headline**: "Need Help Right Now?" (Font: Outfit Bold, 32pt).
  - **Subtext**: "Press and hold the button below. Help is always one tap away."
- **Primary Action**: The **Central SOS Trigger**.
- **Footer**: "View Floorplan" and "Safety Tips" links (low emphasis).

---

## 2. SOS Button Architecture (The "Pulse")

- **Dimensions**: 240px x 240px Circular.
- **Color**: `#FF3B30` (Emergency Red) with a Glassmorphic overlay.
- **Aesthetics**:
  - **Outer Ring**: Subtle white border (2px).
  - **Glow**: Permanent slow-pulse SVG drop-shadow (Red, 20px spread).
- **Interactions**:
  - **On Touch Start**: Scale down (95%), change glow to high-frequency pulse.
  - **On Touch End (Success)**: Expand and transition to Loading State.

---

## 3. The 3-Step Emergency Flow

### Step 1: Selection (Immediate Overlay)
Upon SOS trigger, a 4-grid overlay appears:
- [🔥] **Fire**
- [🏥] **Medical**
- [🚨] **Security**
- [❓] **Other**

### Step 2: Location Verification
Secondary logic runs in parallel:
- **Success**: "Location Captured Automatically."
- **Failure**: "Help us find you. What is your Room Number?" (Auto-focus Input).

### Step 3: Confirmation
Transition to the **Active Incident Screen**.

---

## 4. Geolocation & Fallback Pipeline

1. **Permission Check**: `navigator.permissions.query({name:'geolocation'})`.
2. **High-Accuracy Capture**: `getCurrentPosition` with `enableHighAccuracy: true`.
3. **Timeout Logic**: If >3s delay, immediately trigger **Room Number Fallback** to avoid waiting.
4. **Data Map**: Lat/Lng is mapped to the nearest Room ID using the [safestay_room_mapping_system.md](file:///C:/Users/gg/.gemini/antigravity/brain/d550f364-96fc-4506-87e6-a1599d37595f/safestay_room_mapping_system.md).

---

## 5. Firestore Alert Creation logic

```javascript
const createAlert = async (type, position) => {
  const alertPayload = {
    userId: auth.currentUser.uid,
    type: type, // fire | medical | security | other
    status: 'pending',
    location: position.coords || null,
    roomNumber: manualRoomInput || null,
    createdAt: serverTimestamp(),
    hotelId: 'crise-mesh-001'
  };
  await addDoc(collection(db, 'alerts'), alertPayload);
};
```

---

## 6. Confirmation Screen & Reassurance
- **Center Visual**: Large Green Checkmark (Animated scale-in).
- **Message**: "Help is on the way. Please stay where you are."
- **Action**: [View Live Status] (Navigates to Status Timeline).
- **Safe Exit**: [View Nearest Exit Path] (Opens Glassmorphic floorplan).

---

## 7. UX Guidelines & Edge Cases

| Scenario | UX Mitigation |
| :--- | :--- |
| **No Internet** | Show Offline Banner; enqueue alert in `IndexedDB`. |
| **Location Denied** | Skip "Detecting..." phase and show large numeric keypad for Room ID. |
| **SOS Double-Tap** | Debounce trigger for 500ms; disable button after first success. |

---

## 8. Validation Checklist ✅

- [x] Home UI follows "Sentinel" minimalist aesthetics.
- [x] SOS Button meets 200px+ size and high-visibility red pulse.
- [x] 4-category emergency selection overlay designed.
- [x] 3-second Geolocation timeout logic defined.
- [x] Room Number fallback UI (numeric pad) established.
- [x] Firestore `alerts` payload includes `serverTimestamp`.
- [x] Post-SOS Confirmation screen focuses on reassurance.
- [x] Final Guest Home & SOS Flow artifact finalized.
