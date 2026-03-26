# SafeStay PWA Install Strategy

This document outlines the technical and strategic approach to transforming the **SafeStay** Guest PWA into a native-feeling lifeline on the user's mobile device.

---

## 1. Why a PWA for SafeStay?

A Progressive Web App (PWA) is a website that uses modern web APIs to provide a native app-like experience. For **SafeStay**, this is critical because:
- **Zero-Friction Install**: No App Store / Play Store download required (critical in panic).
- **Offline Resilience**: Even if the network drops *after* loading, the app remains functional.
- **Home Screen Presence**: Placing an "SOS" icon on the home screen ensures help is one tap away.
- **Background Sync**: Alerts can be queued locally and sent automatically once a connection returns.

---

## 2. Web App Manifest (`manifest.json`)

The manifest file tells the browser how the app should look and behave when installed.

```json
{
  "name": "SafeStay Emergency",
  "short_name": "SafeStay",
  "description": "Real-time hotel emergency response system.",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#0B0F14",
  "theme_color": "#0B0F14",
  "orientation": "portrait",
  "icons": [
    {
      "src": "/icons/icon-192x192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "/icons/icon-512x512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

### Field Explanations:
- **`display: standalone`**: Removes the browser search bar and UI, making the app feel native.
- **`theme_color`**: Sets the color of the Android status bar to match our "Dark Sentinel" theme (#0B0F14).
- **`start_url`**: Ensures the user always lands on the SOS trigger home screen upon launch.
- **`maskable` icons**: Ensures the icon looks perfect on Android adaptive icon systems.

---

## 3. Service Worker & Caching Concept

The Service Worker is the "middleman" between the app and the network.

### Caching Strategy: **Cache First, then Network**
- **Static Assets**: CSS, JS, and high-frequency Icons (Fire/Medical) are cached permanently.
- **Offline Fallback**: If the network is down during fetch, the Service Worker serves a specialized `offline.html` or the cached SPA shell.
- **Background Sync**: Uses the `sync` event to push queued SOS alerts to Firestore as soon as the user regains 4G/5G/Wi-Fi.

---

## 4. Install Prompt UX (The Sentinel Prompt)

We will **NOT** show the install prompt immediately upon page load (this feels intrusive).

### Trigger Strategy:
1. **Behavioral**: Show after the user has spent **30 seconds** on the app (demonstrated intent).
2. **Action-Based**: Show *after* the user's first successful SOS interaction or "Mark as Safe" event.

### UI Design:
- **Component**: A "Glassmorphism" Bottom Sheet.
- **Microcopy**: 
    - Title: "Install SafeStay for Instant Access"
    - Subtitle: "Add SafeStay to your home screen for faster emergency response and offline help."
- **CTAs**:
    - Primary: **[Add to Home Screen]**
    - Secondary: "Maybe Later" (Dismisses for 24 hours).

---

## 5. Platform-Specific Workflows

### Android Chrome
- Triggers the native `beforeinstallprompt` event.
- SafeStay listens to this event and displays the custom Bottom Sheet.

### iOS Safari
- iOS does not support the `beforeinstallprompt` event yet.
- **The iOS Fallback**: We will detect iOS users and show a small overlay with a "How to Install" guide (Tap Share -> "Add to Home Screen").

---

## 6. Fallback & Edge Case Strategy

- **Unsupported Browsers**: The app remains fully functional as a standard web page. Feature-detection is used to hide "Install" buttons if PWA features are missing.
- **User Ignores Prompt**: If dismissed twice, we stop showing the prompt and instead move the install option to the **Settings Menu** (Screen 9).
- **iOS Push Limitations**: Note that iOS requires the app to be *Added to Home Screen* before it can receive Web Push Notifications from FCM.

---

## 7. Validation Checklist ✅

- [x] Manifest JSON defines `standalone` mode.
- [x] Icons (192, 512, Maskable) mapped.
- [x] Service Worker caching logic defined (Cache-First).
- [x] Install Prompt trigger logic (Delay/Action) set.
- [x] iOS Safari manual instruction flow included.
- [x] Theme colors match the Design System (#0B0F14).
