# 🎯 Question 8: Explain Record Types and Page Layouts

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"Record Types allow you to present different subsets of picklist values and assign different page layouts to different groups of users on the same object. Page Layouts control which fields appear on a record detail page and in what order. For example, on the Case object, you can have a 'Drug Adverse Event' record type for drug safety cases and a 'Device Adverse Event' type for medical devices — each showing different fields and picklist values. In our project, the global CSR hierarchy utilities reference `RecordType.DeveloperName` to distinguish between device and drug case types."*

### 🔊 Detailed Answer (1–2 minutes)
> *"Record Types serve two main purposes: they let you show different picklist values to different users on the same object, and they let you assign different page layouts to different users.*
>
> *Page Layouts control the UI presentation of a record — which fields are visible, which are required on the layout (not the same as required at the field level), field sections, related lists, and buttons.*
>
> *The assignment works like this: a user's Profile determines which Record Types they can access, and the Record Type determines which Page Layout they see.*
>
> *In Lightning Experience, we also have Lightning Record Pages (FlexiPages) — built with Lightning App Builder. These are more powerful than classic page layouts because you can embed LWC components, add conditional visibility, and create multiple pages for different device types.*
>
> *In our project, we have multiple Lightning FlexiPages like `Case_Console`, `Case_Record_Page_New`, and `CSR_Local_Record_Page` — built in Lightning App Builder with our custom Aura and LWC components embedded in them."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 Record Types

A **Record Type** is a categorization of records within an object:

**What Record Types control:**
- Different **picklist values** per record type
- Different **page layout** assignments
- Different **business processes** (for Cases, Leads, Opportunities)

**What Record Types do NOT control:**
- Field visibility (that's FLS)
- Record-level security (that's OWD/Sharing)
- Required vs optional fields at database level (that's field metadata)

**Assignment Flow:**
```
User's Profile → Assigned Record Types (can have multiple)
Record Type   → Assigned Page Layout (per Profile)
```

---

### 📌 Page Layouts

A **Page Layout** controls the user interface of a record detail/edit page:

**What Page Layouts control:**
- Which fields appear in Edit and Detail views
- Field section organization
- Field order
- Required/Read-only override at layout level
- Related lists shown
- Custom buttons and links
- Quick actions

**Classic vs Lightning:**
| Feature | Classic Page Layout | Lightning Record Page (FlexiPage) |
|---------|--------------------|---------------------------------|
| Built with | Page Layout editor | Lightning App Builder |
| Components | Fields, related lists | Fields, LWC, standard components |
| Conditional visibility | ❌ | ✅ (component filters) |
| Multiple layouts | 1 per record type per profile | Multiple by assignment criteria |
| Custom components | Limited | Full LWC support |

---

### 📌 Lightning Record Pages (FlexiPages) — Advanced

In Lightning Experience, the actual page you see on a record is a **FlexiPage**:

```
FlexiPage = Canvas for placing:
  ├── Standard components (Record Detail, Related Lists)
  ├── LWC components
  ├── Aura components
  ├── App Exchange components
  └── Standard tabs, layouts embedded
```

**Assignment options:**
- Default for all users
- By App
- By App and Profile
- By App and Record Type

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. Lightning FlexiPages — Your App Builder Pages

**File location:** `force-app/main/default/flexipages/`

| FlexiPage | Purpose |
|-----------|---------|
| `Case_Console.flexipage-meta.xml` | Main Case Console page (Utility Bar layout) |
| `Case_Layout.flexipage-meta.xml` | Standard Case record page |
| `Case_Layout_SM.flexipage-meta.xml` | Small/mobile layout variant |
| `Case_Record_Page_New.flexipage-meta.xml` | New Case record creation page |
| `Case_Record_Page_Collapse.flexipage-meta.xml` | Collapsed view Case page |
| `CSR_Local_Record_Page.flexipage-meta.xml` | Local case (country-specific) page |
| `CSR_Local_Record_Page_New.flexipage-meta.xml` | New local case page |
| `Connected_Analytics_UtilityBar.flexipage-meta.xml` | Analytics utility bar |
| `External_Analytics_UtilityBar.flexipage-meta.xml` | External analytics utility bar |
| `External_Dashboard_Record_Page.flexipage-meta.xml` | External dashboard view |

### B. Record Types in CSRGlobalHierarchyUtility

**File:** `force-app/main/default/classes/CSRGlobalHierarchyUtility.cls`

```apex
private static List<String> productGlobalParentLevelFieldToQuery = new List<String> {
    'DIVPBASE__CSR_Global_v1__r.RecordType.DeveloperName',
    'DIVPBASE__Product__r.DIVPBASE__yyProduct_Unique_Key__c'
};

private static List<String> eventGlobalParentLevelFieldToQuery = new List<String>{
    'DIVPBASE__CSR_Global_v1__r.RecordType.DeveloperName',
    'DIVPBASE__CSR_Reaction__r.DIVPBASE__Meddra_Ref_Id__c'
};
```

**What this shows:**
- Record Type `DeveloperName` is used to distinguish between different types of CSR Global records
- The code queries the RecordType relationship to determine how to process each record
- Different record types = different processing logic (device cases vs drug cases)

### C. RecordTypeEnum — Record Type Abstraction

**File:** `force-app/main/default/classes/RecordTypeEnum.cls`

Your project has a `RecordTypeEnum` class — this is a best practice for avoiding hardcoded Record Type strings scattered across the codebase.

### D. ActionSecurityService — Page Layout Security

**File:** `force-app/main/default/classes/ActionSecurityService.cls`

This service controls what actions (buttons) are shown on the page — complementing Page Layout button configuration with dynamic Apex-based security.

---

## 4️⃣ Real-Time Business Scenario

### Different Record Types for Different Case Categories

**Business Requirement:**
A pharma safety system handles 3 types of adverse events:
1. **Drug adverse events** — requires drug-specific fields (dosage, batch number)
2. **Device adverse events** — requires device-specific fields (device model, explant date)
3. **Vaccine adverse events** — requires vaccine-specific fields (vaccination date, lot code)

**Solution using Record Types:**
```
Case Object
  ├── Record Type: "Drug Case" (DeveloperName: Drug_Case)
  │    └── Page Layout: Drug_Case_Layout (shows drug fields)
  ├── Record Type: "Device Case" (DeveloperName: Device_Case)
  │    └── Page Layout: Device_Case_Layout (shows device fields)
  └── Record Type: "Vaccine Case" (DeveloperName: Vaccine_Case)
       └── Page Layout: Vaccine_Case_Layout (shows vaccine fields)
```

**In Apex — different logic per Record Type:**
```apex
if (caseRecord.RecordType.DeveloperName == 'Device_Case') {
    // Execute device-specific processing
} else if (caseRecord.RecordType.DeveloperName == 'Drug_Case') {
    // Execute drug-specific processing
}
```

---

## 5️⃣ Technical Deep Dive

### Querying Record Types in Apex

```apex
// Get all active Record Type Ids for an object
Map<String, Id> recordTypeMap = new Map<String, Id>();
for (RecordType rt : [
    SELECT Id, DeveloperName, Name
    FROM RecordType
    WHERE SObjectType = 'Case'
    AND IsActive = true
]) {
    recordTypeMap.put(rt.DeveloperName, rt.Id);
}

// Use DeveloperName (not Name) in code — Names can change, DeveloperName can't
Id deviceCaseRtId = recordTypeMap.get('Device_Case');
```

### Schema Method (No SOQL needed — Better for Governor Limits)

```apex
// Better approach — uses Schema describe (no SOQL)
Map<String, Schema.RecordTypeInfo> rtMap = 
    Schema.SObjectType.Case.getRecordTypeInfosByDeveloperName();

Id deviceCaseRtId = rtMap.get('Device_Case').getRecordTypeId();
```

> ✅ **Best Practice:** Always use `DeveloperName` (API name) in code, never `Name` (label). Labels can be translated and changed. DeveloperNames cannot be changed without data migration.

---

## 6️⃣ Code Example — Record Type Utility

```apex
public class RecordTypeUtil {

    // Cache to avoid repeated Schema calls
    private static Map<String, Map<String, Schema.RecordTypeInfo>> rtCache = 
        new Map<String, Map<String, Schema.RecordTypeInfo>>();

    // Get Record Type Id — no SOQL (uses Schema cache)
    public static Id getRecordTypeId(String sObjectApiName, String developerName) {
        if (!rtCache.containsKey(sObjectApiName)) {
            Schema.SObjectType sObjType = Schema.getGlobalDescribe().get(sObjectApiName);
            rtCache.put(sObjectApiName, 
                sObjType.getDescribe().getRecordTypeInfosByDeveloperName());
        }
        
        Schema.RecordTypeInfo rtInfo = rtCache.get(sObjectApiName).get(developerName);
        if (rtInfo == null) {
            throw new IllegalArgumentException(
                'Record Type not found: ' + developerName + ' on ' + sObjectApiName
            );
        }
        return rtInfo.getRecordTypeId();
    }

    // Get Record Type Name from Id
    public static String getRecordTypeName(String sObjectApiName, Id recordTypeId) {
        for (Schema.RecordTypeInfo rti : 
                Schema.getGlobalDescribe().get(sObjectApiName)
                    .getDescribe().getRecordTypeInfos()) {
            if (rti.getRecordTypeId() == recordTypeId) {
                return rti.getDeveloperName();
            }
        }
        return null;
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **What is a Record Type?** | A categorization that provides different picklist values and page layouts to different users |
| 2 | **What do Record Types control?** | Picklist values, Page Layout assignment, Business Processes |
| 3 | **What is a Page Layout?** | Defines which fields appear on a record page and their arrangement |
| 4 | **What is a Lightning Record Page?** | A FlexiPage built in Lightning App Builder — can include LWC components |
| 5 | **What is the assignment order for page layouts?** | Profile → Record Type → Page Layout |
| 6 | **Can you have different page layouts for different users on the same record type?** | Yes — through Profile assignment |
| 7 | **What is the difference between field-level required and layout-level required?** | Field-level required = must be filled in ALL contexts; Layout required = required only on that layout |
| 8 | **Why use `DeveloperName` instead of `Name` in Apex?** | `Name` can change (translated, edited); `DeveloperName` is immutable API name |
| 9 | **What is `Schema.SObjectType.Case.getRecordTypeInfosByDeveloperName()`?** | Gets all Record Type info without a SOQL query — uses Schema describe |
| 10 | **What is a FlexiPage?** | A Lightning Record Page/App Page/Home Page built with Lightning App Builder |
| 11 | **Can LWC components appear on Page Layouts?** | LWC components appear on FlexiPages (Lightning Record Pages), not classic page layouts |
| 12 | **What is Business Process?** | A subset of picklist values for Status field on Cases, Leads, Opportunities — controlled by Record Type |
| 13 | **Can a user have access to multiple Record Types?** | Yes — a Profile can be assigned multiple Record Types for the same object |
| 14 | **What happens if a user has no assigned Record Type?** | The Master record type is used as the default |
| 15 | **What is conditional component visibility in Lightning App Builder?** | Ability to show/hide components based on record field values, user permissions, or device type |

---

## 8️⃣ Tricky Questions & Common Mistakes

### ❌ Mistake: "Record Type controls field visibility"
> Wrong. Record Types only control PICKLIST values and PAGE LAYOUT assignment. Field visibility is FLS (Field-Level Security).

### ❌ Mistake: "Page Layout required = field is required"
> Wrong. Layout-required means required ONLY on that specific layout. The field can be blank if saved via API or other layouts. Field-level required (in object metadata) is enforced everywhere.

### ❌ Tricky: "Can you change RecordType.DeveloperName?"
> No — DeveloperName cannot be changed once created if records exist for that type. You'd need to migrate data to a new record type.

### ❌ Tricky: "What Record Type does a new record get if user has only one option?"
> Salesforce skips the Record Type selection dialog and defaults to that single record type.

---

## 9️⃣ Project-Based Interview Explanation

> *"Our project uses Record Types on the global CSR case object to differentiate between device cases and drug cases. In `CSRGlobalHierarchyUtility`, we query `RecordType.DeveloperName` through relationships to determine which type of case processing to execute — device cases go through device-specific validation logic while drug cases go through the standard pharmacovigilance workflow.*
>
> *For the UI, we use Lightning FlexiPages built in Lightning App Builder. We have multiple page configurations: `Case_Console` for the main workspace (Console navigation with utility bar), `Case_Record_Page_New` for new case creation, and `CSR_Local_Record_Page` for country-specific local cases. These FlexiPages embed our custom Aura components like `CSR_Summary`, `CSRForm`, and `CSR_Grid` to build the complex case entry and review interfaces."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║       RECORD TYPES & PAGE LAYOUTS — REVISION NOTES       ║
╚══════════════════════════════════════════════════════════╝

RECORD TYPES
─────────────
• Category within an object (e.g., Drug Case, Device Case)
• Controls: Picklist values, Page Layout, Business Process
• Does NOT control: FLS, record visibility, required fields
• Assignment: Profile → allowed record types
• In Apex: use DeveloperName (not Name/Label)
• Schema (no SOQL): SObjectType.Case.getRecordTypeInfosByDeveloperName()

PAGE LAYOUTS
─────────────
• Controls UI: fields, order, sections, related lists, buttons
• Layout-required ≠ field-required (layout only enforces on that layout)
• Assignment: Profile + Record Type → Page Layout

LIGHTNING RECORD PAGES (FlexiPage)
────────────────────────────────────
• Modern replacement for classic page layouts in Lightning
• Built in Lightning App Builder
• Can embed LWC, Aura, standard components
• Conditional visibility: show/hide by field value, permission, device
• Assignment: Default / by App / by App+Profile / by App+RecordType

BEST PRACTICES
──────────────
• Always use DeveloperName in code (never Name/Label)
• Cache Schema describe results to avoid repeat calls
• Don't hardcode Record Type IDs — use describe maps
• Use RecordTypeEnum or utility class for centralized access

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• FlexiPages: Case_Console, Case_Layout, CSR_Local_Record_Page (10+ pages)
• RecordTypeEnum.cls — centralized record type constants
• CSRGlobalHierarchyUtility.cls — queries RecordType.DeveloperName
• Multiple case types: Drug, Device, Vaccine case processing
• ActionSecurityService.cls — dynamic button/action security
```

---

*📌 Next: [Q9 — What is a Lightning App Builder?](./Q9_Lightning_App_Builder.md)*
