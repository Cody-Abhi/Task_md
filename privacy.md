# SafeStay Legal & Privacy Framework

This framework ensures that **SafeStay** operates with transparency, user trust, and legal compliance (with focus on India's DPDP Act 2023).

---

## 1. Data Collection Breakdown

| Data Point | Purpose | Usage | Storage Policy |
| :--- | :--- | :--- | :--- |
| **GPS Location** | Immediate Responder Dispatch | Used to pinpoint guest location on staff dashboard. | Deleted 24h after incident closure. |
| **Emergency Type** | Triage & Equipment Prep | Classifies the response (Fire vs Medical). | Stored for statistical reporting (Anonymized). |
| **Timestamp** | Audit Trail & Performance | Measures response time and sequence of events. | Permanent (Compliance requirement). |
| **Chat Messages** | Coordination | Real-time instructions between guest and staff. | Deleted 48h after incident closure. |
| **Room Number** | Fallback Location | Manual location in case GPS is inaccurate/denied. | Deleted after check-out. |
| **Guest Identity** | Personalization | Notifies staff of guest name/medical needs (if any). | Linked to PMS; not stored in SafeStay. |

---

## 2. Privacy Policy (PWA Footer Snippet)

**Effective Date: March 26, 2026**

Your safety is our priority, but so is your privacy.

**1. What We Collect:**
When you activate an SOS, we collect your precise GPS location, room number, and the nature of your emergency.

**2. Why We Collect It:**
This data is used **exclusively** to facilitate rapid emergency response. We do not use your data for marketing or tracking outside of active incidents.

**3. Data Protection:**
All data is encrypted in transit and at rest. Access is restricted to authorized hotel security and medical staff only.

**4. Your Control:**
You can stop sharing your location at any time by closing the app or revoking browser permissions.

**5. Emergency Statement:**
SafeStay is a life-safety tool. Data processing is based on the "Essential Interests" of the user during life-threatening situations.

---

## 3. Consent Flow (UX Design)

### The "Safety First" Modal
**Scenario**: Triggered when the user first opens the SOS interface or clicks "Activate SOS".

- **Title**: Your Safety Matters
- **Icon**: 🛡️ (SafeStay Minimalist Shield)
- **Copy**: 
  "To send help exactly where you are, SafeStay needs your location. We ONLY access this info during an active emergency."
- **Primary Action (High Contrast Blue)**: 📍 Allow Location
- **Secondary Action (Subtle Ghost Button)**: 🏠 Enter Room Number Instead

**UX Rationale**:
- **Redundancy**: GPS often fails indoors. Providing a "Room Number" fallback ensures the system works even if the user denies permissions or has bad signal.
- **Micro-Copy**: Transparent language ("ONLY during active emergency") reduces "Big Brother" anxiety.

---

## 4. India Legal Awareness (DPDP Act 2023)

### Practical Implications for SafeStay:
The **Digital Personal Data Protection Act (DPDP), 2023** is India's primary framework for data privacy.

1. **Consent-Based Processing**: SafeStay must obtain "Clear and Informed" consent before processing GPS data.
2. **Medical Emergency Provision**: The Act allows processing personal data without explicit consent if it is necessary for responding to a "Medical Emergency" or "Threat to Life." However, SafeStay maintains a "Consent-First" design for better trust.
3. **Data Minimization**: We only collect the bare minimum (Location + Type). Storing "Guest Hobbies" or "Food Preferences" in this module would be a violation.
4. **The Right to Erasure**: Users have the right to request deletion. Our automatic "24h Deletion Policy" proactively complies with this principle.

---

## 5. Safety & Ethics Principles

1. **Consent-Always**: Never track a user's location in the background without an active UI session.
2. **Contextual Use**: Emergency data is "Radioactive"—it should only exist where it is needed and disappear when the crisis is over.
3. **Transparency**: The user must always see a visual indicator (e.g., "Live Location Sharing Active") when data is being sent.
4. **No Third-Party Access**: We never share incident data with advertisers or non-essential third parties.
5. **Human in the Loop**: AI may triage, but a human (Staff) must always verify the emergency.

---

## 6. Validation Checklist ✅

- [x] Data collection table completed
- [x] Privacy policy snippet (Copy-ready)
- [x] Consent modal text defined
- [x] DPDP Act context simplified
- [x] Ethics checklist defined
