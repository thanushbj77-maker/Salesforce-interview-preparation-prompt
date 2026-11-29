# 🎯 Question 7: What is OWD (Organization-Wide Defaults)?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"OWD — Organization-Wide Defaults — is the baseline sharing setting for each object in Salesforce. It answers the question: 'If no other sharing rule exists, who can see this record?' It's the most restrictive layer of sharing. For example, if OWD for Case is set to Private, only the record owner can see it. Everything else — Role Hierarchy, Sharing Rules, and Apex Sharing — only ADD access on top of OWD. In our project, our custom CSR objects likely have Private OWD because we use Apex Managed Sharing and Business Unit sharing rules to control visibility — we wouldn't need that if OWD was Public."*

### 🔊 Detailed Answer (1–2 minutes)
> *"OWD is configured per object in Salesforce Setup. It defines the minimum visibility — the floor of access. There are four options: Private (only owner sees it), Public Read Only (everyone can read but only owner edits), Public Read/Write (everyone can read and edit), and Controlled by Parent (follows the parent record's OWD for Master-Detail).*
>
> *OWD is the starting point. Role Hierarchy, Sharing Rules, and Apex Sharing can only open up MORE access — they cannot restrict below OWD.*
>
> *A key point interviewers love: if OWD is Public Read/Write, sharing rules are pointless because everyone already has full access. So you only need sharing rules when OWD is Private or Read Only.*
>
> *In terms of internal vs external OWD: Salesforce lets you set different OWDs for internal users (employees) versus external users (Experience Cloud portal users). This is very useful for portals where you want external users to see less than internal employees."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 OWD Options — Full Explanation

| OWD Setting | Who Can Access | Editable By | Use When |
|------------|---------------|-------------|---------|
| **Private** | Record owner + users above in hierarchy | Owner only | Sensitive data (SSN, medical records) |
| **Public Read Only** | Everyone in org | Owner only | Reference data others need to view |
| **Public Read/Write** | Everyone in org | Everyone | Shared workload objects |
| **Controlled by Parent** | Follows parent's OWD | Follows parent | Master-Detail child objects |
| **Public Read/Write/Transfer** | Standard/User objects | Everyone (lead/case ownership) | Cases, Leads — anyone can reassign |

---

### 📌 OWD Per Object — Internal vs External

```
Case Object:
  Internal OWD: Private        → Employees cannot see each other's cases
  External OWD: Private        → Portal users cannot see any cases
                                 (unless explicitly shared)
```

**Why this matters:**
- If you have an Experience Cloud portal, your internal and external users can have different access levels
- Example: Employees (Internal = Read/Write), Customers (External = Private, only their own cases)

---

### 📌 Standard Object OWD Defaults

Salesforce sets these out of the box:

| Object | Default OWD |
|--------|------------|
| Account | Public Read/Write |
| Contact | Controlled by Parent |
| Opportunity | Private |
| Case | Private |
| Lead | Public Read/Write |
| Campaign | Public Full Access |
| Custom Objects | Public Read/Write (default when created) |

---

### 🔁 OWD Relationship with Other Sharing Layers

```
OWD = Private
   ↓ MORE access added by:
Role Hierarchy → Managers see subordinates' records
   ↓
Sharing Rules → Groups/roles share with other groups/roles
   ↓
Apex Managed Sharing → Programmatic custom sharing
   ↓
Manual Sharing → Users manually share via "Share" button
                 (only available when OWD = Private or Read Only)
```

> **Golden Rule:** OWD can only be opened up — NEVER restricted — by the layers above it.

---

### ⚠️ Important OWD Consideration

**When you change OWD from Public to Private, Salesforce recalculates sharing for ALL records. This can take hours for large orgs and locks certain operations.**

This is why changing OWD in production is a significant event and requires planning.

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. OWD for Your Project's Custom Objects

Your project creates **Business Unit-based sharing rules** programmatically via `BusinessUnitService` — this is only needed when OWD is **Private** for the custom CSR objects. If OWD were Public, no Apex Sharing or Sharing Rules would be necessary.

**Inferred OWD for key objects:**
- `DIVPBASE__CSR__c` (Case Safety Report) → **Private** (business-unit isolation required)
- `DIVPBASE__CSR_Local__c` (Local case) → **Private** (country-specific isolation)
- `DIVPBASE__Ref_Business_Unit__c` → **Public Read Only** (reference data)

### B. ElevatedContextService — `without sharing` for System Operations

**File:** `force-app/main/default/classes/ElevatedContextService.cls`

```apex
// This class deliberately runs without sharing
// to perform system operations that bypass OWD restrictions
// Used for: Apex Sharing management, security setup
```

The existence of `ElevatedContextService` and `ElevatedContextRequest` shows your project has a **controlled elevation pattern** — specific operations that must bypass OWD are isolated in dedicated classes with justification.

### C. SharingRuleService — Declarative Sharing Rule Management

**File:** `force-app/main/default/classes/SharingRuleService.cls`

This service manages sharing rules for the multi-BU architecture — programmatically creating and managing sharing rules when Business Units are provisioned.

---

## 4️⃣ Real-Time Business Scenario

### OWD Configuration for a Pharma Safety App

**Business Requirement:**
- Case Safety Reports are confidential — different Business Units must NOT see each other's cases
- Reference data (Business Units, Products) should be readable by all

**OWD Configuration:**
```
CSR (Case) → Private
  → Users only see cases in their BU
  → Role Hierarchy: Global Safety Team sees all
  → Sharing Rules: BU Group sees BU cases

CSR_Local (Country-specific) → Private
  → Each affiliate only sees their local cases

Ref_Business_Unit → Public Read Only
  → Everyone can read BU names
  → Only admins can edit

Ref_Product → Public Read Only
  → Shared product catalog
```

---

## 5️⃣ Technical Deep Dive

### Checking OWD in Apex

```apex
// Get OWD for an object dynamically
Schema.DescribeSObjectResult describe = Case.SObjectType.getDescribe();
System.debug('Sharing Model: ' + describe.getSharingModel());
// Returns: Private, Read, ReadWrite, ReadWriteTransfer, FullAccess, ControlledByParent
```

### OWD Impact on SOQL in Apex

```apex
// with sharing → SOQL respects OWD
// User can only get records they're entitled to see
public with sharing class CaseSelector {
    public List<Case> getCases() {
        return [SELECT Id FROM Case]; // Returns only records user can see
    }
}

// without sharing → SOQL bypasses OWD
// All records visible regardless of sharing
public without sharing class AdminCaseSelector {
    public List<Case> getAllCases() {
        return [SELECT Id FROM Case]; // Returns ALL cases
    }
}
```

---

## 6️⃣ Code Example — OWD-Aware Query with Sharing Check

```apex
public with sharing class CSRQueryService {

    // Safe query — respects OWD and sharing rules
    @AuraEnabled(cacheable=true)
    public static List<Case> getUserVisibleCases(String status) {
        // Because class is 'with sharing', SOQL automatically
        // filters based on current user's OWD + hierarchy + sharing rules
        return [
            SELECT Id, CaseNumber, Status, OwnerId
            FROM Case
            WHERE Status = :status
            LIMIT 200
        ];
    }

    // Admin-only query — bypasses OWD (use sparingly with justification)
    // Run in without sharing context via inner class or separate class
    public static List<Case> getAllCasesForAdmin(String status) {
        return CaseAdminSelector.queryAllCases(status);
    }
}

// Separate class deliberately without sharing
public without sharing class CaseAdminSelector {
    // Explicit justification comment required
    // Reason: Admin reporting needs to see all BU cases
    public static List<Case> queryAllCases(String status) {
        return [
            SELECT Id, CaseNumber, Status, OwnerId
            FROM Case
            WHERE Status = :status
            LIMIT 2000
        ];
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **What does OWD = Private mean?** | Only the record owner (and users above them in role hierarchy) can see the record |
| 2 | **Can OWD be set differently for different record types?** | No — OWD is per object, not per record type |
| 3 | **What is `Controlled by Parent`?** | The child record's visibility follows the parent's OWD (Master-Detail only) |
| 4 | **Can you have different OWD for internal and external users?** | Yes — from Summer '19, Salesforce supports separate Internal and External OWD |
| 5 | **What is the impact of changing OWD from Public to Private in production?** | Salesforce recalculates all sharing — can take hours, temporarily locks sharing changes |
| 6 | **If OWD = Public Read/Write, do sharing rules matter?** | No — everyone already has full access; sharing rules add nothing |
| 7 | **Can a Sharing Rule make data MORE restrictive than OWD?** | No — sharing rules only open up access; they cannot restrict below OWD |
| 8 | **What object represents Apex sharing for Case?** | `CaseShare` |
| 9 | **What is Manual Sharing?** | Users clicking the "Share" button on a record to share it with specific users/groups |
| 10 | **Is Manual Sharing available for all objects?** | No — only when OWD is Private or Public Read Only |

---

## 8️⃣ Tricky Questions & Common Mistakes

### ❌ Mistake: "OWD = Private means nobody can see the record"
> Wrong. OWD = Private means only the OWNER sees it by default. Role hierarchy still lets managers see it. Sharing Rules can still open it up.

### ❌ Tricky: "What OWD should you pick for maximum security?"
> Private. Then use Role Hierarchy, Sharing Rules, and Apex Sharing to selectively open up access.

### ❌ Tricky: "Can you use Sharing Rules with OWD = Public Read/Write?"
> Technically yes, but it has no practical effect. Sharing Rules only matter when OWD restricts access.

### ❌ Tricky: "Does `with sharing` enforce FLS?"
> NO! `with sharing` enforces record-level sharing (OWD + hierarchy + sharing rules). FLS is a completely separate layer checked via `Schema.DescribeFieldResult.isAccessible()` or `Security.stripInaccessible()`.

---

## 9️⃣ Project-Based Interview Explanation

> *"In our pharmacovigilance application, data isolation between Business Units is a critical requirement — a user in the EU affiliate should NEVER see cases owned by the US affiliate. This means our custom CSR objects must have OWD set to Private.*
>
> *With Private OWD, we then use Business Unit-based sharing rules — created programmatically by `BusinessUnitService` — to give the right teams access to the right cases. The global safety team sits at the top of the Role Hierarchy, so they automatically see all BU cases through role-based rollup.*
>
> *We also have `ApexSharingBase` for case-by-case programmatic sharing when the declarative model isn't granular enough. All our query classes use `with sharing` to ensure users only get the records they're entitled to see under this sharing model."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║           OWD — ORGANIZATION-WIDE DEFAULTS NOTES         ║
╚══════════════════════════════════════════════════════════╝

OWD OPTIONS
────────────
Private              → Owner + hierarchy above only
Public Read Only     → All can read, owner edits
Public Read/Write    → All can read and edit
Controlled by Parent → Follows Master record OWD

INTERNAL vs EXTERNAL OWD
─────────────────────────
Can be set separately since Summer '19
Example: Internal=Read/Write, External=Private

GOLDEN RULE
────────────
Sharing can only OPEN UP access — never restrict below OWD

STANDARD OBJECT DEFAULTS
─────────────────────────
Case       → Private
Opportunity → Private
Account    → Public Read/Write
Contact    → Controlled by Parent
Lead       → Public Read/Write

SCHEMA CHECK IN APEX
────────────────────
Case.SObjectType.getDescribe().getSharingModel()
Returns: Private | Read | ReadWrite | ...

SHARING LAYERS (stack on top of OWD)
─────────────────────────────────────
1. OWD (base)
2. Role Hierarchy (managers see subordinates)
3. Sharing Rules (group-to-group)
4. Apex Managed Sharing (programmatic)
5. Manual Sharing (user-initiated)

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• CSR objects: OWD = Private (inferred from BU sharing model)
• ElevatedContextService.cls — controlled without sharing access
• BusinessUnitService.cls — creates BU-based sharing rules
• ApexSharingBase.cls — Apex Managed Sharing for all objects
• All query classes use 'with sharing' for proper OWD enforcement
```

---

*📌 Next: [Q8 — Explain Record Types and Page Layouts](./Q8_RecordTypes_PageLayouts.md)*
