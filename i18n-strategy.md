# SafeStay Multi-language (i18n) Strategy

This document defines the architectural approach to internationalization (i18n) for **SafeStay**, ensuring that all users can receive help in their native language during high-stress crises.

---

## 1. Why i18n is Critical for Emergency UX
In a state of panic, cognitive load is high. Reading a second language becomes significantly slower and more error-prone. Providing localized content (specifically Hindi for India) ensures that:
- **Triage Accuracy**: Guests correctly identify the type of emergency (e.g., Fire vs Medical).
- **Reduced Anxiety**: "Help is on the way" is more comforting in a native tongue.
- **Silent Coordination**: Direct chat replies can be tapped quickly in the user's primary language.

---

## 2. Language Architecture

SafeStay uses a **JSON-based Key-Value System** for translations. 
This separates the logic from the content, allowing for easy addition of more languages (e.g., Spanish, Arabic) in the future.

### Structure:
- `i18n/en.json` (English - Default)
- `i18n/hi.json` (Hindi)

### Example Translation Objects:

#### `en.json`
```json
{
  "sos_button": "Need Help Right Now?",
  "sos_sub": "Press and hold to activate",
  "emergency_fire": "Fire",
  "emergency_med": "Medical",
  "status_sent": "Alert Sent",
  "help_on_way": "Help is on the way"
}
```

#### `hi.json`
```json
{
  "sos_button": "क्या आपको मदद चाहिए?",
  "sos_sub": "सक्रिय करने के लिए दबाकर रखें",
  "emergency_fire": "आग",
  "emergency_med": "चिकित्सा",
  "status_sent": "अलर्ट भेज दिया गया",
  "help_on_way": "मदद आ रही है"
}
```

---

## 3. Core Emergency Translations (MANDATORY)

Every key used in the UI must be translated to prevent "Default Text" leak.

| Key | English | Hindi | Context |
| :--- | :--- | :--- | :--- |
| `nav_home` | Home | होम | Sidebar/Nav |
| `status_accepted` | Staff Accepted | स्टाफ ने स्वीकार किया | Progress Bar |
| `chat_safe` | I am safe. | मैं सुरक्षित हूँ। | Quick Reply Chip |
| `chat_trapped` | Help! I am trapped. | बचाओ! मैं फंस गया हूँ। | Quick Reply Chip |
| `btn_cancel` | Cancel SOS | एसओएस रद्द करें | Confirmation screen |

---

## 4. UI Integration & Toggle UX

### Design Rules:
- **Location**: The language selector is placed in **S9: Settings Screen** and during the **Initial Onboarding** (if any).
- **Visual**: Use native script names (e.g., "English", "हिन्दी") rather than flags to avoid regional ambiguity.
- **Instant Switch**: No page refresh. Changing the language updates the React/Vite state globally.

### Persistence:
The selected language code (e.g., `en` or `hi`) is stored in `localStorage`. Upon app launch, SafeStay checks for this value; if missing, it defaults to the browser's `navigator.language`.

---

## 5. Implementation Strategy

1. **Strict No-Hardcoding**: No strings allowed in JSX/HTML. All text must use a translation hook:  
   `<h1>{t('sos_button')}</h1>`
2. **Missing Key Fallback**: If a key is missing in `hi.json`, the system must default to the `en.json` value rather than showing an empty space or a raw key.
3. **Scalability (RTL)**: While Hindi is LTR (Left-to-Right), the structure is built to support RTL (Arabic/Hebrew) by dynamically changing the `dir` attribute on the `<body>` tag.

---

## 6. Emergency UX Constraints

- **Plain Language**: Avoid bureaucratic jargon. Use "Fire" instead of "Structural Conflagration."
- **Character Count**: Hindi characters often take up 15-20% more horizontal space. UI components (Buttons/Cards) must be designed with **flexible heights** to avoid text truncation.
- **Clarity Over Grammar**: In a crisis, "Help is Coming" is better than "A security professional has been dispatched to your current location."

---

## 7. Validation Checklist ✅

- [x] English and Hindi JSON structures defined.
- [x] All 14 screen keys categorized for translation.
- [x] Language toggle UX localized to S9 (Settings).
- [x] LocalStorage persistence logic mapped.
- [x] Fallback-to-English protocol established.
- [x] Flexible UI layout rules for script-width differences.
