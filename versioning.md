# SafeStay Versioning & Changelog Strategy

This document defines the release management framework for **SafeStay**, ensuring that every update is tracked, documented, and professional as the platform scales from prototype to production.

---

## 1. Semantic Versioning (SemVer)
SafeStay follows the industry-standard **SemVer 2.0.0** format to communicate the nature of changes to stakeholders and developers.

### Format: `MAJOR.MINOR.PATCH`
- **MAJOR**: Breaking changes (e.g., core Firebase schema changes, API structure rewrite).
- **MINOR**: New features added in a backwards-compatible manner (e.g., adding Chat, new Dashboard view).
- **PATCH**: Backwards-compatible bug fixes or security patches (e.g., CSS fix, typo in toast message).

**Initial Release Strategy**:
- `v0.1.0`: First stable internal prototype.
- `v1.0.0`: Public-ready production release.

---

## 2. Changelog Architecture (`CHANGELOG.md`)

SafeStay uses the **"Keep a Changelog"** format to ensure entries are human-readable and scannable.

### Categories per Version:
- **[Added]**: For new features.
- **[Changed]**: For changes in existing functionality.
- **[Deprecated]**: For soon-to-be removed features.
- **[Removed]**: For now removed features.
- **[Fixed]**: For any bug fixes.
- **[Security]**: In case of vulnerabilities (High Priority).

---

## 3. The "Sentinel" Release Workflow

To maintain code integrity, developers follow this strict 4-step process for every release:

1. **Local Cleanup**: Run all tests and linting.
2. **Version Bump**: Increment [package.json](file:///c:/Users/gg/Downloads/Resturant/bhukadh/package.json) version.
3. **Log Update**: Add entries to `CHANGELOG.md` under the new version header.
4. **Git Tagging**: Create a release tag in GitHub: `git tag -a v1.1.0 -m "Release v1.1.0"`.

---

## 4. UI Traceability

To ensure staff and guests are using the latest, safest software:

- **Invisible Signature**: The version number is displayed in a subtle, low-opacity text in the footer of the `Guest Home` and `Staff Dashboard` (e.g., `SafeStay v1.0.2-prod`).
- **Update Prompt**: If the PWA detects a new version via the Service Worker, a Toast Notification appears: *"A new version of SafeStay is available. [ RELOAD ]"*.

---

## 5. Documentation & Stewardship

- **Repo-Internal**: The `CHANGELOG.md` lives at the root of the repository.
- **Clarity Rule**: Use "User-First" language. Instead of *"Reduced Firestore query overhead,"* use *"Improved dashboard loading speed by 20%."*

---

## 6. Edge Cases & Safety

- **Emergency Rollbacks**: If `v1.1.0` is unstable, the team immediately reverts to the `v1.0.9` tag. The version number in the footer ensures the team knows exactly which environment is live.
- **Hotfixes**: Rapid patches use the `PATCH` increment (e.g., `v1.1.1`) and are deployed as high-priority CI/CD builds.

---

## 7. Validation Checklist ✅

- [x] SemVer Major/Minor/Patch format confirmed.
- [x] Changelog categorization (Added/Fixed/Changed) set.
- [x] Version header format `[vX.Y.Z] - YYYY-MM-DD` established.
- [x] Git tagging and release workflow defined.
- [x] UI footer visibility rules (Low-opacity) mapped.
- [x] "New Version" Toast notification UX set.
- [x] User-friendly terminology mandate verified.
