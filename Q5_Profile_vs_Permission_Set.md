# 🎯 Question 5: What is a Profile, and How is it Different from a Permission Set?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"A Profile is the base access control in Salesforce — every user must have exactly one profile, which defines their minimum permissions: what objects they can see, what fields they can edit, what apps they can access. A Permission Set is an additive layer — it gives users additional permissions on top of their profile without changing it. Think of it this way: Profile is the floor, Permission Sets are add-ons. In our project, we have a base profile and 26 permission sets like `CP_Medical_Review_Permission_Set`, `IVP_CSR_Edit`, and `CP_Submission_Permission_Set` — each granting specific capabilities to specific roles."*

### 🔊 Detailed Answer (1–2 minutes)
> *"A Profile is mandatory — every Salesforce user must have exactly one profile. It controls the baseline: object CRUD permissions, field-level security, page layout assignments, record type access, login hours, login IP ranges, and app visibility. If a Profile says a user can't create Cases, they can't create Cases — period.*
>
> *A Permission Set is optional and additive. You can assign multiple permission sets to the same user to give them more access — but you can't use permission sets to REMOVE access. They only add.*
>
> *Salesforce also introduced Permission Set Groups — which let you bundle multiple permission sets together and assign them as one unit.*
>
> *In our pharmacovigilance project, we have a standard base profile and 26 permission sets that cover different workflows: `CP_Data_Entry_Permission_Set` for data entry users, `CP_Medical_Review_Permission_Set` for reviewers, `CP_Submission_Permission_Set` for regulatory submissions, and `CP_Unblinding_Permission_Set` for a very restricted group that can unblind clinical trial data. This is much cleaner than creating 10 different profiles."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 What is a Profile?

A **Profile** is the foundation of access control in Salesforce:
- Every user has **exactly 1 profile** — mandatory, cannot have more
- Controls **minimum permissions**
- Cannot grant partial permissions — it's all-or-nothing per object per profile
- Changes to a profile affect **ALL users** on that profile

**What a Profile Controls:**

| Permission Type | Example |
|----------------|---------|
| **Object Permissions** | Can Read/Create/Edit/Delete Cases |
| **Field-Level Security** | Can see/edit specific fields |
| **Page Layout Assignment** | Which layout to show per record type |
| **Record Type Assignment** | Which record types are available |
| **App Visibility** | Which Lightning Apps are accessible |
| **Tab Visibility** | Which tabs appear in the app |
| **System Permissions** | "View All Data", "Modify All Data", API Enabled |
| **Login Hours** | When can the user log in |
| **Login IP Ranges** | Which IP addresses can the user log in from |

---

### 📌 What is a Permission Set?

A **Permission Set** is an add-on access package:
- A user can have **0 or more** permission sets assigned
- **Additive only** — cannot remove permissions already granted by profile
- Changes to a permission set affect only the users it's assigned to
- More flexible and maintainable than creating many profiles
- Can be assigned via Apex (`PermissionSetAssignment` object)

**What a Permission Set Controls:**
- Object Permissions (additional CRUD)
- Field Permissions (additional FLS)
- System Permissions
- Custom Permissions
- Apex Class Access
- Visualforce / LWC Access
- Connected App Access

---

### 📌 What is a Permission Set Group? (Advanced)

Introduced in Summer '20:
- A **collection of Permission Sets** grouped together
- Assign the group instead of individual sets
- When you update the group, all users automatically get the update
- Also supports **Muting Permission Sets** — to selectively remove permissions within a group

```
Permission Set Group: "Medical Reviewer"
  ├── Permission Set: CP_Medical_Review_Permission_Set
  ├── Permission Set: IVP_Medical_Report_Access
  └── Permission Set: CP_Readonly_Permission_Set
        → Assign this ONE group to all medical reviewers
```

---

### 🆚 Profile vs Permission Set — Full Comparison

| Feature | Profile | Permission Set |
|---------|---------|---------------|
| **Required?** | ✅ Yes (1 per user) | ❌ No (optional) |
| **How many per user?** | Exactly 1 | 0 or many |
| **Can remove access?** | ✅ Yes (by not granting) | ❌ No (additive only) |
| **Page Layout assignment** | ✅ Yes | ❌ No |
| **Login Hours/IP control** | ✅ Yes | ❌ No |
| **Record Type assignment** | ✅ Yes | ✅ Yes (read access) |
| **Custom Permissions** | ❌ | ✅ Yes |
| **Flexible deployment** | ❌ (affects all users) | ✅ (targeted) |
| **Recommended approach** | Minimal profiles | Use for all extras |
| **Can be grouped?** | ❌ | ✅ (Permission Set Groups) |

> 💡 **Salesforce Best Practice:** Keep profiles minimal (least privilege). Use Permission Sets for all additional access. This is easier to maintain and audit.

---

### 🔒 FLS (Field-Level Security) in Profile vs Permission Set

Both control FLS but differently:
- **Profile FLS:** Applies to ALL users on that profile
- **Permission Set FLS:** Applies ONLY to users assigned that permission set

**Union Rule:** A user gets the UNION of their Profile FLS + all assigned Permission Set FLS.
- If Profile says "SSN field = not visible" but a Permission Set says "SSN field = visible" → **user CAN see SSN** (the more permissive wins)

> ⚠️ This is a critical security consideration — permission sets can EXPAND but never RESTRICT what a profile allows.

---

### 🛡️ Custom Permissions

A special type of permission only available in Permission Sets (NOT in Profiles):
- Used to control access to custom features (not standard Salesforce features)
- Checked in Apex code: `FeatureManagement.checkPermission('MyCustomPermission')`
- Checked in SOQL: `PermissionsXxx` on the User/Group level
- Used in LWC: `@salesforce/customPermission/MyPermission`

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. Permission Sets in Your Project

Your project has **26 Permission Sets** — a very rich access control model:

**File Location:** `force-app/main/default/permissionsets/`

| Permission Set | Purpose |
|---------------|---------|
| `CP_Data_Entry_Permission_Set` | Users who enter case data |
| `CP_Medical_Review_Permission_Set` | Medical reviewers |
| `CP_Readonly_Permission_Set` | Read-only access to cases |
| `CP_Submission_Permission_Set` | Regulatory submission users |
| `CP_Supervisor_Permission_Set` | Supervisors/managers |
| `CP_Unblinding_Permission_Set` | Special: unblind clinical trial data |
| `CP_Finalization_Permission_Set` | Finalize/close cases |
| `CP_Enable_Backward_Routing` | Enable routing features |
| `CP_ExtendedSmartWorkflow_User` | Extended workflow capabilities |
| `CP_Sponsor_Oversight_Permission_Set` | Sponsor oversight role |
| `IVP_CSR_Edit` | Edit Case Safety Reports |
| `IVP_CSR_Readonly` | Read-only CSR access |
| `IVP_CSR_Modify_All` | Modify all CSRs |
| `IVP_Analytics_App_Access` | Analytics features |
| `IVP_Configuration_Access` | App configuration access |
| `IVP_Medical_Report_Access` | Medical report generation |
| `IVP_Audit_Report_Access` | Audit report access |
| `IVP_External_Analytics_Edit` | External analytics editing |
| `IVP_External_Analytics_Schedule` | Schedule analytics jobs |
| `IVP_External_Analytics_User` | View analytics |
| `IVP_External_Analytics_Integration` | Integration service user |
| `IVP_CP_Business_Admin_Permission_Set` | Business administration |
| `IVP_CP_Salesforce_Integration_User` | Integration user (APIs) |
| `IVP_CP_Unit_Test_Only` | Unit test execution |
| `Access_IVP_Log_Events` | Access log event platform events |
| `Medical_Review_Native_Overlay_Access` | Medical review overlay |

### B. What This Architecture Tells Us

This design is **excellent enterprise-level access control**:

```
Base Profile (Minimal Permissions)
         +
Assigned Permission Sets (Role-specific extras)
         =
User's Effective Permissions
```

**Example User: Medical Reviewer**
```
Profile: Minimum Salesforce User
  + IVP_CSR_Readonly           (can view cases)
  + CP_Medical_Review_Permission_Set  (can run medical review)
  + IVP_Medical_Report_Access   (can generate medical reports)
  = Medical Reviewer access
```

**Example User: Submission Specialist**
```
Profile: Minimum Salesforce User
  + IVP_CSR_Edit               (can edit cases)
  + CP_Submission_Permission_Set  (can submit to authorities)
  + IVP_External_Analytics_User  (can view analytics)
  = Submission Specialist access
```

### C. Profile in Your Project

**File:** `force-app/main/default/profiles/Admin.profile-meta.xml`

Only the Admin profile is in source control — this is correct practice:
- Admin profile = unrestricted access
- Other profiles are likely standard Salesforce profiles or managed separately
- Permission Sets handle all custom role differentiation

### D. Permission-Related Apex Code

**File:** `force-app/main/default/classes/UserPermissionUtility.cls`

```apex
// Checks custom permissions at runtime
// Used to show/hide features based on user's permission sets
```

**File:** `force-app/main/default/classes/CustomPermissionsByValues.cls`

```apex
// Retrieves custom permission values for the current user
// Enables feature-flag style permission checking
```

**File:** `force-app/main/default/classes/CSRAPCSecurityService.cls`

```apex
// APC = Apex Permission Check
// Validates that users have required permissions before executing actions
```

---

## 4️⃣ Real-Time Business Scenario

### Pharmacovigilance Role-Based Access Control

**Business Requirement:**
A pharma company has multiple roles:
- **Data Entry Users** — can create and edit cases
- **Medical Reviewers** — can only view cases and run medical assessments
- **Regulatory Submitters** — can submit cases to FDA/EMA
- **Supervisors** — can override and reassign cases
- **Unblinding Officers** — small team that can reveal blinded clinical data
- **Integration Service** — API user for external system calls

**Problem with Profile-only approach:**
- Would need 6+ profiles
- When roles change (user promoted from Data Entry to Reviewer), you change their entire profile — risky
- Hard to manage and audit

**Solution: Minimal Profile + Permission Sets**

```
ONE base profile → "CSR Platform User" (can log in, basic read)

Assign based on role:
Data Entry → CP_Data_Entry_Permission_Set + IVP_CSR_Edit
Reviewer   → CP_Medical_Review_Permission_Set + IVP_CSR_Readonly
Submitter  → CP_Submission_Permission_Set + IVP_CSR_Edit
Supervisor → CP_Supervisor_Permission_Set + IVP_CSR_Modify_All
Unblinding → CP_Unblinding_Permission_Set (very restricted group)
Integration → IVP_CP_Salesforce_Integration_User
```

**Benefits:**
- Easy to modify individual roles
- Clear audit trail of who has what
- No risk of accidentally changing broad profile

---

## 5️⃣ Technical Deep Dive

### Checking Permissions in Apex

```apex
// Check if user has a specific Permission Set
public static Boolean hasPermissionSet(Id userId, String permSetName) {
    List<PermissionSetAssignment> assignments = [
        SELECT Id FROM PermissionSetAssignment
        WHERE AssigneeId = :userId
        AND PermissionSet.Name = :permSetName
        LIMIT 1
    ];
    return !assignments.isEmpty();
}

// Check Custom Permission
public static Boolean hasCustomPermission(String permissionName) {
    return FeatureManagement.checkPermission(permissionName);
}
```

### Checking FLS in Apex (Critical for Security)

```apex
// Check if current user can read a field
public static Boolean canReadField(String objectApiName, String fieldApiName) {
    Schema.SObjectType objType = Schema.getGlobalDescribe().get(objectApiName);
    Schema.DescribeFieldResult field = objType.getDescribe()
        .fields.getMap().get(fieldApiName).getDescribe();
    return field.isAccessible();
}

// Using Security.stripInaccessible (Best Practice)
List<Account> accounts = [SELECT Id, Name, Phone FROM Account WHERE Id IN :ids];
SObjectAccessDecision decision = Security.stripInaccessible(
    AccessType.READABLE,
    accounts
);
List<Account> secureAccounts = (List<Account>) decision.getRecords();
// secureAccounts only contains fields the user can actually see
```

### Assigning Permission Sets via Apex

```apex
// Programmatic permission set assignment
public static void assignPermissionSet(Id userId, String permSetName) {
    List<PermissionSet> permSets = [
        SELECT Id FROM PermissionSet 
        WHERE Name = :permSetName LIMIT 1
    ];
    
    if (!permSets.isEmpty()) {
        PermissionSetAssignment psa = new PermissionSetAssignment(
            AssigneeId = userId,
            PermissionSetId = permSets[0].Id
        );
        insert psa;
    }
}
```

---

## 6️⃣ Code Example — Permission-Aware Controller

```apex
public with sharing class CSRSecurityController {

    private static final String MEDICAL_REVIEW_PERM = 'CP_Medical_Review_Permission_Set';
    private static final String SUBMISSION_PERM = 'CP_Submission_Permission_Set';

    @AuraEnabled(cacheable=true)
    public static Map<String, Boolean> getUserPermissions() {
        Map<String, Boolean> permissions = new Map<String, Boolean>();
        
        Id currentUserId = UserInfo.getUserId();
        
        // Query all assigned permission sets at once (bulkified ✅)
        Set<String> permNames = new Set<String>{ MEDICAL_REVIEW_PERM, SUBMISSION_PERM };
        
        Set<String> assignedPerms = new Set<String>();
        for (PermissionSetAssignment psa : [
            SELECT PermissionSet.Name 
            FROM PermissionSetAssignment
            WHERE AssigneeId = :currentUserId
            AND PermissionSet.Name IN :permNames
        ]) {
            assignedPerms.add(psa.PermissionSet.Name);
        }
        
        permissions.put('canRunMedicalReview', assignedPerms.contains(MEDICAL_REVIEW_PERM));
        permissions.put('canSubmit', assignedPerms.contains(SUBMISSION_PERM));
        permissions.put('isAdmin', FeatureManagement.checkPermission('IVP_Config_Admin'));
        
        return permissions;
    }
}
```

```javascript
// LWC — checking permissions
import getUserPermissions from '@salesforce/apex/CSRSecurityController.getUserPermissions';
import { LightningElement, wire } from 'lwc';

export default class CsrDashboard extends LightningElement {
    @wire(getUserPermissions)
    wiredPermissions({ error, data }) {
        if (data) {
            this.canSubmit = data.canSubmit;
            this.canRunMedicalReview = data.canRunMedicalReview;
        }
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **Can a user have more than one profile?** | No — exactly one profile per user |
| 2 | **Can a user have more than one permission set?** | Yes — unlimited permission sets |
| 3 | **Can permission sets remove access?** | No — permission sets are additive only |
| 4 | **What controls login hours?** | Profile — permission sets cannot control login hours |
| 5 | **What is FLS?** | Field-Level Security — controls read/edit access at the field level |
| 6 | **What is `Security.stripInaccessible`?** | Apex method that removes fields from query results based on user's FLS |
| 7 | **What is a Custom Permission?** | A named permission you create and check in Apex/LWC to control feature access |
| 8 | **What is a Permission Set Group?** | A bundle of Permission Sets assigned as one unit |
| 9 | **What is `FeatureManagement.checkPermission`?** | Apex method to check if the current user has a specific Custom Permission |
| 10 | **What is the difference between OWD and Profile?** | Profile = what you can do; OWD = which records you can see |
| 11 | **Can Profile control Custom Permissions?** | No — Custom Permissions are only available in Permission Sets |
| 12 | **What is CRUD in Salesforce security?** | Create, Read, Edit (Update), Delete permissions on objects |
| 13 | **What is `checkRead()` in Schema?** | Checks if the current user can read a field via FLS |
| 14 | **What is the least-privilege principle?** | Grant the minimum permissions needed — base profile minimal, add sets for extras |
| 15 | **How do you assign a Permission Set in Apex?** | Insert a `PermissionSetAssignment` record with `AssigneeId` and `PermissionSetId` |

---

## 8️⃣ Tricky Questions & Common Mistakes

### ❌ Mistake: "Profile controls everything"
> Wrong. Profile controls login hours, IP, and page layouts. For object/field level access, Permission Sets are equally important and more flexible.

### ❌ Mistake: "Permission Sets can restrict what Profile allows"
> Wrong. Permission Sets are **additive only**. If the Profile grants READ on Cases, no Permission Set can take that away. Only a Profile change can restrict.

### ❌ Tricky: "Who wins — Profile or Permission Set FLS?"
> The **MORE permissive** wins. If Profile says field is hidden but a Permission Set says visible → user SEES the field. This is a common security trap.

### ❌ Tricky: "What if no Profile and no Permission Set grants access?"
> Then the user has NO access — they can't see the object/field at all.

### ❌ Tricky: "Does `with sharing` enforce FLS?"
> **No.** `with sharing` enforces **record-level sharing** (which records you can see). FLS (which fields you can see) must be checked **separately** using `Schema.DescribeFieldResult.isAccessible()` or `Security.stripInaccessible()`.

---

## 9️⃣ Project-Based Interview Explanation

> *"In our pharmacovigilance application, we have a very detailed permission model using 26 permission sets. The core idea is that we keep the base profile very minimal — just enough to log in and see the app — and then we layer on permission sets based on each user's role.*
>
> *For example, we have `CP_Unblinding_Permission_Set` which is assigned to a very small group of users who are allowed to reveal blinded clinical trial data. This is a highly sensitive operation. By putting this in a permission set rather than a profile, we can easily track exactly who has this capability and audit assignments.*
>
> *We also have `IVP_CSR_Edit` for users who need to edit case safety reports, `CP_Medical_Review_Permission_Set` for medical reviewers, and `CP_Submission_Permission_Set` for regulatory submission specialists.*
>
> *In Apex code, we have classes like `CSRAPCSecurityService` and `CustomPermissionsByValues` that check these permissions at runtime before allowing certain operations — this is defense-in-depth security."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║       PROFILE vs PERMISSION SET — REVISION NOTES         ║
╚══════════════════════════════════════════════════════════╝

PROFILE
────────
• Mandatory — every user has exactly 1
• Controls: Object CRUD, FLS, Page Layouts, App Visibility
• Controls: Login Hours, Login IP Ranges, Record Types
• Changes affect ALL users on that profile
• Best practice: Keep MINIMAL (least privilege)

PERMISSION SET
───────────────
• Optional — user can have 0 or many
• Additive ONLY — cannot remove access
• Controls: Object CRUD, FLS, Custom Permissions, Apex access
• Changes affect only assigned users
• Cannot control Login Hours or Page Layouts
• Best practice: Use for all role-specific permissions

PERMISSION SET GROUP (Advanced)
────────────────────────────────
• Bundle of multiple Permission Sets
• Assign group instead of individual sets
• Supports Muting PS to remove within-group perms
• Easier bulk management

FLS UNION RULE
───────────────
• User gets MAX of Profile FLS + all Permission Set FLS
• More permissive always wins
• PS cannot restrict what Profile already allows

SECURITY IN APEX
─────────────────
• Schema.DescribeFieldResult.isAccessible() = FLS check
• Security.stripInaccessible(AccessType.READABLE, list) = strip inaccessible fields
• FeatureManagement.checkPermission('Name') = Custom Permission check
• with sharing = record-level security (NOT FLS)

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• 26 Permission Sets in force-app/main/default/permissionsets/
• Key sets: CP_Medical_Review, CP_Submission, CP_Unblinding
• Key sets: IVP_CSR_Edit, IVP_CSR_Readonly, IVP_CSR_Modify_All
• Profile: Admin.profile-meta.xml (only admin in source)
• Apex: CSRAPCSecurityService.cls, CustomPermissionsByValues.cls
• Pattern: Base profile + Permission Sets per role
```

---

## ✅ 11. Final Checklist

### 🔟 Top 10 Points
1. Profile = mandatory (1 per user); Permission Set = optional (0 or many)
2. Profile controls login hours and IP — Permission Sets cannot
3. Permission Sets are ADDITIVE only — cannot restrict Profile permissions
4. FLS Union Rule: more permissive always wins
5. `with sharing` ≠ FLS enforcement (they are separate concerns)
6. Use `Security.stripInaccessible()` to enforce FLS in Apex
7. Custom Permissions are ONLY available in Permission Sets, not Profiles
8. Permission Set Groups = bundle of sets for easier assignment
9. `FeatureManagement.checkPermission()` for Custom Permission checks
10. Best practice: Minimal profile + rich Permission Set model

### ❓ 5 Most Likely Questions
1. *"What is the difference between Profile and Permission Set?"*
2. *"Can Permission Sets remove access that a Profile grants?"*
3. *"How do you check FLS in Apex?"*
4. *"What is a Custom Permission?"*
5. *"How many profiles can a user have?"*

### 🚀 3 Advanced Concepts to Know
1. **Permission Set Groups with Muting Permission Sets** — removing within-group access
2. **FLS Union Rule** — more permissive always wins (security trap)
3. **`Security.stripInaccessible()`** — the Salesforce-recommended FLS enforcement pattern

---

*📌 Next: [Q6 — What are Roles, Role Hierarchy, and Sharing Rules?](./Q6_Roles_RoleHierarchy_SharingRules.md)*
