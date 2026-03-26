# SafeStay Component Folder Structure

This document defines the architectural blueprint for the **SafeStay Codebase**, ensuring that the project remains modular, searchable, and scalable as it evolves from a prototype to a production-grade system.

---

## 1. Root Directory Architecture

SafeStay uses a **Sub-domain Partitioning** strategy to separate the Guest and Staff experiences while centralizing shared logic.

```text
/src
  ├── /guest          # Guest-specific screens & logic (PWA)
  ├── /staff          # Staff-specific screens & logic (Dashboard)
  ├── /shared         # The "Platform Core"
  │   ├── /components # Generic UI primitives (Buttons, Cards)
  │   ├── /hooks      # Reusable business logic (useAuth, useAlerts)
  │   ├── /firebase   # Centralized SDK wrappers & Auth/Store logic
  │   ├── /theme      # CSS variables, tokens, and mode-switching
  │   └── /utils      # Helper functions (Time, Math, Localization)
  ├── /design-system  # Storybook-style documentation/tokens
  └── /docs           # Architectural diagrams & PRDs
```

---

## 2. Component Categorization

To prevent a flat "Component Graveyard," files are grouped by their **Architectural Role**.

- **UI Primitives (`/shared/components`)**: Pure, atomic components with no business logic (e.g., `GlassButton.jsx`, `StatusDot.jsx`).
- **Layout Components**: Structural wrappers (e.g., `StaffLayout.jsx`, `GuestFrame.jsx`).
- **Feature Components**: Domain-specific logic-heavy components.
    - `/guest/sos/SOSButton.jsx`
    - `/staff/feed/ActivityLogItem.jsx`

---

## 3. Naming Conventions

Strict casing rules ensure consistency across multiple developers.

| Item | Convention | Example |
| :--- | :--- | :--- |
| **Components** | `PascalCase` | `RoomMap.jsx` |
| **Hooks** | `camelCase` (prefix `use`) | `useRealtimeAlerts.js` |
| **Utils/Logic** | `camelCase` | `formatTimestamp.js` |
| **Folders** | `kebab-case` | `activity-feed/` |
| **Styles** | `kebab-case` | `main-dashboard.css` |

---

## 4. Firebase Integration Pattern (`/shared/firebase`)

All Firebase calls are centralized to prevent "SDK Leakage" into UI components.

- `config.js`: The SDK initialization and export.
- `auth.js`: Wrappers for `signInAnonymously` and `googleSignIn`.
- `firestore.js`: Typed CRUD wrappers for the `alerts`, `rooms`, and `activityLogs` collections.
- `functions.js`: Callers for escalation and dispatch cloud functions.

---

## 5. Modular Hooks Strategy (`/shared/hooks`)

Hooks encapsulate the "Brain" of the application, keeping components "Light."

- `useAuth()`: Manages session state, roles, and profile syncing.
- `useAlerts()`: A real-time listener hook that returns the active alert state.
- `useHaptics()`: Triggers phone vibration for Guest notifications.

---

## 6. Feature-Based Organization (Colocation)

SafeStay follows the principle of **Locality of Behavior**. Logic, styles, and tests related to a specific feature live together.

**Example: `/staff/dashboard`**
- `AlertGrid.jsx` (UI)
- `AlertGrid.css` (Styles)
- `mapAlertData.js` (Feature-specific util)
- `AlertGrid.test.js` (Validation)

---

## 7. Scalability & Edge Case Guardrails

- **Avoid Deep Nesting**: Limit folder depth to 3 levels. If a feature gets too deep, it becomes its own sub-domain in `/shared`.
- **Anti-Coupling**: A component in `/guest` should **never** import directly from `/staff`. They must share via `/shared`.
- **Duplicate Prevention**: If a feature is used in more than 2 sub-domains, it is immediately promoted to `/shared`.

---

## 8. Validation Checklist ✅

- [x] Root directories (`/guest`, `/staff`, `/shared`) defined.
- [x] PascalCase/camelCase naming rules established.
- [x] Firebase layer centralized in `/shared/firebase`.
- [x] Hooks-first business logic strategy set.
- [x] Colocation principle (Colocating styles/utils with features) mapped.
- [x] Coupling guardrails (No cross-domain imports) identified.
- [x] 3-level nesting depth limit confirmed.
