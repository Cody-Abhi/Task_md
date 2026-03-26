# SafeStay Authentication System Design

This document defines the identity and access management (IAM) framework for **SafeStay**, ensuring friction-free emergency access for guests and secure, verified access for responders.

---

## 1. Dual-Flow Authentication Architecture

### Flow A: Guest (Anonymous)
- **Mechanism**: `signInAnonymously(auth)`.
- **Purpose**: Immediate access to the SOS button without registration screens.
- **Trigger**: Automatic on Guest landing page if no session exists.

### Flow B: Staff (Verified)
- **Mechanism**: `signInWithPopup(auth, googleProvider)`.
- **Primary**: Google Sign-In (Hotel Work Account).
- **Secondary**: Email/Password for legacy or admin back-up.
- **Purpose**: Access to high-stakes dispatch dashboard.

---

## 2. User Lifecycle & Role Assignment

### The `onAuthStateChanged` Pipeline
On any login (Guest or Staff), the system triggers the following logic:

1. **Check Persistence**: Check if a document exists in `users/{uid}`.
2. **First-Run Initialization**: If no document exists:
   - **Guest**: Create doc with `role: 'guest'`.
   - **Staff**: (Phase 2) Role is matched against a pre-authorized email list or default to `guest` if unverified.
3. **Data Payload**:
   ```json
   {
     "userId": "uid_123",
     "role": "staff|guest",
     "email": "user@hotel.com",
     "createdAt": "serverTimestamp()",
     "lastActive": "serverTimestamp()"
   }
   ```

---

## 3. Global Auth State Management

- **Context**: `AuthContext` wraps the entire application.
- **Listener**: `useEffect` hook running `onAuthStateChanged`.
- **State Exposed**:
  - `user`: The raw Firebase Auth object.
  - `profile`: The Firestore `users` document (contains the `role`).
  - `loading`: Boolean to prevent UI flickering during state resolution.

---

## 4. Route Protection & Guards

| Route Pattern | Required Role | Unauthenticated Action |
| :--- | :--- | :--- |
| `/guest/*` | `guest` OR `staff` | Auto-login Anonymous. |
| `/staff/*` | `staff` ONLY | Redirect to `/login`. |
| `/login` | Public | If `isStaff`, redirect to `/staff/dashboard`. |

---

## 5. Error Handling & Session Persistence

### Error Scenarios:
- **`auth/popup-closed-by-user`**: Show a subtle toast: "Sign-in cancelled. Please try again."
- **`auth/network-request-failed`**: "Connection lost. Retrying authentication..."
- **`auth/unauthorized-domain`**: (Internal Log) Verify Firebase Console domain whitelist.

### Persistence:
- **Strategy**: `browserLocalPersistence`.
- **Timeout**: Token auto-refresh handled by Firebase SDK. Manual logout clears local state.

---

## 6. Testing Strategy & Checklist

1. **Guest Friction Test**: Open incognito -> Verify auto-anon-login -> Verify SOS access.
2. **Staff Role Guard**: Log in as Guest -> Manually type URL `/staff/dashboard` -> Verify redirect to `/login`.
3. **Google Auth Sync**: Log in via Google -> Verify specific email domains are correctly role-assigned.
4. **Offline Persistence**: Log in -> Refresh offline -> Verify `AuthContext` restores `user` from cache.

---

## 7. Validation Checklist ✅

- [x] Guest Anonymous vs Staff Google flows defined.
- [x] Initial User Document creation logic mapped.
- [x] `AuthContext` and global state listener established.
- [x] Role-based protected route logic (Guard) defined.
- [x] Multi-layer error handling for auth failures included.
- [x] Session persistence and token refresh rules set.
- [x] Role-assignment logic (guest/staff) confirmed.
- [x] Final Auth System Design artifact finalized.
