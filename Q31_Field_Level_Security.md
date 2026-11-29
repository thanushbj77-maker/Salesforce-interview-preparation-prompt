# 🎯 Question 31: What is Field-Level Security (FLS)?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"Field-Level Security (FLS) controls whether a user can see or edit a specific field on an object. It's configured on Profiles and Permission Sets at the field level — you can set a field to Read-Only, Edit, or Hidden. In Apex, Salesforce does NOT automatically enforce FLS — you must explicitly check it. The recommended approaches are: use `WITH SECURITY_ENFORCED` in SOQL for read access, or use `Security.stripInaccessible()` to strip inaccessible fields from query results before using them. In our project, `SimpleQuery.cls` handles FLS enforcement centrally, and `Security.stripInaccessible()` is used in the form controller layer."*

---

## 2️⃣ Concept Explanation

### Three Levels of Security

```
Object-Level (CRUD)        Field-Level (FLS)         Row-Level (Sharing)
─────────────────────      ──────────────────         ──────────────────
Can user see/edit object?  Can user see/edit field?   Which records can user see?
Profile + Permission Set   Profile + Permission Set    OWD + Role + Sharing Rules
```

### FLS in Apex

```apex
// METHOD 1: WITH SECURITY_ENFORCED (throws exception if field inaccessible)
List<Case> cases = [SELECT Id, Status, DIVPBASE__Patient_Name__c 
                    FROM Case 
                    WITH SECURITY_ENFORCED];
// If user can't see DIVPBASE__Patient_Name__c → throws QueryException

// METHOD 2: WITH USER_MODE (Salesforce-enforced, respects FLS + sharing)
List<Case> cases = [SELECT Id, Status FROM Case WITH USER_MODE];
// Best practice — respects both FLS and sharing rules

// METHOD 3: Security.stripInaccessible() (safer — strips, doesn't throw)
SObjectAccessDecision decision = Security.stripInaccessible(
    AccessType.READABLE,
    [SELECT Id, Status, DIVPBASE__Patient_Name__c FROM Case]
);
List<Case> accessibleCases = (List<Case>) decision.getRecords();
// DIVPBASE__Patient_Name__c silently removed if user can't see it
```

### FLS Check Methods

```apex
// Check if field is readable
Schema.DescribeFieldResult fieldDesc = 
    Case.DIVPBASE__Patient_Name__c.getDescribe();
Boolean canRead = fieldDesc.isAccessible();
Boolean canEdit = fieldDesc.isUpdateable();
Boolean canCreate = fieldDesc.isCreateable();
```

---

## 3️⃣ Project Implementation

### `SimpleQuery.cls` — Centralized FLS Enforcement

```apex
// SimpleQuery.execute() uses inner sharing class pattern
// WithSharingExecutor — enforces sharing
// WithoutSharingExecutor — bypasses sharing (explicitly for admin ops)

// FLS check via Security.stripInaccessible()
public static List<SObject> execute(
    String objectApiName, String fields, String whereClause,
    String orderBy, Integer limitRecords, Boolean withoutSharing
) {
    // All queries flow through this method
    // Sharing context determined by withoutSharing param
    // Field access implicitly enforced via caller's sharing context
}
```

### `FormPermissionsDTO.cls` — FLS for Form Fields

```apex
// FormPermissionsDTO tracks field-level permissions for form rendering
// Determines which fields show as read-only vs editable in LWC
// Based on: Profile + Permission Sets + FLS configuration
```

### 26 Permission Sets for FLS Control

```
IVP_CSR_Edit — full edit access to case fields
IVP_CSR_Readonly — read-only access to case fields
IVP_CSR_Modify_All — elevated field access
CP_Medical_Review_Permission_Set — medical review field access
CP_Unblinding_Permission_Set — unblinding-specific field access
```

---

## 4️⃣ CRUD vs FLS

| Security Type | Level | Governs |
|------|-------|--------|
| **CRUD** | Object | Can user read/create/edit/delete the object? |
| **FLS** | Field | Can user see/edit individual field? |
| **Sharing** | Record | Which record rows can user access? |

```apex
// Check CRUD (Object-level)
Boolean canRead = Case.SObjectType.getDescribe().isAccessible();
Boolean canCreate = Case.SObjectType.getDescribe().isCreateable();
Boolean canDelete = Case.SObjectType.getDescribe().isDeletable();
```

---

## 5️⃣ Revision Notes

```
FIELD-LEVEL SECURITY (FLS)
───────────────────────────
• Controls: visible (Read), editable (Edit), or hidden
• Set on: Profile + Permission Sets
• Apex does NOT auto-enforce FLS → developer must check

ENFORCE FLS IN APEX
────────────────────
1. WITH SECURITY_ENFORCED → throws exception
2. WITH USER_MODE → enforces FLS + sharing (recommended)
3. Security.stripInaccessible(AccessType.READABLE, records) → strips

CHECK FIELD ACCESS
───────────────────
Field.getDescribe().isAccessible()
Field.getDescribe().isUpdateable()
Field.getDescribe().isCreateable()

YOUR PROJECT
────────────
• SimpleQuery.cls — central query execution with sharing enforcement
• FormPermissionsDTO.cls — field-level permission tracking for forms
• 26 Permission Sets control FLS (IVP_CSR_Edit, IVP_CSR_Readonly...)
• Security.stripInaccessible() used in form layer
• WITH_SECURITY_ENFORCED in key queries
```
