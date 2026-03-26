# SafeStay Comprehensive Testing Scenarios

This document defines 10 rigorous, real-world stress tests for the **SafeStay Emergency Platform**, simulating panic, hardware failure, and infrastructure load.

---

## 1. Scenario: Building-Wide Fire 🔥

- **Setup**: 10 Guest devices on different floors; 1 Staff Dashboard active.
- **Steps**: Simultaneous SOS triggers from 10 rooms within 5 seconds.
- **Expected Behavior**: Dashboard reflects all 10 red pulses; Grid headers show correct alert count.
- **Edge Case**: 2 Staff members attempt to accept the same room alert.
- **Success Criteria**: All alerts registered; zero data loss; distinct "Accept" attribution.

---

## 2. Scenario: Critical Medical Emergency 🏥

- **Setup**: Guest on 1st Floor; Staff Responder on 4th Floor.
- **Steps**: Guest triggers Medical SOS. Staff accepts and begins movement.
- **Expected Behavior**: Guest PWA shows "Help Arriving" + "ETA: [X]s" updates every 10s.
- **Edge Case**: Staff battery dies during response.
- **Success Criteria**: SOS status remains "Assigned" until explicitly resolved; location freezes safely.

---

## 3. Scenario: Active Security Threat 🚨

- **Setup**: Guest in Room 202; Staff using "Tactical Chat".
- **Steps**: Guest triggers Security SOS. Staff enters private chat for coordination.
- **Expected Behavior**: Guest sees "Staff Assigned" but NOT the internal tactical coordination logs.
- **Edge Case**: Guest attempts to refresh PWA during the threat.
- **Success Criteria**: Data persists across refreshes; Tactical logs remain private.

---

## 4. Scenario: The "Zone Out" (Offline SOS) 📵

- **Setup**: Guest device in Airplane Mode. 
- **Steps**: Guest taps Fire SOS. 10 seconds later, Internet is restored.
- **Expected Behavior**: PWA shows "Queued - Sending soon". Firebase `enablePersistence` syncs once online.
- **Edge Case**: Guest closes app before reconnecting.
- **Success Criteria**: Data syncs on app restart; Staff receives alert with original `createdAt` timestamp.

---

## 5. Scenario: The "Dying Sentinel" (Low Battery) 🔋

- **Setup**: Staff device at 5% battery; Low Power Mode active.
- **Steps**: Responder tracks Guest for 2 minutes.
- **Expected Behavior**: Dashboard warns "Officer [Name] - Low Battery / Signal Throttled".
- **Edge Case**: GPS frequency drops to 30s intervals.
- **Success Criteria**: UI reflects "Stationary/Stale" status instead of flickering.

---

## 6. Scenario: Chaos Mode (Multi-User Pulse) 🌪️

- **Setup**: 20 Rooms triggering different alert types simultaneously.
- **Steps**: Dashboard observer filters list by "Fire" only.
- **Expected Behavior**: List view instantly re-sorts; non-fire markers on map turn transparent.
- **Edge Case**: Rapid switching between "List" and "Grid" views under load.
- **Success Criteria**: UI maintains 60fps; no "dead-locks" in Firestore listeners.

---

## 7. Scenario: The "Wall" (iOS Safari Constraints) 🍏

- **Setup**: iOS 17 device; Safari browser.
- **Steps**: Guest locks screen; background location tracking should continue.
- **Expected Behavior**: PWA uses `Geolocation API` within standard Safari background allowances.
- **Edge Case**: iOS "Low Power Mode" kills the background process.
- **Success Criteria**: PWA sends "Final Known Position" before being throttled.

---

## 8. Scenario: Android Chrome Stability 🤖

- **Setup**: Google Pixel; Android 14.
- **Steps**: Trigger "Add to Home Screen"; open from standalone icon.
- **Expected Behavior**: App opens without URL bar; full-screen SOS button visible.
- **Edge Case**: App-switching between SafeStay and Phone app.
- **Success Criteria**: Notification shade remains "SafeStay Active" for quick re-entry.

---

## 9. Scenario: The "Ghost Link" (3G Slow Sync) 📶

- **Setup**: Network throttled to 3G (250kbps / 300ms latency).
- **Steps**: Guest sends chat message "Front door locked".
- **Expected Behavior**: Local-optimistic rendering (Message appears instantly for Guest; "Sending..." state).
- **Edge Case**: Packet loss during Firestore write.
- **Success Criteria**: Message eventually syncs; Staff sees correct order in chat history.

---

## 10. Scenario: Quota Wall (Mass-SOS Stress Test) 🏗️

- **Setup**: Firebase test script triggers 500 writes in 1 minute.
- **Steps**: Observe Firebase Console usage / Dashboard performance.
- **Expected Behavior**: Dashboard debouncing prevents browser crash. 
- **Edge Case**: Reaching 80% of Firestore daily free tier.
- **Success Criteria**: Proactive "Usage Alert" sent to monitoring Slack/Email; system remains functional.

---

## 11. Edge Case Handling Mastery

- **Conflict**: 2 staff members resolving the same alert -> Atomically check `status` before write.
- **Visual**: Alert appears, then disappears -> Handle "Deleted" snapshots gracefully in the Grid.
- **Identity**: Guest clears cookies during SOS -> Use `localStorage` backup for Guest Session recovery.

---

## 12. Final Validation Checklist ✅

- [x] All 10 mission-critical scenarios defined.
- [x] Panic/Stress simulations (Fire/Chaos) mapped.
- [x] Hardware failure (Low Battery/Offline) mitigation established.
- [x] Platform-specific constraints (iOS/Android) addressed.
- [x] Multi-user collision and real-time sync checkpoints created.
- [x] Final Comprehensive Testing Scenarios artifact finalized.
