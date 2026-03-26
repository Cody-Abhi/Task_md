# SafeStay Theme Strategy

This document defines the architectural approach for the **SafeStay Dynamic Theme System**, ensuring optimal visibility for both high-stress emergency response and routine administrative tasks.

---

## 1. The "Emergency-First" Principle
SafeStay defaults to **Dark Mode (Sentinel Dark)**. 
- **Low Light Visibility**: Hotels often experience power cuts or dim lighting during emergencies. Dark mode reduces screen glare and eye strain.
- **Alert Contrast**: Vibrant danger colors (Red, Orange) "pop" more effectively against a dark background, ensuring staff don't miss critical SOS prompts.

---

## 2. Theme Architecture (CSS Variables)

SafeStay uses a semantic variable mapping to ensure an instant, flicker-free theme switch.

```css
/* Core Mapping Example */
:root {
  --bg-primary: #0B0F14;
  --bg-secondary: #121821;
  --text-primary: #FFFFFF;
  --text-secondary: #A0AEC0;
  --accent-emergency: #FF3B30;
  --glass-opacity: 0.15;
}

[data-theme='light'] {
  --bg-primary: #F5F7FA;
  --bg-secondary: #FFFFFF;
  --text-primary: #1C1C1E;
  --text-secondary: #4A5568;
  --accent-emergency: #D70015; /* Slightly darker for readability on light */
  --glass-opacity: 0.05;
}
```

---

## 3. Curated Color Palettes

### 🌙 Sentinel Dark (Default)
- **Primary Background**: `#0B0F14` (Deep Charcoal)
- **Surface/Card**: `#121821` (Tonal Gray)
- **Primary Text**: `#FFFFFF` (High Contrast White)
- **Secondary Text**: `#8E8E93` (Subtle Muted)

### ☀️ Admin Light
- **Primary Background**: `#F5F7FA` (Soft Cloud)
- **Surface/Card**: `#FFFFFF` (Pure White)
- **Primary Text**: `#1C1C1E` (Onyx)
- **Secondary Text**: `#636366` (Slate Gray)

---

## 4. Toggle UX & Persistence

- **Location**: Top-Right User Menu or Dashboard Settings.
- **Interaction**: A smooth **Sun/Moon Icon Toggle**.
- **Persistence**: 
    1. Save selection to `localStorage.getItem('safestay-theme')`.
    2. Apply the theme attribute `document.documentElement.setAttribute('data-theme', theme)` immediately on script load to prevent "Flash of Unstyled Content" (FOUC).

---

## 5. System Preference Detection

SafeStay respects the user's OS-level preferences by default unless a manual override exists.
- **Logic**: Use `window.matchMedia('(prefers-color-scheme: dark)')`.
- **Sync**: If the user changes their Windows/MacOS theme while the dashboard is open, SafeStay updates instantly.

---

## 6. Accessibility & Contrast

- **WCAG Compliance**: All text/background combinations in both modes target **AA (4.5:1)** contrast ratios.
- **Color-Blind Friendly**: Status indicators (Live/Offline) use both color AND iconography (Dot, Cloud, Shield) to ensure usability for color-blind staff.
- **Focus States**: High-visibility glowing borders added for keyboard navigation in both themes.

---

## 7. Edge Case Handling

- **Theme Transition**: Use a `0.3s ease-in-out` CSS transition on the background-color to prevent jarring visual shifts during a mission-critical switch.
- **Image Handling**: (Future) Invert subtle decorative icons or update Map styles to match the theme (via Google Maps `styles` array).

---

## 8. Validation Checklist ✅

- [x] "Emergency Dark" default established.
- [x] Semantic CSS variable mapping (`--bg-primary`, etc.) set.
- [x] Light Mode palette defined for administrative parity.
- [x] LocalStorage persistence and FOUC prevention logic mapped.
- [x] `prefers-color-scheme` auto-detection verified.
- [x] Accessibility contrast-ratio targets (AA) confirmed.
- [x] Smooth theme transition (0.3s) animation rule set.
