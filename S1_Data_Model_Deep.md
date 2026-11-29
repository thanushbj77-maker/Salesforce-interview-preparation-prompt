# 📘 Section 1: Salesforce Fundamentals and Data Model (Deep)

> **Experience Level:** 4.4–5 Years | **Skips:** Basic SF overview already in Q1–Q4

---

## Q1: What is the difference between a Standard, Custom, and External Object?

| Object Type | Description | API Suffix | Example |
|------------|-------------|-----------|---------|
| **Standard** | Pre-built by Salesforce | No suffix | Account, Case, Contact |
| **Custom** | Created by org/developer | `__c` | DIVPBASE__Job_Log__c |
| **External** | Maps to external data (OData/Apex) | `__x` | ERP_Order__x |

External objects: data lives outside Salesforce, accessed via Salesforce Connect. No DML on external objects.

---

## Q2: Lookup vs Master-Detail — When to Choose?

| Feature | Lookup | Master-Detail |
|---------|--------|--------------|
| Required? | Optional | Required (always linked) |
| Cascade delete | ❌ No (child stays) | ✅ Yes (child deleted) |
| Roll-up summary | ❌ No | ✅ Yes |
| Sharing | Child inherits own sharing | Child inherits master's sharing |
| OWD | Independent | Determined by master |
| Reparenting | ✅ Allowed | ❌ Not allowed (by default) |

**When to use Lookup:**
- Child can exist independently (e.g., Contact → Account optional)
- You need independent sharing

**When to use Master-Detail:**
- Child has no meaning without parent (e.g., Case Line Item → Case)
- You need roll-up summaries (COUNT, SUM, MIN, MAX)

---

## Q3: What Happens When Parent is Deleted in Master-Detail?

```
Master record deleted → ALL Detail (child) records deleted automatically
No way to prevent this — it's enforced by the relationship

Compare to Lookup:
  Lookup parent deleted → child record stays (lookup field cleared to null)
  You can configure: Clear the field, Restrict delete, or Don't allow delete
```

---

## Q4: What are Junction Objects? Many-to-Many with Example.

```
Salesforce has no native many-to-many. Solution: Junction Object
  A ←(MD)— Junction —(MD)→ B

Example:
  Case ← Case_Product__c → Product2
  One Case can have many Products
  One Product can be on many Cases
  Case_Product__c = junction

In pharma project:
  DIVPBASE__Case_Drug__c — junction between Case (CSR) and Drug Product
  Allows one CSR to have multiple drugs, each drug on multiple CSRs
```

**Two Master-Detail fields** = Junction Object. Shares master's sharing model.

---

## Q5: Roll-Up Summary Fields — What and Limitations

```apex
// Roll-up summary available on Master (not Lookup) side
// Types: COUNT, SUM, MIN, MAX
// Example: Count open reactions on a CSR

COUNT of DIVPBASE__Case_Reaction__c WHERE Status = 'Open'
→ Displayed on Case (master)

Limitations:
  ❌ Max 25 roll-up summary fields per object
  ❌ Not supported on Lookup relationships
  ❌ Cannot use on objects related via Lookup to the target
  ❌ Cannot reference cross-filter or time-dependent fields
  ❌ Not real-time (recalculated asynchronously for large volumes)
```

---

## Q6: Formula Field vs Roll-Up Summary Field

| Feature | Formula Field | Roll-Up Summary |
|---------|--------------|----------------|
| Calculates from | Current record fields | Child records |
| Relationship needed | No | Master-Detail required |
| Stored in DB | ❌ Computed on read | ✅ Stored |
| Performance | Computed at runtime | Pre-computed |
| Use for | Field calculations | Aggregations |

---

## Q7: Record Types vs Page Layouts vs Lightning Record Pages

```
Record Types:
  → Categorize records (e.g., CSR type: Initial, Follow-Up, Amendment)
  → Control picklist values per record type
  → Assign different page layouts per record type + profile

Page Layouts:
  → Define WHICH fields appear, in what order, required or not
  → Assigned via: Profile + Record Type combination
  → Classic concept — still used in Lightning

Lightning Record Pages (FlexiPages):
  → Full Lightning App Builder canvas
  → Mix standard + custom LWC components
  → Conditional visibility rules
  → Dynamic forms (field-level visibility without page layout)
  → Assigned to App, Record Type, Profile combinations
```

**In your project:** `flexipages/Case_Console.flexipage-meta.xml`, `Case_Layout.flexipage`, `CSR_Local_Record_Page.flexipage` — all custom Lightning Record Pages built in App Builder.

---

## Q8: Data Model for Case-Management App

```
Customer Case Management:
  Account (Customer)
    └── Contact (Person at customer)
         └── Case (Support request)
               ├── Case Comment (back-and-forth communication)
               ├── Attachment / ContentDocumentLink (files)
               ├── Task (follow-up actions)
               └── Case Milestone (SLA tracking)

Design decisions:
  Account → Case: Lookup (case can exist without account for direct consumers)
  Case → Case Comment: Master-Detail (comment meaningless without case)
  Case → Task: Lookup (task can exist independently)
  Case → Case: Lookup self-join for related cases
```

---

## Q9: External IDs — How They Help Integration

```apex
// External ID: a custom field marked as External ID
// Used for: upsert matching, anti-join SOQL, Mulesoft integration

// Mark field as External ID in field definition
// In your project: used to match Mulesoft case records to Salesforce records

// Upsert by External ID
Case c = new Case(
    External_Case_Id__c = 'MUL-12345',  // External ID field
    Status = 'New'
);
Database.upsert(c, Case.External_Case_Id__c, false);
// If External_Case_Id__c = 'MUL-12345' exists → update
// Otherwise → insert

// Benefits:
// 1. No need to store Salesforce IDs in external system
// 2. Idempotent upserts
// 3. Can be used in SOSL searches
```

---

## Q10: Considerations When Changing a Field's Data Type in Production

```
SAFE (usually):
  Text → Long Text Area (expand)
  Number → Text (convert, lose validation)
  Picklist → Text

RISKY (data loss):
  Text → Picklist (existing values may not match picklist)
  Number → Currency (conversion math)
  Multi-select Picklist → Picklist (values truncated)

WHAT HAPPENS:
  Salesforce may need to convert data
  Existing data may be cleared (some conversions)
  Reports, formulas, validation rules referencing field may break
  Apex code using the field type may fail

SAFE PROCESS:
  1. Create new field with new type
  2. Data migration (formula or batch job to copy)
  3. Update all references (code, formulas, reports)
  4. Test thoroughly in sandbox
  5. Retire old field
  NEVER change type directly in production without testing
```

---

## Revision Notes

```
DATA MODEL KEY POINTS
─────────────────────
Standard: Account, Case, Contact — no suffix
Custom: __c — org-created
External: __x — Salesforce Connect, external data

LOOKUP vs MD
─────────────
Lookup: optional, no cascade delete, no roll-up, independent sharing
MD: required, cascade delete, roll-up summary, inherits sharing

JUNCTION OBJECT
───────────────
2 MD fields to 2 objects → many-to-many
Example: Case_Drug__c between Case and Product2

RECORD TYPE vs PAGE LAYOUT vs FLEXIPAGE
─────────────────────────────────────────
Record Type: categorize + picklist control
Page Layout: field arrangement (profile + RT)
FlexiPage: LWC-based, App Builder, conditional visibility

EXTERNAL ID
───────────
Marked field → used for upsert matching
Mulesoft integration: External_Case_Id__c

YOUR PROJECT DATA MODEL
───────────────────────
Case (CSR) → Master object
  DIVPBASE__Case_Drug__c (junction)
  DIVPBASE__Case_Reaction__c (child)
  DIVPBASE__Case_Patient__c (child)
  DIVPBASE__Job_Log__c (tracking)
  10+ FlexiPages for different views
```
