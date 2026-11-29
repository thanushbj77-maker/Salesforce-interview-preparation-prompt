# 🎯 Question 20 & 21: What is a Trigger? When to Use? Explain Trigger Context Variables.

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"An Apex Trigger is a piece of code that automatically runs before or after a DML operation (insert, update, delete, upsert, undelete) on a Salesforce object. It's used when you need to enforce complex business rules that Flow or Validation Rules can't handle. Trigger context variables like `Trigger.new`, `Trigger.old`, `Trigger.newMap`, and `Trigger.oldMap` provide access to the records being processed. In our project, we have over 100 triggers, all following the single-trigger-per-object pattern — the trigger delegates entirely to a handler class, keeping the trigger file clean."*

### 🔊 Detailed Answer (1–2 minutes)
> *"A Trigger is event-driven Apex code that fires automatically when records are inserted, updated, deleted, or undeleted. There are two contexts: before triggers fire before the record is saved to the database (so you can modify field values), and after triggers fire after the record is saved (so you have the record ID and can create related records).*
>
> *Trigger context variables are special system variables available inside a trigger: `Trigger.new` is the list of new records being inserted or updated; `Trigger.old` is the list of records before the update or the records being deleted; `Trigger.newMap` and `Trigger.oldMap` are maps of these by ID for quick lookup.*
>
> *In our project, all triggers follow the same pattern: one trigger file per object, three lines of code, delegating to a handler. The base `TriggerHandler` class handles recursion prevention via a `LoopCount` mechanism, trigger bypass via Custom Settings, and routing to the right lifecycle method (beforeInsert, afterUpdate, etc.). The handler class then calls service classes for actual business logic."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 Trigger Syntax

```apex
trigger TriggerName on ObjectName (events) {
    // body
}

// Events: before/after insert, update, delete, undelete
trigger CaseTrigger on Case (before insert, before update, after insert, after update, after delete, after undelete) {
    // logic
}
```

---

### 📌 Trigger Contexts — Before vs After

| Context | Record State | Record ID | Modify Fields | Create Related Records |
|---------|-------------|----------|--------------|----------------------|
| **Before Insert** | Not saved yet | ❌ No Id | ✅ Yes | ❌ No related records |
| **Before Update** | Not saved yet | ✅ Has Id | ✅ Yes | ❌ Not recommended |
| **Before Delete** | Will be deleted | ✅ Has Id | ❌ No | ❌ Not recommended |
| **After Insert** | Saved | ✅ Has Id | ❌ No (must use DML) | ✅ Yes |
| **After Update** | Saved | ✅ Has Id | ❌ No (must use DML) | ✅ Yes |
| **After Delete** | Deleted | ✅ Has Id | N/A | ✅ Yes |
| **After Undelete** | Restored | ✅ Has Id | ❌ No | ✅ Yes |

---

### 📌 Trigger Context Variables

| Variable | Type | Available In | Description |
|---------|------|-------------|-------------|
| `Trigger.new` | `List<SObject>` | Insert, Update | New record values |
| `Trigger.old` | `List<SObject>` | Update, Delete | Previous record values |
| `Trigger.newMap` | `Map<Id, SObject>` | Update, After Insert | New records by Id |
| `Trigger.oldMap` | `Map<Id, SObject>` | Update, Delete | Old records by Id |
| `Trigger.isInsert` | `Boolean` | All | Is this an insert? |
| `Trigger.isUpdate` | `Boolean` | All | Is this an update? |
| `Trigger.isDelete` | `Boolean` | All | Is this a delete? |
| `Trigger.isUndelete` | `Boolean` | All | Is this an undelete? |
| `Trigger.isBefore` | `Boolean` | All | Is this before save? |
| `Trigger.isAfter` | `Boolean` | All | Is this after save? |
| `Trigger.isExecuting` | `Boolean` | All | Is code running in trigger context? |
| `Trigger.size` | `Integer` | All | Number of records in trigger |
| `Trigger.operationType` | `System.TriggerOperation` | All | Enum: BEFORE_INSERT, AFTER_UPDATE, etc. |

---

### 📌 Trigger Best Practices

```
1. One trigger per object — no exceptions
2. Zero business logic in trigger file
3. Delegate to handler class immediately
4. Handler extends base TriggerHandler
5. Business logic in Service layer
6. No SOQL in loops (via trigger or handler)
7. No DML in loops
8. Prevent recursion
9. Support trigger bypass mechanism
10. Test for bulk (200+ records)
```

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. All 100+ Triggers Follow the Same Pattern

**File:** `force-app/main/default/triggers/CSR.trigger`
```apex
trigger CSR on Case (before insert, before update, after update, after insert) {
    new CaseTriggerHandler().run();
}
```

**File:** `force-app/main/default/triggers/CSRPatient.trigger`
```apex
trigger CSRPatient on DIVPBASE__CSR_Patient__c (before insert, before update, after insert, after update) {
    new CSRPatientTriggerHandler().run();
}
```

**File:** `force-app/main/default/triggers/CSRReaction.trigger`
```apex
trigger CSRReaction on DIVPBASE__CSR_Reaction__c (before insert, before update, after insert, after update) {
    new CSRReactionTriggerHandler().run();
}
```

> **Pattern:** Every trigger is 3 lines. Object name, events, one line delegating to handler. That's it.

### B. `CaseTriggerHandler` — Real Handler Implementation

```apex
public with sharing class CaseTriggerHandler extends TriggerHandler {
    
    // Constants
    private static final String CLASS_NAME = 'CaseTriggerHandler';
    
    // ✅ BEFORE INSERT
    protected override void beforeInsert() {
        List<Case> newCases = (List<Case>) Trigger.new;
        
        // Collect IDs for SOQL (outside loop ✅)
        Set<Id> caseCategories = new Set<Id>();
        for (Case c : newCases) {
            if (c.DIVPBASE__Category__c != null) {
                caseCategories.add(c.DIVPBASE__Category__c);
            }
        }
        
        // Set modified date
        for (Case c : newCases) {
            if (c.Type != null) {
                c.DIVPBASE__CSR_Modified_Date_GMT__c = System.now();  // ← Modifying field BEFORE save ✅
            }
        }
        
        populateCaseSeriousness(newCases);
        pupulateWorkflowStatus(newCases);
        populatePriority(newCases, caseCategories);
    }
    
    // ✅ BEFORE UPDATE
    protected override void beforeUpdate() {
        List<Case> newCases = (List<Case>) Trigger.new;
        Map<Id, Case> oldCases = (Map<Id, Case>) Trigger.oldMap;  // Using Trigger.oldMap ✅
        
        // Detect changes using Trigger.oldMap
        for (Case c : newCases) {
            Case oldCase = oldCases.get(c.Id);
            if (c.Status != oldCase.Status) {
                // Status changed — do something
                c.DIVPBASE__CSR_Modified_Date_GMT__c = System.now();
            }
        }
        
        CaseService.recalculateMRD(newCases, oldCases);
    }
    
    // ✅ AFTER INSERT
    protected override void afterInsert() {
        List<Case> newCases = (List<Case>) Trigger.new;
        // Can create related records now (Id is available)
        // Cannot modify Trigger.new fields directly — must use DML
    }
    
    // ✅ AFTER UPDATE
    protected override void afterUpdate() {
        Map<Id, Case> newMap = (Map<Id, Case>) Trigger.newMap;
        Map<Id, Case> oldMap = (Map<Id, Case>) Trigger.oldMap;
        // Both maps available for change detection
    }
}
```

### C. Trigger Bypass Mechanism

```apex
// From TriggerHandler.run():
DIVPBASE__CSR_Automation_Configuration__c triggerSetting = 
    DIVPBASE__CSR_Automation_Configuration__c.getInstance();

if (triggerSetting.DIVPBASE__Triggers__c     // Custom Setting bypass ✅
    || DISABLE_ALL_TRIGGERS                  // Static flag bypass ✅
    || !validateRun()) {                     // Validation bypass ✅
    return;  // Skip all trigger logic
}
```

**When bypass is used:**
- Data migration (import large volumes without trigger side effects)
- Fix-up scripts (admin corrects data without triggering workflows)
- Performance testing (bypass triggers to test pure data load speed)

### D. Trigger Context Variables in Use

```apex
// From CaseTriggerHandler.beforeUpdate()
protected override void beforeUpdate() {
    List<Case> newCases = (List<Case>) Trigger.new;      // New values
    Map<Id, Case> oldCases = (Map<Id, Case>) Trigger.oldMap;  // Old values by Id

    // Detect field change using Trigger.oldMap
    for (Case c : newCases) {
        Case oldCase = oldCases.get(c.Id);
        
        if (c.Status != oldCase.Status) {
            // Status changed — log it
        }
        if (c.OwnerId != oldCase.OwnerId) {
            // Owner changed — trigger reassignment workflow
        }
    }
}
```

---

## 4️⃣ Real-Time Business Scenario

### Trigger Flow for Case Status Change

```
User changes Case Status from "New" to "Medical Review"
              ↓
CSR.trigger (before update) fires
              ↓
CaseTriggerHandler.beforeUpdate()
  → Detect status change via Trigger.old vs Trigger.new
  → Set CSR_Modified_Date_GMT__c = System.now()
  → Recalculate MRD (Maximum Due Date)
              ↓
Record saves to database
              ↓
CSR.trigger (after update) fires
              ↓
CaseTriggerHandler.afterUpdate()
  → Detect status changed
  → Enqueue CSRCloneAsync Queueable for version creation
  → Publish Platform Event for notification
              ↓
Platform Event triggers UI refresh
              ↓
User sees updated case with new status
```

---

## 5️⃣ Technical Deep Dive

### Trigger Recursion Prevention

```apex
// Without recursion prevention:
Trigger fires → afterUpdate → update Case → Trigger fires again →
afterUpdate → update Case → ... INFINITE LOOP → LimitException

// With TriggerHandler.LoopCount:
Run 1: count = 1 → OK
Run 2: count = 2 → OK
Run 3: count = 3 → OK
Run 4: count = 4 → OK
Run 5: count = 5 → OK
Run 6: count = 6 > max(5) → TriggerHandlerException thrown
```

### Trigger Order Execution Issues

```
Trigger1.afterUpdate fires
  → update Case record (DML)
    → Trigger1.afterUpdate fires AGAIN (Trigger.isUpdate = true)
    → Workflow fires (if field updated by Workflow)
      → Trigger1.beforeUpdate fires AGAIN
      → Trigger1.afterUpdate fires AGAIN
```

This is why recursion prevention is **critical**.

### Static Variables for Recursion Control

```apex
// Alternative recursion control using static boolean
public class CaseTriggerHandler extends TriggerHandler {
    public static Boolean isFirstRun = true;
    
    protected override void afterUpdate() {
        if (isFirstRun) {
            isFirstRun = false;  // Set to false immediately
            // Do work...
            // Subsequent trigger runs will be skipped
        }
    }
}
```

---

## 6️⃣ Code Example — Production-Quality Trigger Pattern

```apex
// ═══════════════════════════════════════
// 1. TRIGGER FILE — 3 lines, nothing else
// ═══════════════════════════════════════
trigger AccountTrigger on Account (
    before insert, before update, before delete,
    after insert, after update, after delete, after undelete
) {
    new AccountTriggerHandler().run();
}

// ═══════════════════════════════════════════
// 2. HANDLER CLASS — context routing + minimal logic
// ═══════════════════════════════════════════
public with sharing class AccountTriggerHandler extends TriggerHandler {
    
    private List<Account> newList;
    private List<Account> oldList;
    private Map<Id, Account> newMap;
    private Map<Id, Account> oldMap;
    
    public AccountTriggerHandler() {
        this.newList = (List<Account>) Trigger.new;
        this.oldList = (List<Account>) Trigger.old;
        this.newMap  = (Map<Id, Account>) Trigger.newMap;
        this.oldMap  = (Map<Id, Account>) Trigger.oldMap;
    }
    
    // Before save — can modify field values
    protected override void beforeInsert() {
        AccountService.setDefaults(this.newList);
    }
    
    // After save — create related records, enqueue async
    protected override void afterInsert() {
        AccountService.createRelatedContacts(this.newMap);
    }
    
    // Detect changes using Trigger.oldMap
    protected override void afterUpdate() {
        AccountService.handleNameChange(this.newMap, this.oldMap);
    }
}

// ═══════════════════════════════════════════════════════
// 3. SERVICE CLASS — bulkified business logic
// ═══════════════════════════════════════════════════════
public with sharing class AccountService {
    
    public static void setDefaults(List<Account> accounts) {
        for (Account acc : accounts) {
            if (String.isBlank(acc.Industry)) {
                acc.Industry = 'Technology';  // Modify before save ✅
            }
        }
    }
    
    public static void handleNameChange(
        Map<Id, Account> newMap, Map<Id, Account> oldMap
    ) {
        List<Account> changed = new List<Account>();
        for (Id accId : newMap.keySet()) {
            if (newMap.get(accId).Name != oldMap.get(accId).Name) {
                changed.add(newMap.get(accId));
            }
        }
        if (!changed.isEmpty()) {
            // Single DML, bulkified ✅
            update changed;
        }
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **What is an Apex Trigger?** | Code that automatically runs before or after DML on a Salesforce object |
| 2 | **What is `Trigger.new`?** | List of new record values (Insert or Update) |
| 3 | **What is `Trigger.old`?** | List of records before update, or records being deleted |
| 4 | **What is `Trigger.newMap`?** | Map of `Id → SObject` for new values (after insert or update) |
| 5 | **What is the difference between before and after trigger?** | Before = record not yet saved, can modify fields; After = record saved, has Id |
| 6 | **Can you modify Trigger.new in an after trigger?** | No — `Trigger.new` is read-only in after context. Must use DML to update |
| 7 | **What is `Trigger.isExecuting`?** | Returns true if code is running in a trigger context |
| 8 | **How do you detect field change in a trigger?** | Compare `Trigger.new[i].Field` with `Trigger.oldMap.get(id).Field` |
| 9 | **Why use Trigger Handler Pattern?** | Separates trigger logic from business logic; prevents recursion; enables bypass |
| 10 | **What is trigger recursion?** | A trigger causes DML on the same object, re-firing the trigger infinitely |
| 11 | **How do you prevent trigger recursion?** | Static boolean flag, TriggerHandler LoopCount, or `TriggerHandler.bypass()` |
| 12 | **Can a trigger make callouts?** | Not synchronously. Use Queueable with `Database.AllowsCallouts` after trigger |
| 13 | **What is the Order of Execution?** | Validation → Before Trigger → After Trigger → Workflow → Flow → Commit |
| 14 | **Can you have multiple triggers per object?** | Yes, but it's a bad practice — order not guaranteed. Use 1 trigger. |
| 15 | **What events can a trigger fire on?** | insert, update, delete, undelete (before/after for each) |

---

## 9️⃣ Project-Based Interview Explanation

> *"Our project has over 100 triggers — one per object. The pattern is consistent: every trigger file is 3 lines, delegating to a handler class. For example, `CSR.trigger` just calls `new CaseTriggerHandler().run()`.*
>
> *`CaseTriggerHandler` extends our base `TriggerHandler` class and overrides only the methods it needs: `beforeInsert()` for setting modified dates and calculating priority, `beforeUpdate()` for detecting status changes and recalculating due dates, and `afterUpdate()` for triggering async case version creation.*
>
> *The trigger context variables are used extensively. In `beforeUpdate()`, we cast `Trigger.oldMap` to `Map<Id, Case>` and use it to detect changes: if `c.Status != oldCase.Status`, a status change occurred. In `beforeInsert()`, we cast `Trigger.new` to `List<Case>` and iterate over it to set default values before the records are saved.*
>
> *The recursion prevention in `TriggerHandler` has a maximum of 5 loops — this is critical because our triggers sometimes trigger workflow field updates which re-fire the trigger. Without the LoopCount, we'd hit governor limits on every complex update."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║           TRIGGERS & CONTEXT VARIABLES — NOTES           ║
╚══════════════════════════════════════════════════════════╝

TRIGGER SYNTAX
──────────────
trigger Name on Object (events) { new Handler().run(); }
Events: before/after + insert/update/delete/undelete

CONTEXT VARIABLES
──────────────────
Trigger.new      → List — new values (insert/update)
Trigger.old      → List — old values (update/delete)
Trigger.newMap   → Map<Id,SObject> — new by Id (insert after/update)
Trigger.oldMap   → Map<Id,SObject> — old by Id (update/delete)
Trigger.isInsert → Boolean
Trigger.isUpdate → Boolean
Trigger.isDelete → Boolean
Trigger.isBefore → Boolean
Trigger.isAfter  → Boolean
Trigger.size     → record count

BEFORE vs AFTER
───────────────
Before: modify fields (c.Field = 'value'), no Id yet on insert
After:  record saved, Id available, create related records (DML)

BEST PRACTICES
──────────────
• 1 trigger per object
• Zero logic in trigger — delegate to Handler
• Handler extends TriggerHandler base
• Business logic in Service layer
• No SOQL/DML in loops
• Recursion prevention
• Bypass mechanism via Custom Setting

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• 100+ triggers — all 3 lines, delegate to handler
• CSR.trigger → CaseTriggerHandler extends TriggerHandler
• TriggerHandler: LoopCount (max 5), Custom Setting bypass
• CaseTriggerHandler: beforeInsert (defaults), beforeUpdate (change detect)
• Context var usage: Trigger.oldMap for status change detection
• Bypass: CSR_Automation_Configuration__c.Triggers__c = true
```

---

*📌 Next: [Q22 — What is a Batch Apex?](./Q22_Batch_Apex.md)*
