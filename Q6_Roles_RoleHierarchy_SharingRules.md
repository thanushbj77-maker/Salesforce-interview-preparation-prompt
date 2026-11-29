# 🎯 Question 6: What are Roles, Role Hierarchy, and Sharing Rules?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"Roles and Role Hierarchy control record visibility through the manager chain — a user can always see records owned by people below them in the hierarchy. OWD (Organization-Wide Defaults) sets the strictest base level of access, and Sharing Rules then open up access beyond OWD for specific groups. In our project, we go further — we programmatically create Roles, Public Groups, and Sharing Rules when a new Business Unit is created. The `BusinessUnitService` class creates Roles like `RL-BU-Global` and `RL-BU-Affiliate`, and `BusinessUnitSharingServiceAsync` creates the corresponding sharing rules asynchronously."*

### 🔊 Detailed Answer (1–2 minutes)
> *"In Salesforce, record visibility is controlled in layers. First, OWD sets the most restrictive baseline — if OWD is Private for Cases, only the owner can see their own cases by default. Then Roles come in: users higher in the role hierarchy can see records owned by users below them. This is called role-based visibility rollup.*
>
> *Sharing Rules then add targeted exceptions — for example, 'Share all Cases owned by the Global team with the Regional team.' Sharing Rules can be ownership-based or criteria-based.*
>
> *Beyond declarative sharing, Salesforce allows Apex Managed Sharing — where you programmatically insert records into the Case's share object (`CaseShare`) to grant explicit access.*
>
> *In our project, every Business Unit has a dedicated Role hierarchy — Global Role, Affiliate Role — and Public Groups. When a new Business Unit is created, our `BusinessUnitService` automatically creates these Roles, Groups, and Sharing Rules programmatically. The sharing service runs asynchronously via `BusinessUnitSharingServiceAsync` — a Queueable class — to avoid governor limits."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 🔑 The 4 Layers of Salesforce Record Sharing

```
Layer 1: OWD (Organization-Wide Default) — Most Restrictive Base
Layer 2: Role Hierarchy — Managers see subordinates' records
Layer 3: Sharing Rules — Targeted exceptions to OWD
Layer 4: Apex Managed Sharing — Programmatic custom sharing
        (Manual Sharing is also available but not in code)
```

> These layers stack on top of each other — Salesforce takes the UNION (most permissive combination).

---

### 📌 Roles and Role Hierarchy

A **Role** is a hierarchical position in the org. It controls **record visibility upward**:

```
CEO (Role: Root)
 └── VP Sales (Role: VP)
      └── Sales Manager (Role: Manager)
           └── Sales Rep (Role: Rep)
```

**Rule:** A user at a higher role can see ALL records owned by users at lower roles beneath them.

**Key Points:**
- Role ≠ Profile (Role = visibility; Profile = permissions)
- A user can have only 1 Role
- Role hierarchy affects Reports, Dashboards, and Forecast visibility too
- Org-Wide Defaults must be non-public for role hierarchy to have meaning

---

### 📌 Sharing Rules

Sharing Rules open up access beyond OWD for specific groups:

**Two types:**

| Type | Based On | Example |
|------|---------|---------|
| **Ownership-based** | Who owns the record | Share Cases owned by "Global Team" with "Affiliate Team" |
| **Criteria-based** | Field values on the record | Share Cases where `Status = 'Serious'` with "Safety Review Group" |

**Access levels available:**
- Read Only
- Read/Write

---

### 📌 Public Groups vs Queues

| | Public Group | Queue |
|--|-------------|-------|
| **Purpose** | Sharing target | Work assignment container |
| **Can own records?** | ❌ No | ✅ Yes (cases, leads, etc.) |
| **Used in sharing rules?** | ✅ Yes | ✅ Yes |
| **Contains** | Users, Roles, other Groups | Users, Roles |

---

### 📌 Apex Managed Sharing

When declarative sharing isn't enough, you use Apex:
- Every object with OWD = Private or Public Read Only has a share object: `CaseShare`, `AccountShare`, etc.
- Insert records into this object to grant custom sharing

```apex
CaseShare caseShare = new CaseShare();
caseShare.CaseId = caseId;
caseShare.UserOrGroupId = userId;
caseShare.CaseAccessLevel = 'Edit';
caseShare.RowCause = Schema.CaseShare.RowCause.Manual;
insert caseShare;
```

**Row Cause values:**
- `Manual` — standard manual share
- `Rule` — set by sharing rule
- `Owner` — record owner
- Custom Apex: use a custom `RowCause` defined in Apex

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. BusinessUnitService — Programmatic Role + Group + Sharing Rule Creation

**File:** `force-app/main/default/classes/BusinessUnitService.cls`

```apex
public with sharing class BusinessUnitService {
    private static final String RL_BU = 'RL';    // Role prefix
    private static final String GBL = 'GBL';     // Global BU
    private static final String AFF = 'AFF';     // Affiliate BU
    private static final String ROOT_ROLE = 'IVP-Root';
    
    private static final String INBOX = 'INBOX';  // Public Group types
    private static final String INTAKE = 'INTAKE';
    private static final String CP = 'CP';        // Case Processing
    private static final String SUBM = 'SUBM';   // Submission
    
    public void createBusinessUnitArtifacts(List<Ref_Business_Unit__c> buList) {
        Savepoint sp = Database.setSavepoint();
        try {
            Result publicGroupResult = createPublicGroups(buList);  // Creates Groups
            if (publicGroupResult?.isSuccess) {
                Result queueResult = createQueues(buList);           // Creates Queues
                // ... then creates Roles, Sharing Rules
            }
        } catch (Exception ex) {
            Database.rollback(sp);  // ← Savepoint rollback on failure
        }
    }
}
```

**What this demonstrates:**
- ✅ Programmatic creation of Roles, Groups, Queues for each Business Unit
- ✅ `Database.setSavepoint()` for transaction safety
- ✅ `Database.rollback(sp)` to undo all DML if any step fails
- ✅ Role naming convention: `RL-{BU_Name}-GBL` (Global), `RL-{BU_Name}-AFF` (Affiliate)

### B. BusinessUnitSharingServiceAsync — Async Sharing Rule Creation

**File:** `force-app/main/default/classes/BusinessUnitSharingServiceAsync.cls`

```apex
public with sharing class BusinessUnitSharingServiceAsync 
    implements Queueable, Database.AllowsCallouts {
    
    private List<DIVPBASE__Ref_Business_Unit__c> listOfBusinessUnits;

    public BusinessUnitSharingServiceAsync(List<DIVPBASE__Ref_Business_Unit__c> listOfBusinessUnits) {
        this.listOfBusinessUnits = listOfBusinessUnits;
    }

    public void execute(QueueableContext context) {
        new BusinessUnitService().createSharingRule(this.listOfBusinessUnits);
    }
}
```

**Why async?**
- Creating Sharing Rules programmatically via Metadata API requires a **callout** (`Database.AllowsCallouts`)
- Callouts cannot happen in synchronous trigger context if DML already occurred
- Moving to Queueable solves the "callout after DML" limitation

### C. ApexSharingBase — Reusable Apex Sharing Base Class

**File:** `force-app/main/default/classes/ApexSharingBase.cls`

```apex
global virtual with sharing class ApexSharingBase implements ApexSharingInterface {
    
    global virtual Result enableSharing(
        List<SObject> recordsToBeShared,
        String userOrGroupId,
        ApexSharingBase.AccessLevel accessLevelEnum
    ) {
        // Dynamically gets the share object name (e.g., "CaseShare")
        String shareObj = getShareOjectName(recordsToBeShared[0].id);
        
        List<SObject> sObjectList = new List<SObject>();
        for (SObject obj : recordsToBeShared) {
            SObject recordShare = (SObject) Type.forName(shareObj).newInstance();
            recordShare.put(PARENTID, obj.Id);
            recordShare.put('UserOrGroupId', userOrGroupId);
            recordShare.put(ACCESSLEVEL, String.valueOf(accessLevelEnum));
            sObjectList.add(recordShare);
        }
        // Single DML for all share records ✅
        ServiceFactory factory = new ServiceFactory();
        factory.getService(shareObj).createRecords(sObjectList, true, null);
    }
}
```

**What this shows:**
- ✅ **Dynamic share object resolution** — works for any SObject, not just Case
- ✅ **`Type.forName()`** — creates SObject instance by string name at runtime
- ✅ **Bulkified** — creates all share records in a single DML
- ✅ **`global virtual`** — extendable in managed package context
- ✅ Implements `ApexSharingInterface` — consistent interface contract

### D. Role Hierarchy for Business Units

Your `BusinessUnitService` creates this hierarchy when a BU is provisioned:

```
IVP-Root (Root Role)
 └── RL-{BU_Name}-GBL (Global Role for the BU)
      └── RL-{BU_Name}-AFF (Affiliate Role for the BU)
```

**Public Groups per BU:**
- `{BU}-INBOX` — Inbox queue group
- `{BU}-INTAKE` — Intake team
- `{BU}-CP-DATA_ENTRY` — Case processing data entry
- `{BU}-CP-MED_REVIEW` — Medical review team
- `{BU}-CP-FINALIZATION` — Finalization team
- `{BU}-CP-SUBMISSION` — Submission team

---

## 4️⃣ Real-Time Business Scenario

### Multi-BU Pharma Safety Data Isolation

**Requirement:**
- Company has 10 Business Units across EU, US, Japan, etc.
- Each BU's cases must be visible ONLY to that BU's staff
- Global Safety Team must see ALL cases
- BU Supervisors must see all cases in their BU

**Solution:**

```
OWD for Case = Private (most restrictive)
         ↓
Role Hierarchy:
  Root → Global Role → Affiliate Role
         ↓
Sharing Rules:
  Cases owned by {BU}-CP Group → shared with {BU}-GBL Role
         ↓
Apex Managed Sharing:
  ApexSharingBase.enableSharing() for dynamic case-by-case sharing
```

**Result:**
- Global Safety team (Root role) sees all BU cases via role hierarchy
- BU staff only sees their own BU's cases via OWD + Sharing Rules
- Special cases shared explicitly via Apex Managed Sharing

---

## 5️⃣ Technical Deep Dive

### Sharing Architecture Decision: When to Use What

| Scenario | Use |
|---------|-----|
| Managers should see reports' records | Role Hierarchy |
| Share records of Type X with Team Y | Sharing Rules |
| Dynamic runtime sharing logic | Apex Managed Sharing |
| Records should be always private | OWD = Private + explicit sharing |
| Records should be open to all | OWD = Public Read/Write |

### `with sharing` vs `without sharing` and Sharing Rules

```
Scenario:
  OWD = Private
  User A owns Case #001
  User B does NOT own Case #001 and has no sharing
  Sharing Rule exists: B's group sees A's cases

Code:
  with sharing class → User B CANNOT query Case #001 (sharing rule is automatic)
  without sharing class → User B CAN query Case #001 (bypasses sharing)
```

> `with sharing` = **respects** OWD + Role Hierarchy + Sharing Rules
> `without sharing` = **ignores** all sharing rules (but respects CRUD/FLS if enforced)

---

## 6️⃣ Code Example — Apex Managed Sharing

```apex
public with sharing class CaseSharingService {

    public static final String ACCESS_LEVEL_EDIT = 'Edit';
    public static final String ACCESS_LEVEL_READ = 'Read';

    // Share cases with a specific group
    public static void shareCasesWithGroup(Set<Id> caseIds, Id groupId, String accessLevel) {
        // Query existing shares to avoid duplicates
        Map<Id, CaseShare> existingShares = new Map<Id, CaseShare>();
        for (CaseShare cs : [
            SELECT Id, CaseId FROM CaseShare
            WHERE CaseId IN :caseIds
            AND UserOrGroupId = :groupId
            AND RowCause = :Schema.CaseShare.RowCause.Manual
        ]) {
            existingShares.put(cs.CaseId, cs);
        }

        List<CaseShare> newShares = new List<CaseShare>();
        for (Id caseId : caseIds) {
            if (!existingShares.containsKey(caseId)) {
                newShares.add(new CaseShare(
                    CaseId = caseId,
                    UserOrGroupId = groupId,
                    CaseAccessLevel = accessLevel,
                    RowCause = Schema.CaseShare.RowCause.Manual
                ));
            }
        }
        if (!newShares.isEmpty()) {
            List<Database.SaveResult> results = Database.insert(newShares, false);
            // false = partial success allowed (don't fail all if one fails)
        }
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **What is OWD?** | Organization-Wide Default — the most restrictive base sharing level for each object |
| 2 | **What are the OWD options for a custom object?** | Private, Public Read Only, Public Read/Write, Controlled by Parent |
| 3 | **Can role hierarchy expand or restrict OWD?** | Only expand — managers see more via hierarchy |
| 4 | **What is a Sharing Rule?** | A declarative rule that extends access beyond OWD for specific groups/roles |
| 5 | **Can Sharing Rules restrict access?** | No — Sharing Rules only open up access; they can't restrict it |
| 6 | **What is Apex Managed Sharing?** | Programmatically inserting records into share objects (CaseShare, AccountShare) |
| 7 | **What is the RowCause field?** | Identifies why a share record exists: Manual, Rule, Owner, or custom Apex cause |
| 8 | **What is a Public Group?** | A named collection of users/roles used as a sharing target |
| 9 | **How does `with sharing` relate to Sharing Rules?** | `with sharing` enforces ALL sharing model — OWD + hierarchy + sharing rules |
| 10 | **Can custom objects have OWD = Controlled by Parent?** | Yes — only if they have a Master-Detail relationship |
| 11 | **What is the difference between Group and Queue?** | Queue can own records; Group is only a sharing target |
| 12 | **Can you delete Apex Managed Share records?** | Yes — delete from the Share object directly |
| 13 | **What is `Grant Access Using Hierarchies`?** | An object setting — when disabled, role hierarchy does NOT grant access to that object |
| 14 | **How does Salesforce handle sharing for a Queueable job?** | Queueable runs `without sharing` by default unless explicitly declared |
| 15 | **What is Territory Management?** | An enterprise feature for multi-dimensional access control beyond role hierarchy |

---

## 8️⃣ Tricky Questions & Common Mistakes

### ❌ Mistake: "Role = Profile"
> Role controls what RECORDS you can SEE. Profile controls what ACTIONS you can perform. Completely different concepts.

### ❌ Tricky: "Does Sharing Rules work for OWD = Public Read/Write?"
> No. Sharing Rules only matter when OWD is Private or Public Read Only. If OWD is Public Read/Write, everyone already has full access — sharing rules add nothing.

### ❌ Tricky: "Can you use Apex Sharing in `with sharing` class?"
> Yes! You INSERT into the share object from a `with sharing` class — the DML on the share object is a system operation. The class context doesn't prevent you from managing share records.

### ❌ Tricky: "What happens to Apex share records when owner changes?"
> When a record's owner changes, all `Manual` RowCause Apex share records are DELETED by Salesforce automatically. You need to re-create them. Custom RowCause records survive.

---

## 9️⃣ Project-Based Interview Explanation

> *"Our project has a sophisticated sharing model based on Business Units. Each Business Unit in the pharma company represents a country affiliate or global team.*
>
> *When a new Business Unit is provisioned, our `BusinessUnitService` automatically creates a Role hierarchy (`RL-{BU}-GBL` for global, `RL-{BU}-AFF` for affiliate), Public Groups for different teams (data entry, medical review, submission), and Sharing Rules that connect these groups to the right data.*
>
> *Because creating Sharing Rules via the Metadata API requires a callout, and callouts can't follow DML in the same transaction, we run this in `BusinessUnitSharingServiceAsync` — a Queueable class — which runs in a fresh transaction.*
>
> *For case-level sharing, we have `ApexSharingBase` — a reusable base class that dynamically identifies the share object (like `CaseShare`) for any SObject and inserts the sharing records. This runs in the system context because it uses `without sharing` internally to bypass the user's sharing restrictions when managing share records."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║   ROLES, ROLE HIERARCHY & SHARING RULES — NOTES          ║
╚══════════════════════════════════════════════════════════╝

4 SHARING LAYERS (most to least restrictive control)
─────────────────────────────────────────────────────
1. OWD: Base restriction (Private / Pub Read / Pub RW)
2. Role Hierarchy: Managers see subordinates' records
3. Sharing Rules: Targeted group-to-group exceptions
4. Apex Managed Sharing: Programmatic CaseShare inserts

OWD OPTIONS
────────────
Private          → Owner only
Public Read Only → Everyone can read, owner edits
Public Read/Write → Everyone can read and edit
Controlled by Parent → Follows parent's OWD (Master-Detail)

SHARING RULES
─────────────
Ownership-based: based on record owner
Criteria-based: based on field values on record
Access: Read Only OR Read/Write

APEX SHARING
─────────────
Share object: CaseShare, AccountShare, etc.
Key fields: ParentId, UserOrGroupId, AccessLevel, RowCause
RowCause: Manual (deleted on owner change), Custom (survives)

WITH SHARING vs WITHOUT SHARING
────────────────────────────────
with sharing    → Respects OWD + hierarchy + sharing rules
without sharing → Bypasses all sharing rules

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• BusinessUnitService.cls — creates Roles, Groups, Queues programmatically
• BusinessUnitSharingServiceAsync.cls — Queueable, creates Sharing Rules via Metadata API
• ApexSharingBase.cls — global virtual base class for Apex Managed Sharing
• ApexSharingInterface.cls — interface contract for sharing
• Role pattern: RL-{BU}-GBL (Global), RL-{BU}-AFF (Affiliate)
• Groups: {BU}-CP-DATA_ENTRY, {BU}-CP-MED_REVIEW, {BU}-CP-SUBMISSION
```

---

*📌 Next: [Q7 — What is OWD (Organization-Wide Defaults)?](./Q7_OWD_Organization_Wide_Defaults.md)*
