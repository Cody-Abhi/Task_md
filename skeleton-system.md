# SafeStay Loading Skeleton Strategy

This document defines the visual continuity framework for **SafeStay**, ensuring that the application feels "instant" even when the network is bottlenecked during a high-stress emergency.

---

## 1. The Perceived Velocity Principle
In an emergency, a blank screen or a spinning wheel induces panic. **Skeleton Loaders** improve perceived performance by showing the user the "Ghost" of the content before it arrives, providing a sense of progress and stability.

---

## 2. High-Impact Usage Areas

SafeStay prioritizes skeletons in areas with the highest daily frequency and highest stakes:
- **Guest Home**: The "Need Help?" button footprint.
- **SOS Timeline**: The chronological steps of help arriving.
- **Staff Alert Grid**: The matrix of room tiles on the dashboard.
- **Activity Feed**: The side-panel event stream.
- **Chat Interface**: Bubble placeholders for incoming messages.
- **Google Maps**: A blurred "Sentinel" container while tiles load.

---

## 3. Design & Animation DNA

### Design Rules:
- **Shape Matching**: Skeletons must exactly match the height, width, and border-radius of the final component.
- **Color Palette**: 
    - **Dark Mode**: Base `#1A1F26`, Highlight `#222933`.
    - **Light Mode**: Base `#E1E4E8`, Highlight `#F0F2F5`.
- **Tonal Layering**: Skeletons should use the same "Glass" opacity as the Sentinel design system.

### Animation Strategy:
- **Effect**: Horizontal Shimmer (Left-to-Right).
- **Timing**: `1.5s` linear loop.
- **Subtlety**: The shimmer gradient should be low-contrast to prevent "Visual Vibration" which can distract staff during a crisis.

---

## 4. Component-Spec Mapping

| Component | Skeleton Shape |
| :--- | :--- |
| **RoomTile** | Rectangular card with 12px corners + small circle for status. |
| **ChatBubble** | Rounded capsule with varying widths (60%, 80%, 40%). |
| **FeedItem** | Thin horizontal strip + square icon placeholder. |
| **SOS Button** | Large 200px circle with a breathing pulse. |

---

## 5. UX Continuity Guidelines

1. **Skeleton-First**: Always render the skeleton if the Firestore data is `null` or `loading`.
2. **Smooth Cross-Fade**: Use a `0.2s` fade-in for the real content to prevent a jarring "snap."
3. **Threshold Control**: If data loads in $<100$ms, skip the skeleton to prevent "Flicker" which confuses the eye.

---

## 6. Performance Considerations

- **CSS-Only**: Use the CSS `linear-gradient` and `animation` properties. Avoid JS-based animation engines.
- **GPU Acceleration**: Use `transform: translateX()` for the shimmer to ensure 60fps even on low-powered PWA devices.

---

## 7. Edge Case Handling

- **Partial Failures**: If the Map fails but the data loads, keep the Map skeleton or transition it to a "Static Error Image."
- **Slow Sync**: If a record takes $>10s$, the skeleton should pulse a darker red to indicate a connection warning.

---

## 8. Validation Checklist ✅

- [x] Skeleton design rules (matching shapes/colors) established.
- [x] Shimmer animation speed (1.5s) and GPU-acceleration set.
- [x] Component-level mapping (Room/Chat/Feed) defined.
- [x] Flicker-prevention threshold (100ms) mapped.
- [x] Smooth cross-fade transition (0.2s) logic set.
- [x] CSS-only performance mandate verified.
