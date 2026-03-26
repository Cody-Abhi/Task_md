# SafeStay Project Handover Document

This document serves as the primary technical guide for onboarding new developers, maintainers, or organizations to the **SafeStay** Emergency Response Platform.

---

## 1. Project Overview
- **Goal**: Real-time, high-stakes emergency dispatch for hotels.
- **Project Name**: SafeStay
- **Firebase Project ID**: `crise-mesh`
- **Current Version**: `v0.1.0-alpha` (Hackathon Prototype)

---

## 2. Tech Stack & Architecture
- **Frontend**: Vite + React + Vanilla CSS (Sentinel Design System).
- **Backend**: Firebase Firestore (Real-time DB), Cloud Functions (Dispatch Logic).
- **Auth**: Google Sign-In (Staff) + Anonymous Auth (Guest).
- **Notifications**: Firebase Cloud Messaging (FCM).
- **Maps**: Google Maps JavaScript API.

---

## 3. Folder Structure (`/src`)
- `/guest`: All PWA-specific components and logic.
- `/staff`: All Dashboard-specific components and logic.
- `/shared`: Cross-domain UI components, hooks, and context.
- `/shared/context`: Real-time state management (Auth/Alerts/System).
- `/shared/firebase`: SDK initialization and data-access layers.

---

## 4. Setup Instructions

1. **Clone the Repo**:
   ```bash
   git clone [repository-url]
   cd safe-stay
   ```
2. **Install Dependencies**:
   ```bash
   npm install
   cd functions && npm install
   ```
3. **Environment Configuration**:
   Create a `.env` file in the root with the following keys:
   - `REACT_APP_FIREBASE_API_KEY`
   - `REACT_APP_GOOGLE_MAPS_API_KEY`
4. **Local Development**:
   ```bash
   npm run dev
   ```

---

## 5. Firebase Configuration Kernel
- **Firestore**: Requires specific composite indexes defined in `firestore.indexes.json`.
- **Security Rules**: Deployed via `firestore.rules`. Ensure `guest` and `staff` roles are correctly mapped.
- **FCM**: Server Key must be mirrored in Cloud Functions environment variables.

---

## 6. Real-time Data Flow (Single Source of Truth)
- **Listeners**: Established in `AlertContext`.
- **Flow**: `Firestore Snapshot` -> `AlertContext State` -> `UI Consumption`.
- **Write Path**: Handled exclusively via `useDispatch` hook to maintain transactional integrity.

---

## 7. Maintenance & Release Operations
- **Deployment**: Use [safestay_deployment_checklist.md](file:///C:/Users/gg/.gemini/antigravity/brain/d550f364-96fc-4506-87e6-a1599d37595f/safestay_deployment_checklist.md).
- **Versioning**: Follow SemVer instructions in [safestay_versioning_strategy.md](file:///C:/Users/gg/.gemini/antigravity/brain/d550f364-96fc-4506-87e6-a1599d37595f/safestay_versioning_strategy.md).
- **Monitoring**: Check Firebase Console "Health" and "Functions Logs" daily.

---

## 8. Troubleshooting Common Issues
| Issue | Likely Cause | Resolution |
| :--- | :--- | :--- |
| Map not loading | API Key Restriction | Verify HTTP Referrer in Google Cloud Console. |
| SOS not triggering | Cold start / Permission | Hit endpoint once; check Cloud Function logs. |
| Notifications fail | Token mismatch | Clear FCM token in browser and refresh. |

---

## 9. Future Improvements Roadmap (Next Steps)
- [ ] Offline Floorplan Sync (SVG-based).
- [ ] Biometric Auth for Staff Login.
- [ ] Integration with Physical Hotel IoT Alarms.

---

## 10. Validation Checklist ✅
- [x] Project overview and tech stack documented.
- [x] Setup and environment instructions clear.
- [x] Folder structure and Firebase kernel mapped.
- [x] Data flow and listener logic explained.
- [x] Troubleshooting guide with common fixes included.
- [x] Maintenance and release protocols linked.
- [x] Future roadmap identified.
- [x] Final Handover Template artifact finalized.
