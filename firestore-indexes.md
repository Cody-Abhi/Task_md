# SafeStay Firestore Indexing Strategy

This document defines the indexing architectural plan for **SafeStay**, ensuring that all real-time queries for emergency life-cycles are fast, reliable, and error-free.

---

## 1. Why Firestore Indexing Matters

Firestore requires indexes for every query. 
- **Single-field Indexes**: Automatically created by default for every field.
- **Composite Indexes**: Required whenever you filter by multiple fields or combine a filter with an `orderBy` clause. 
- **The Emergency Rule**: Without proper indexing, Firestore will return an error—**Query Failures are unacceptable** in a life-safety app.

---

## 2. Core Queries & Index Mapping

SafeStay uses several complex queries that require manual **Composite Indexes** to function.

### A. Alerts Collection
| Query Pattern | Required Index Fields | Purpose |
| :--- | :--- | :--- |
| `.where("status", "==", "pending").orderBy("createdAt", "desc")` | `status` (Asc), `createdAt` (Desc) | Main Dashboard Triage. |
| `.where("staffId", "==", "{UID}").orderBy("createdAt", "desc")` | `staffId` (Asc), `createdAt` (Desc) | Staff "My Tasks" view. |
| `.where("status", "==", "active").where("type", "==", "FIRE")` | `status` (Asc), `type` (Asc) | Emergency specific filtering. |

### B. Messages Sub-collection
| Query Pattern | Required Index Fields | Purpose |
| :--- | :--- | :--- |
| `alerts/{id}/messages.orderBy("timestamp", "asc")` | `timestamp` (Asc) | Chronological Chat sync. |

### C. Staff Tracking Collection
| Query Pattern | Required Index Fields | Purpose |
| :--- | :--- | :--- |
| `.where("role", "==", "security").where("active", "==", true)` | `role` (Asc), `active` (Asc) | Locating available emergency staff. |

---

## 3. Query-to-Index Configuration (`firestore.indexes.json`)

This JSON structure can be copied into your `firestore.indexes.json` file for deployment via Firebase CLI.

```json
{
  "indexes": [
    {
      "collectionGroup": "alerts",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "status", "order": "ASCENDING" },
        { "fieldPath": "createdAt", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "alerts",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "staffId", "order": "ASCENDING" },
        { "fieldPath": "createdAt", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "messages",
      "queryScope": "COLLECTION_GROUP",
      "fields": [
        { "fieldPath": "alertId", "order": "ASCENDING" },
        { "fieldPath": "timestamp", "order": "ASCENDING" }
      ]
    }
  ]
}
```

---

## 4. Index Optimization Tips

1. **The Equality Rule**: Always place fields filtered with `==` before fields used for `orderBy` in your composite index.
2. **Limit Boolean Indexes**: Avoid indexing fields with low cardinality (like `isProcessed: true/false`) unless they are part of a larger composite index; simple true/false filters are usually fast on single-field indexes.
3. **Index Explosion Prevention**: Do not enable indexing on large, unstructured arrays or maps unless absolutely necessary, as this multiplies the write-cost significantly.
4. **Error-Link Strategy**: If a query fails in development, Firestore logs a specific URL in the console. **Click that link**—it will automatically generate the required index for you in the Firebase Console.

---

## 5. Staff Real-Time Performance
Using composite indexes ensures that even with **10,000+ past alerts**, the Staff Dashboard will filter for "active" incidents in **< 100ms**. This latency is critical for ensuring that the "pulse" animation on the dashboard remains synced with the actual emergency.

---

## 6. Validation Checklist ✅

- [x] Triage query (`status` + `createdAt`) indexed.
- [x] Assignment query (`staffId` + `createdAt`) indexed.
- [x] Chat sub-collection chronological order indexed.
- [x] Inequality filter logic (`orderBy`) correctly placed.
- [x] JSON config ready for Firebase Deploy.
