# SafeStay Firebase Backend Foundation

This document defines the server-side configuration and data kernels for **SafeStay**, ensuring a low-latency, secure, and scalable foundation for the real-time emergency responder ecosystem.

---

## 1. Firebase Service Enablement Matrix

SafeStay leverages the full Firebase suite to ensure a zero-infrastructure, event-driven architecture.

| Service | Purpose in SafeStay |
| :--- | :--- |
| **Authentication** | Identity management for Guests (Anon) and Staff (Google). |
| **Firestore** | Real-time "Source of Truth" for alerts, rooms, and chat. |
| **Cloud Functions** | Automated dispatch logic and SMS/Push notification triggers. |
| **Cloud Messaging (FCM)** | High-priority push alerts for the Staff Dashboard. |
| **Hosting** | Global PWA delivery with SSL and custom domain support. |
| **Cloud Storage** | Secure storage for incident photos or voice memos (Phase 2). |

---

## 2. Authentication Configuration

### Providers:
- **Google Sign-In**: Primary identity provider for Hotel Staff (Security/Admin).
- **Email/Password**: Fallback for legacy staff devices or testing.
- **Anonymous Auth**: The critical entry point for Guests, allowed to transition to a persistent identity later if needed.

### Security Note:
- User roles (Staff/Guest) are mirrored in **Firestore Custom Claims** (via Cloud Functions) to enforce deep security at the DB level.

---

## 3. Firestore Database Setup

- **Mode**: Production Mode (Strict security rules first).
- **Location**: `asia-south1` (Mumbai).
- **Why?**: Low latency is mandatory for emergency signaling. Mumbai offers <50ms response times for the primary target demographic.

---

## 4. Initial Schema Design

### Collection: `users`
| Field | Type | Description |
| :--- | :--- | :--- |
| `userId` | String | UID from Firebase Auth. |
| `name` | String | Staff name or Guest alias. |
| `role` | String | `staff` \| `guest` \| `admin`. |
| `createdAt` | Timestamp | Account creation date. |
| `lastActive` | Timestamp | Used for System Health monitoring. |

### Collection: `alerts` (The SOS Kernel)
| Field | Type | Description |
| :--- | :--- | :--- |
| `alertId` | String | Unique CID (Collision-resistant ID). |
| `userId` | String | UID of the reporting Guest. |
| `type` | String | `fire` \| `medical` \| `security`. |
| `status` | String | `pending` \| `assigned` \| [resolved](file:///C:/Users/gg/.gemini/antigravity/brain/b02a8533-3cbd-4822-b79c-7920bd3d354e/task.md.resolved). |
| `location` | LatLng | Geospatial coordinates for mapping. |
| `roomNumber` | String | Physical room ID for indoor dispatch. |
| `createdAt` | Timestamp | Server-side timestamp for audit trail. |
| `assignedStaffId`| String | UID of the responding staff member. |

---

## 5. Backend Best Practices

- **Server-Side Timestamps**: Never trust client clocks. Use `serverTimestamp()` for all `createdAt` and `updatedAt` fields.
- **Flat Schemas**: We avoid deep nesting (e.g., `alerts/messages/...`) to ensure fast, shallow queries on the Staff Dashboard.
- **Sharded Increments**: (Phase 2) If room-level alerts reach high volume, counters will be sharded to prevent Firestore contention.

---

## 6. Validation Checklist ✅

- [x] Firebase Service Matrix (Auth/DB/Functions/FCM/Hosting) defined.
- [x] Auth providers (Google/Email/Anon) specified.
- [x] Firestore region `asia-south1` selected for low-latency.
- [x] `users` collection schema mapped.
- [x] `alerts` collection schema (SOS Kernel) mapped.
- [x] Server-side timestamp mandate established.
- [x] Zero-nesting (Flat Schema) rule set.
- [x] Final Backend Setup artifact finalized.
