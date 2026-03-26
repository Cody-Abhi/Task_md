# SafeStay State Management Strategy

This document defines the data-flow architecture for **SafeStay**, ensuring that real-time emergency data is synchronized across the Guest and Staff experiences with zero latency and high reliability.

---

## 1. The "Lightweight Core" Approach
SafeStay bypasses heavy state libraries (like Redux or MobX) in favor of the **React Context API** combined with **Custom Hooks**.
- **Why?**: In an emergency, we need the fastest execution path. Context API is native, requires zero additional bundle size, and is perfectly suited for the "Broadcast" nature of Firebase Firestore listeners.

---

## 2. Global vs. Local Partitioning

| State Type | Management Tool | Examples |
| :--- | :--- | :--- |
| **Global (Critical)** | React Context | Auth User, Active Alerts, Live Messages, Staff GPS. |
| **Local (Volatile)** | `useState` | Search input, Modal open/close, Form validation Errors. |
| **Cached (Offline)** | IndexedDB / Sync | Offline SOS Queue, App Settings, Translation JSONs. |

---

## 3. Context Architecture (`/shared/context`)

We use **Context Splitting** to prevent a single update from re-rendering the entire application.

- **`AuthContext`**: Manages the Firebase Auth subscriber (User object, roles, sign-in status).
- **`AlertContext`**: The "Heart" of the app. Owns the real-time listener for the `/alerts` collection.
- **`MessageContext`**: Manages the incident-specific chat real-time listeners.
- **`SystemContext`**: Manages the System Health Indicator state and Theme (Dark/Light).

---

## 4. Real-time Data Flow Pattern

SafeStay follows a unidirectional "Stream" pattern.

1. **Observe**: Firestore Listener (`onSnapshot`) detects a change in the backend.
2. **Commit**: The Listener callback updates the State inside the relevant Provider.
3. **Notify**: React triggers a re-render for only the components consuming that specific context.
4. **Respond**: UI reflects the new status (e.g., Alert tile turns Green when resolved).

---

## 5. Custom Hooks Layer (`/shared/hooks`)

Components never access Context directly. They use hooks for clean encapsulation.

- `useAlerts()`: Returns `{ alerts, loading, error }`.
- `useDispatch()`: Provides functions to update alert statuses or assign staff.
- `useSystemHealth()`: Returns the current connection state (**🟢/**🔴).

---

## 6. Performance & Optimization

- **Selective Consumption**: Components only subscribe to the context they need.
- **Memoization**: Use `useMemo` for heavy alert filtering (e.g., "Active" vs "Resolved") to prevent re-calculating on every tick.
- **Lazy Initializers**: Firestore listeners are only attached when a relevant screen is mounted.

---

## 7. Error Handling & Resilience

- **Listener Failures**: If a Firestore listener disconnects, the context clears the `loading` state and sets an `error` flag, triggering the System Health Indicator to turn **🔴 Red**.
- **Stale Data Prevention**: On logout or tab-close, all listeners are explicitly unsubscribed to prevent memory leaks and "ghost" notifications.

---

## 8. Edge Cases

- **Rapid-Fire Updates**: If 10 updates happen in 1 second, React batching ensures only 1 re-render occurs.
- **Offline Transitions**: When the user goes offline, the context retains the "Last Known Good State" from the cache.
- **Cross-Tab Sync**: (Future) Use `BroadcastChannel` to ensure the Theme or Auth state stays synced across multiple browser tabs.

---

## 9. Validation Checklist ✅

- [x] Context vs Local state separation defined.
- [x] Context splitting strategy (Auth/Alert/System) set.
- [x] Unidirectional data flow (Firestore -> Context -> UI) mapped.
- [x] Logic encapsulation via custom hooks established.
- [x] Memoization and Batching rules for performance confirmed.
- [x] Unsubscribe logic for memory-leak prevention verified.
- [x] Offline state "Last Known Good" protocol identified.
