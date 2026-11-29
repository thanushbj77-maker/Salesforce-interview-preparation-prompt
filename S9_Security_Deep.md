# 📘 Section 9: Salesforce Security and Sharing — Deep Dive

> **Experience Level:** 4.4–5 Years | **Skips:** Basic security already in Q5–Q7, Q31

---

## Q1: Salesforce Security Model — OWD to Record Level

```
LAYER 1: Organization-Wide Defaults (OWD) — the FLOOR
  Sets the MINIMUM access for ALL records of that object
  Options: Private, Public Read Only, Public Read/Write, Controlled by Parent
  
  Example: Case OWD = Private
  → Users can only see their OWN cases by default

LAYER 2: Role Hierarchy — opens access UP the hierarchy
  Managers see all records owned by their direct and indirect reports
  Can be disabled per object (Grant Access Using Hierarchies checkbox)

LAYER 3: Sharing Rules — open access to specific groups
  Criteria-based: "Share all Closed cases with Medical Directors group"
  Owner-based: "Share records owned by Sales team with Marketing team"
  Can only EXPAND access (not restrict below OWD)

LAYER 4: Manual Sharing
  Record owner or admin shares individual record with user/group
  Share button on record page

LAYER 5: Apex Managed Sharing
  Custom sharing via code (ApexSharingBase.cls in your project)
  Share__c objects: CaseShare, AccountShare, etc.
  Can create with RowCause = Schema.Case.SObjectType.getDescribe()...
  Needed for: complex business rules that criteria/owner sharing can't handle

LAYER 6: Teams (Account Teams, Case Teams, Opportunity Teams)
  Members of a team get specified access to the record

ALWAYS REMEMBER:
  Sharing can only ADD access — never REMOVE below OWD
  Object permissions (CRUD) are separate from record visibility
  FLS is separate from both
```

---

## Q2: Profile vs Permission Set — Detailed

```
PROFILE:
  Assigned: exactly ONE profile per user (required)
  Controls: Object CRUD, FLS, App access, Tab visibility, System permissions, Login hours
  Limitation: Can't assign multiple profiles → use Permission Sets for extra access
  
PERMISSION SET:
  Assigned: ZERO or MORE per user
  Controls: Same as Profile but ADDITIVE ONLY (can only grant, not remove)
  Best for: Role-specific extras, temporary access, feature rollout
  Stacks with Profile: User gets permissions from Profile PLUS all Permission Sets

PERMISSION SET GROUP (PSG):
  Container of multiple Permission Sets
  Assign PSG instead of individual PSets → easier management
  Can have "Muting Permission Set" to remove permissions within the group

PREFERENCE: Minimal Profile + Permission Sets
  Create minimal base profiles
  Add all specific permissions via Permission Sets
  Easier to audit and maintain

In your project:
  26 Permission Sets including:
  IVP_CSR_Edit, IVP_CSR_Readonly, IVP_CSR_Modify_All (feature-based)
  CP_Medical_Review_Permission_Set (role-based)
  CP_Unblinding_Permission_Set (compliance-based — controlled, sensitive)
```

---

## Q3: Roles vs Profiles — Key Difference

```
ROLES:
  Purpose: Record VISIBILITY (who sees whose records)
  Structure: Hierarchy — VP > Manager > Rep
  Effect: Manager in role hierarchy sees records owned by reports
  Related to: OWD + Sharing
  One user: ONE role

PROFILES:
  Purpose: What you can DO (CRUD, FLS, app access)
  Structure: No hierarchy
  Effect: Grants/restricts abilities
  Related to: Object permissions, FLS

SIMPLE WAY TO REMEMBER:
  Profile = "What can you DO?"
  Role = "What can you SEE?"
  
In your project:
  BusinessUnitService.cls creates roles dynamically:
    'RL-{BU}-GBL' — Global Business Unit role
    'RL-{BU}-AFF' — Affiliate Business Unit role
  These determine which users can see cases for that Business Unit
```

---

## Q4: OWD — Organization-Wide Defaults

```
OWD controls the DEFAULT access level for records
When NO other sharing applies, OWD is what a user gets

OWD OPTIONS:
  Private: Only owner + hierarchy can see
  Public Read Only: Everyone can see, only owner + hierarchy can edit
  Public Read/Write: Everyone can see AND edit
  Controlled by Parent: Child record inherits parent's sharing (MD relationship)
  
  For External Users (Communities/Experience Cloud):
  Public: Available to all external users (like Public Read/Write for internal)
  
OWD BEST PRACTICE:
  Start with MOST RESTRICTIVE (Private)
  Then use Role Hierarchy + Sharing Rules to open up access
  This is Salesforce's recommended approach
  
In your project:
  Case OWD is likely PRIVATE or CONTROLLED BY PARENT
  Cases are sensitive pharmacovigilance data — not all users should see all cases
  ApexSharingBase.cls + BusinessUnitSharingServiceAsync creates sharing rules per BU
```

---

## Q5: WITH USER_MODE vs SYSTEM_MODE

```apex
// USER_MODE (new, recommended):
// Enforces running user's: CRUD + FLS + Sharing + Field-level rules
// Use for all data operations that should respect user's access

List<Case> cases = [SELECT Id, Status FROM Case WITH USER_MODE];
// If user can't see Status field → QueryException
// If user can't see certain records (sharing) → those records excluded

Database.insert(newCase, Database.AccessLevel.USER_MODE);
// If user can't create Case → throws SecurityException

// SYSTEM_MODE (default for class-level context):
// When class is WITHOUT SHARING or no sharing annotation
// No CRUD/FLS/Sharing enforcement from the DML/SOQL itself
// You must check manually or use Security.stripInaccessible()

List<Case> allCases = [SELECT Id FROM Case];  // System mode if class is without sharing

// COMPARE:
// with sharing → enforces SHARING (who can see records) but NOT FLS
// WITH USER_MODE → enforces SHARING + FLS + CRUD in the query/DML itself

// BEST PRACTICE:
// Use with sharing class-level for sharing
// Use WITH USER_MODE in SOQL for FLS + sharing in one shot
```

---

## Q6: `Security.stripInaccessible()` — How It Works

```apex
// Strips fields the user can't access from query results or records to DML
// Returns SObjectAccessDecision

// For READ (queried data):
SObjectAccessDecision decision = Security.stripInaccessible(
    AccessType.READABLE,
    [SELECT Id, Status, DIVPBASE__Patient_Name__c FROM Case WHERE Id = :caseId]
);
List<Case> accessibleCases = (List<Case>) decision.getRecords();
// DIVPBASE__Patient_Name__c silently removed if user can't see it
// Status remains if user can see it

// For CREATE (DML):
SObjectAccessDecision createDecision = Security.stripInaccessible(
    AccessType.CREATABLE,
    newCasesList
);
insert createDecision.getRecords();
// Fields user can't create are stripped before insert

// For UPDATE:
SObjectAccessDecision updateDecision = Security.stripInaccessible(
    AccessType.UPDATABLE,
    casesToUpdate
);
update updateDecision.getRecords();

// AccessType options: READABLE, CREATABLE, UPDATABLE, UPSERTABLE

// ADVANTAGE over WITH SECURITY_ENFORCED:
// stripInaccessible REMOVES inaccessible fields silently (graceful)
// WITH SECURITY_ENFORCED THROWS an exception (harsh)
// stripInaccessible is preferred for production code
```

---

## Q7: Sharing Rules — Types and Use Cases

```
OWNER-BASED SHARING RULES:
  "Share all Cases owned by [Owner set] with [User/Group]"
  
CRITERIA-BASED SHARING RULES:
  "Share all Cases where Status = 'Escalated' with [Escalation Team Queue]"
  
In your project (BusinessUnitSharingServiceAsync.cls):
  Creates sharing rules PROGRAMMATICALLY via Metadata API
  Because: sharing rules depend on Business Unit configuration
  New BUs added dynamically → sharing rules created automatically
  
  Flow: BusinessUnitService creates BU → triggers Queueable → 
        BusinessUnitSharingServiceAsync creates sharing rules via Metadata API callout

APEX MANAGED SHARING (ApexSharingBase.cls):
  For complex rules that criteria-based sharing can't express:
  - Share based on hierarchy traversal
  - Share based on user's role + case type combination
  
  Creates: CaseShare records
  Row cause: Custom (custom sharing reason)
  Survives: OWD changes (manual sharing is recalculated)
```

---

## Q8: Does Sharing Enforce CRUD and FLS?

```
SHARING (OWD + Roles + Sharing Rules):
  Controls: WHICH RECORDS you can see/edit
  Does NOT enforce: CRUD (can you use the object?) or FLS (can you see the field?)
  
CRUD (Object Permissions):
  Can you: Read/Create/Edit/Delete the OBJECT?
  Set on: Profile + Permission Set
  Separate from sharing
  
FLS (Field-Level Security):
  Can you: See/Edit a specific FIELD?
  Set on: Profile + Permission Set
  Separate from sharing AND CRUD

APEX does NOT auto-enforce any of them:
  with sharing → enforces sharing only
  WITH USER_MODE → enforces sharing + FLS + CRUD together
  Security.stripInaccessible() → strips inaccessible fields (FLS)

COMPLETE ENFORCEMENT:
  with sharing class → record visibility
  Security.stripInaccessible(READABLE, results) → field visibility
  SObjectType.getDescribe().isAccessible() → object access check
  OR just: WITH USER_MODE in SOQL (enforces all three)
```

---

## Q9: Restriction Rules (New Feature)

```
Traditional sharing can only ADD access.
Restriction Rules can RESTRICT access within what sharing would otherwise grant.

Example:
  OWD = Public Read/Write (everyone can see all Cases)
  But: Clinical staff should ONLY see Cases from their Region
  
  Restriction Rule: "Users with Profile = Clinical Staff can only see Cases
                    where Region = [user's Region field]"
  
  Result: Clinical staff user, despite Public RW OWD, only sees their region's cases

Available on: Custom objects + select standard objects
Not the same as: Row-level security (which adds), Restriction Rules REMOVE
Requires: Salesforce Shield or appropriate edition

USE CASE in pharma:
  Affiliate users should only see cases from their affiliate
  Even if OWD is broader, restriction rule limits them to affiliate cases
```

---

## Q10: Guest User Security — Experience Cloud

```
GUEST USER:
  Unauthenticated visitors to Experience Cloud sites
  Has: Guest User profile only
  By default: very restricted access
  
SECURITY CONCERNS:
  Guest users run as a system context — if Apex is WITHOUT SHARING
  they can potentially access records they shouldn't
  
BEST PRACTICES for Guest Users:
  1. Use with sharing in ALL Apex (never without sharing for guest-accessible code)
  2. OWD for objects guest can access = PUBLIC (so sharing rules apply)
  3. Never give guests access to sensitive objects
  4. Use Experience Cloud "Guest User Sharing Rule" to explicitly share records
  5. Use Content Security Policy (CSP) headers
  6. Restrict Guest User profile permissions to minimum needed
  
  "Without Sharing" Apex is dangerous with guest users:
  guest → LWC → @AuraEnabled Apex (without sharing) → sees ALL records ❌
  guest → LWC → @AuraEnabled Apex (with sharing) → sees only guest's shared records ✅
```

---

## Revision Notes

```
SECURITY MODEL LAYERS
──────────────────────
OWD (floor) → Role Hierarchy → Sharing Rules → Manual Sharing → Apex Sharing

PROFILE vs PERMISSION SET
──────────────────────────
Profile: 1 per user, defines WHAT you can DO
Permission Set: 0+ per user, additive extras
Permission Set Group: container of PSets

ROLE vs PROFILE
───────────────
Role: record VISIBILITY hierarchy
Profile: object/field ACCESS permissions

WITH USER_MODE vs with sharing
────────────────────────────────
with sharing: enforces record visibility only
WITH USER_MODE in SOQL: enforces CRUD + FLS + sharing all at once

Security.stripInaccessible():
  READABLE: strip inaccessible fields from query results
  CREATABLE: strip before insert
  UPDATABLE: strip before update
  Preferred over WITH SECURITY_ENFORCED (strips vs throws)

RESTRICTION RULES
──────────────────
Can NARROW access (unlike sharing which only ADDS)
Useful for: "Clinical staff only see own region"
Requires: Salesforce Shield

YOUR PROJECT
────────────
26 Permission Sets: IVP_CSR_Edit, CP_Medical_Review_Permission_Set...
ApexSharingBase.cls: global virtual, creates CaseShare records
BusinessUnitService.cls: creates Roles + Groups per Business Unit
BusinessUnitSharingServiceAsync.cls: creates Sharing Rules via Metadata API
SimpleQuery.cls: WithSharingExecutor / WithoutSharingExecutor inner classes
FormPermissionsDTO.cls: tracks FLS per field for form rendering
```
