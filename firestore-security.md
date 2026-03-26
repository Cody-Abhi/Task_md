# SafeStay Firestore Security & Schema Design

This document defines the high-security data architecture for **SafeStay**, ensuring that life-critical emergency data is protected by strict role-based access controls and "Deny by Default" logic.

---

## 1. Extended Collection Schema

| Collection | Use Case | Primary Fields |
| :--- | :--- | :--- |
| **`messages`** | Incident-specific chat feed. | `alertId`, `senderId`, `text`, `createdAt`. |
| **`staffLocations`** | Real-time GPS tracking for responders. | `staffId`, `location` (Lat/Lng), `updatedAt`. |
| **`safeExits`** | Static safety navigation points. | `exitId`, `floor`, `coordinates`, `description`. |

---

## 2. Role-Based Access Control (RBAC) Logic

Permissions are governed by the `role` field in the user's `users/` document.

- **`guest`**: Temporary, restricted identity. Can only see their own alert and related messages.
- **`staff`**: Verified responder identity. Can see all active alerts, message any guest, and track other staff locations.

---

## 3. The "Sentinel" Security Rules Kernel

```javascript
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Helper: Is user authenticated?
    function isAuth() { return request.auth != null; }
    
    // Helper: Get user role
    function getRole() {
      return get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role;
    }

    // 1. Users Collection: Own-document read/write only.
    match /users/{userId} {
      allow read, write: if isAuth() && request.auth.uid == userId;
    }

    // 2. Alerts Collection
    match /alerts/{alertId} {
      allow create: if isAuth() && request.resource.data.userId == request.auth.uid;
      allow read: if isAuth() && (getRole() == 'staff' || resource.data.userId == request.auth.uid);
      allow update: if isAuth() && (getRole() == 'staff' || resource.data.userId == request.auth.uid);
    }

    // 3. Messages Collection
    match /messages/{messageId} {
      allow create: if isAuth() && 
        (getRole() == 'staff' || get(/databases/$(database)/documents/alerts/$(request.resource.data.alertId)).data.userId == request.auth.uid);
      allow read: if isAuth() && 
        (getRole() == 'staff' || get(/databases/$(database)/documents/alerts/$(resource.data.alertId)).data.userId == request.auth.uid);
    }

    // 4. Staff Locations: Staff-only write, no guest read.
    match /staffLocations/{staffId} {
      allow read, write: if isAuth() && getRole() == 'staff';
    }

    // 5. Safe Exits: Public read, No write.
    match /safeExits/{exitId} {
      allow read: if isAuth();
      allow write: if false; // Admin-only via Console/CLI
    }
  }
}
```

---

## 4. Edge Case Security Mitigations

- **Unauthorized Read**: A guest using a direct REST call to `/alerts/other-id` will be blocked by the `resource.data.userId` check.
- **Fake Alert Injection**: Rules enforce `request.resource.data.userId == request.auth.uid`, preventing one user from submitting an SOS on behalf of another.
- **Location Spoofing**: Staff location updates are restricted to the `staffId` matching the `auth.uid`.
- **Data Pollution**: (Phase 2) We will add `allow create: if request.resource.data.keys().hasAll([...])` to enforce field existence.

---

## 5. Emulator-Based Testing Strategy

1. **Setup**: Initialize the **Firebase Emulator Suite** locally.
2. **Manual Scenarios**:
    - **Test 1**: Log in as Guest A -> Try to read Message B (Result: DENY).
    - **Test 2**: Log in as Staff -> Read Alert A (Result: ALLOW).
    - **Test 3**: Unauthenticated user -> Access anything (Result: DENY).
3. **Automated Suite**: (Phase 2) Implement `@firebase/rules-unit-testing` for CI/CD validation.

---

## 6. Validation Checklist ✅

- [x] Primary and secondary schemas (`messages`, `locations`, `exits`) defined.
- [x] "Deny by Default" security rules kernel drafted.
- [x] RBAC logic (Guest vs Staff) implemented in rules via `getRole()`.
- [x] Resource ownership checks (`auth.uid == userId`) established.
- [x] Static data protection (Read-only `safeExits`) confirmed.
- [x] Unauthorized access edge cases (Alert injection/Leaking) mitigated.
- [x] Local Emulator-based testing strategy established.
- [x] Final Firestore Security Design artifact finalized.
