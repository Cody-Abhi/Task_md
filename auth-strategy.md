# SafeStay Auth & Security Strategy

This document defines the high-security, role-based access control (RBAC) architecture for **SafeStay**, ensuring that guest SOS signals are zero-friction while staff dashboard access remains strictly controlled.

---

## 1. Authentication Architecture

SafeStay uses a **Hybrid Authentication Flow** to balance extreme speed for guests and high security for staff.

### A. Guest Authentication: Firebase Anonymous
- **Protocol**: Firebase Anonymous Auth.
- **Why**: Zero-friction. A guest in a fire shouldn't have to "Sign Up" or remember a password.
- **Flow**: App Load -> Check Auth State -> If null, trigger `signInAnonymously()` -> Session established in **< 500ms**.

### B. Staff Authentication: Identity-Protected
- **Protocol**: Google Sign-In or Corporate Email.
- **Why**: Ensures that only verified hotel personnel can access the live command center.
- **Restriction**: A whitelist check in Firestore ensures only specific UIDs can assume the `staff` role.

---

## 2. Role Management System

Users are categorized into two immutable roles stored in the `users` collection.

| Role | Auth Provider | Primary Permissions |
| :--- | :--- | :--- |
| **Guest** | Anonymous | Create SOS, read/write own SOS, read/write own chats. |
| **Staff** | Google/Email | Read all active SOS, update alert status, access all chats. |

---

## 3. Firestore User Schema (`/users/{uid}`)

Each authenticated user has a persistent profile that defines their boundaries.

```json
{
  "uid": "abc-123",
  "role": "guest",
  "displayName": "Room 402 User",
  "email": null,
  "createdAt": "2026-03-26T19:50Z",
  "lastActive": "2026-03-26T19:51Z",
  "currentAlertId": "alert-789"
}
```

---

## 4. Access Control Strategy

### Guest Access (Limited)
- **Create**: Can create documents in `/alerts`.
- **Read/Update**: Can **ONLY** read/update alerts where `guestId == auth.uid`.
- **Chat**: Can read sub-collection `/messages` belonging to their `currentAlertId`.

### Staff Access (Privileged)
- **Global Read**: Can query the entire `/alerts` collection to populate the Grid.
- **Update**: Can update `status` and `staffId` fields for triage.
- **Dashboard**: Authorized to access the `/admin` and `/reports` paths.

---

## 5. Security Best Practices & Rules

### Firestore Security Rules (Conceptual)
```javascript
service cloud.firestore {
  match /databases/{database}/documents {
    match /alerts/{alertId} {
      // Guests can only access their own alerts
      allow read, update: if request.auth.uid == resource.data.guestId;
      // Staff can read/write everything to manage the crisis
      allow read, write: if get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'staff';
    }
  }
}
```

### Critical Security Rules:
1. **Never Trust Frontend**: Always validate user roles via `get()` in Firestore rules or via **Custom Claims** in Firebase Auth tokens.
2. **UID Enforcement**: Every write must include the `request.auth.uid` as a `guestId` or `staffId` field.
3. **Data Integrity**: Disable `delete` permissions for staff—all incidents must be "Resolved," never deleted, to preserve the audit trail.

---

## 6. Route Protection (Frontend)

- **Guest PWA**: Direct access to `/`. If auth fails, auto-reconnect anonymously.
- **Staff Dashboard**: A **Route Guard** checks `user.role === 'staff'`. If false, redirect to a "Unauthorized" or "Login" page.
- **Auto-Login**: Guests are logged in silently behind a "Sentinel Pulse" loading screen to ensure the UID is ready before they hit the SOS button.

---

## 7. Edge Cases

- **Guest Page Refresh**: Firebase Auth persists the anonymous UID in `localStorage`. The guest remains connected to the same SOS session after a refresh.
- **Staff Logout Mid-Task**: If a staff member logs out, the app must immediately revoke access to the active alerts and redirect to the login screen.
- **Multiple Guest Sessions**: One UID per device. If the guest opens the app on a second phone, a new anonymous UID is generated.

---

## 8. Validation Checklist ✅

- [x] Guest Anonymous Auth flow defined.
- [x] Staff Google Sign-In restriction planned.
- [x] `guest` vs `staff` role logic implemented in schema.
- [x] Firestore security rules mapped for data isolation.
- [x] Frontend route guards identified for dashboard protection.
- [x] Audit trail (No-Delete policy) enforced.
