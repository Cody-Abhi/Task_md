# SafeStay User Stories

Detailed scenarios covering emergency response, user panic, and system edge cases for the SafeStay ecosystem.

---

## 👤 Guest User Stories

### 1. Fire Emergency Panic
**Scenario**: Smoke starts filling the room; user is coughing and disoriented.  
**User Goal**: Notify hotel security of the fire and get immediate evacuation help.  
**Steps**: Opens PWA -> Taps large red SOS button -> Taps "Fire" icon.  
**System Response**: Captures GPS; triggers high-priority alert on Staff Dashboard; shows "Fire Help Dispatched" on Guest UI.

### 2. Medical Emergency (Heart Issue)
**Scenario**: User feels sudden chest pain and cannot speak clearly.  
**User Goal**: Get a medical team to the room without needing to talk on a phone.  
**Steps**: Opens PWA -> Taps SOS -> Taps "Medical" icon.  
**System Response**: Transmits "Medical Alert" to staff; displays "Medical Team Alerted" and starts a countdown for staff response.

### 3. Suspicious Activity (Security Alert)
**Scenario**: User hears someone trying to force the door handle late at night.  
**User Goal**: Discreetly call for security without making noise.  
**Steps**: Opens PWA -> Taps SOS -> Taps "Security" -> Taps "Door Breach".  
**System Response**: Notifies security silently; opens hidden chat window for silent updates between guest and staff.

### 4. User Denies Location Permission
**Scenario**: User is privacy-conscious and clicks "Block" on the location prompt during SOS.  
**User Goal**: Still get help even without automatic GPS data.  
**Steps**: Taps SOS -> Clicks "Block" on browser popup -> Taps "Enter Room Number" on fallback modal -> Types "402".  
**System Response**: Acknowledges Room 402 as the location; alerts staff with "Manual Location Verification Required."

### 5. No Internet during SOS
**Scenario**: User is in a Wi-Fi dead zone/basement during an emergency.  
**User Goal**: Ensure the alert eventually reaches staff once connection is found.  
**Steps**: Taps SOS -> "No Connection" warning appears -> Taps "Retry".  
**System Response**: Stores alert in IndexedDB; background sync triggers automatically as soon as internet is restored; notifies user "Alert Sent via Recovery Sync."

### 6. Accidental SOS Trigger
**Scenario**: User taps the SOS button while trying to check hotel amenities.  
**User Goal**: Cancel the alert before staff is dispatched to avoid embarrassment.  
**Steps**: Taps SOS -> Sees 3-second countdown -> Taps "Cancel" button.  
**System Response**: Stops alert transmission; shows "SOS Cancelled" confirmation; logs the event as "False Alarm (User Cancelled)."

### 7. User Wants Status Update
**Scenario**: Alert is sent, but guest is anxious and wants to know exactly where help is.  
**User Goal**: See live progress of the response team.  
**Steps**: Views active SOS screen -> Observes status bar moving from "Accepted" to "Arriving."  
**System Response**: Updates UI in real-time as staff moves; shows "Staff Member [Name] is 2 minutes away."

### 8. User Sends Message to Staff
**Scenario**: Guest trapped in bathroom; needs to tell staff the door is jammed.  
**User Goal**: Provide specific situational details to responders.  
**Steps**: Taps "Chat" icon on active SOS screen -> Types "Door jammed, please bring tools."  
**System Response**: Delivers message to assigned staff dashboard; shows "Staff Read" receipt to guest.

### 9. Finding the Nearest Exit
**Scenario**: Fire alarm is ringing throughout the floor; user needs to evacuate.  
**User Goal**: Find the safest exit route without using elevators.  
**Steps**: Taps "Exit Map" on PWA home -> Views highlighted evacuation route for current floor.  
**System Response**: Displays high-contrast static map of the floor plan with "You Are Here" and "Emergency Stairs" highlighted.

### 10. Low Battery Situation
**Scenario**: User is in an emergency and phone battery is at 2%.  
**User Goal**: Send the alert before the device shuts down.  
**Steps**: Taps SOS -> Types "Battery dying, room 305" in chat -> Device shuts down.  
**System Response**: Immediate persistent write to Firestore; Staff receives alert even though guest is now "Offline"; Last known location is pinned on the map.

---

## 👨💼 Staff User Stories

### 11. Staff Receives Alert Instantly
**Scenario**: Security guard is monitoring the dashboard when a red "FIRE" banner flashes.  
**User Goal**: Immediate awareness of the location and type of emergency.  
**Steps**: Observes dashboard -> Hears siren sound -> Sees "Room 512: FIRE ALERT."  
**System Response**: Plays high-priority audio alert; highlights Room 512 in pulsating red on the floor grid.

### 12. Staff Accepts Alert
**Scenario**: Incident commander sees an unassigned medical alert.  
**User Goal**: Take responsibility for the incident and signify "Help is Coming."  
**Steps**: Clicks "Accept" on the alert card in the dashboard.  
**System Response**: Updates alert status to "Assigned"; triggers "Staff is coming" notification on the Guest's PWA.

### 13. Staff Navigates to Guest
**Scenario**: Staff is on the 2nd floor and needs to reach Room 512 quickly.  
**User Goal**: See the most efficient route and guest's live location.  
**Steps**: Switches to "Map View" on staff tablet -> Follows navigation marker.  
**System Response**: Shows guest's GPS pin relative to staff position; provides "Floor 5" shortcut view.

### 14. Real-Time Chat Coordination
**Scenario**: Staff needs to know if the guest is conscious before arriving.  
**User Goal**: Gather pre-arrival intelligence via text.  
**Steps**: Opens chat on alert card -> Types "Are you injured? Can you reach the door?"  
**System Response**: Establishes 1-on-1 socket connection; provides read receipts and typing indicators.

### 15. Handling Multiple Alerts
**Scenario**: A small kitchen fire triggers 3 alerts from adjacent rooms simultaneously.  
**User Goal**: Triage and group related incidents to avoid duplicate dispatches.  
**Steps**: Selects multiple alert cards -> Clicks "Group as Single Incident" -> Assigns "Fire Team Alpha."  
**System Response**: Consolidates alerts on the map; notifies all 3 guests that "Team Alpha" is managing the localized fire.

### 16. Status Progression Updates
**Scenario**: Staff reaches the guest room and begins treatment.  
**User Goal**: Update the Command Center that the situation is "In Progress" but under control.  
**Steps**: Taps "Arrived" on staff PWA -> Taps "Treatment Started."  
**System Response**: Updates Dashboard status; logs timestamps for "Response Time" KPI; guest UI changes to "Help has Arrived."

### 17. Staff Tracking Enabled
**Scenario**: Supervisor needs to see where all security staff are during a power outage.  
**User Goal**: Visual distribution of manpower across the property.  
**Steps**: Switches dashboard to "Sentinel Map" -> Views blue staff markers.  
**System Response**: Updates staff positions every 10 seconds via background geolocation pings.

### 18. Resolving Incident
**Scenario**: The medical issue is stabilized and the guest is with paramedics.  
**User Goal**: Close the ticket and clear the dashboard for new incidents.  
**Steps**: Clicks "Resolve Incident" -> Types brief resolution summary "Guest stabilized by EMT."  
**System Response**: Archives alert; deletes sensitive location/chat data after 24 hours; reverts room tile to "Normal" status.
