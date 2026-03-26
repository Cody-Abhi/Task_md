# SafeStay Deployment & Demo Readiness Checklist

This document defines the rigorous DevOps and operational protocols required to move **SafeStay** from the local environment to a live, production-ready state on Firebase.

---

## 1. Pre-Deployment: "The Flight Check" (CRITICAL)

Before running `firebase deploy`, ensure these 7 boxes are checked:

- [ ] **Config Audit**: `firebaseConfig` object injected into the frontend build.
- [ ] **Security Rules**: Firestore Security Rules & Storage Rules deployed and verified.
- [ ] **Indexing**: Composite indexes for `alerts` (e.g., `status` + `timestamp` DESC) created.
- [ ] **API Security**: Google Maps API Key restricted to the production domain (`crise-mesh.web.app`).
- [ ] **Env Secrets**: Firebase Cloud Function environment variables (FCM Server Key, etc.) set via `functions:config`.
- [ ] **Build Validation**: `npm run build` completes with 0 errors and 0 lint warnings.
- [ ] **Bundle Size**: Verify PWA entry point is under the 200KB performance budget.

---

## 2. Deployment Sequence

SafeStay follows a staged deployment to prevent data-function mismatches.

1. **Backend First**: `firebase deploy --only functions,firestore:rules,firestore:indexes`
2. **Atomic Verification**: Check Firebase Console to ensure Functions are "Active" and Indexes are "Building/Ready."
3. **Frontend Sync**: `firebase deploy --only hosting`
4. **Cache Purge**: Verify Service Worker `sw.js` version has incremented to force client updates.

---

## 3. Post-Deployment Verification (The 5-Point Test)

Immediately after deploy, the Release Manager must verify:

1. **The SOS Signal**: Trigger a test SOS from a mobile device; verify staff dashboard receives it in under 2 seconds.
2. **Identity Verification**: Login as a Guest (Anonymous) and Staff (Google Sign-In) successfully.
3. **Real-time Map**: Ensure Google Maps tiles load and staff/guest markers are visible.
4. **Push Notification**: Confirm FCM alert is delivered to the staff device.
5. **System Health**: Verify indicator shows **🟢 Connected** across both PWA and Dashboard.

---

## 4. Emergency Rollback Strategy

If a critical failure is detected (White Screen or SOS Failure):

- **Command**: `firebase hosting:rollback --project crise-mesh`
- **Logic**: Revert to the previous "Stable" tag in GitHub.
- **Data Guard**: If a breaking Firestore schema change was made, manual data migration scripts must be ready to revert fields to their previous structure.

---

## 5. Demo readiness Checklist (The "Pitch" Prep)

Ensure the platform is "Wow-ready" for stakeholders:

- [ ] **Test Data**: Populate 5 "Mock Active Alerts" in different rooms for visual density.
- [ ] **Device Trio**: One desktop (Staff), one iPhone (Guest), one Android (Guest).
- [ ] **Network Redundancy**: Mobile hotspot active in case of conference Wi-Fi failure.
- [ ] **Clean Slate**: Clear browser cache and local storage on all demo devices.
- [ ] **Sentinel Theme**: Set all devices to "Dark Mode" (Primary Brand Voice).

---

## 6. Edge Case Handling

- **Function Cold Starts**: Hit the SOS endpoint once before the demo to "warm up" the Cloud Functions.
- **Quota Warnings**: Check the Firebase "Usage" tab to ensure we are at < 1% of the Spark or Blaze plan limits.
- **API Failure**: Have static floorplan PNGs ready in case Google Maps API reaches a rate limit during the demo.

---

## 7. Validation Checklist ✅

- [x] Pre-deployment config and security audit mapped.
- [x] Staged deployment sequence (Backend -> Frontend) set.
- [x] Post-flight 5-point verification protocol established.
- [x] Atomic Hosting Rollback command identified.
- [x] Demo readiness (Device trio/Net redundancy) defined.
- [x] "Warm up" protocol for Cloud Functions included.
- [x] Maps API rate-limit fallback strategy confirmed.
