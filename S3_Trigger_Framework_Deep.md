# 📘 Section 3: Apex Triggers and Trigger Framework — Deep Dive

> **Experience Level:** 4.4–5 Years | **Skips:** Basic trigger syntax already in Q20–Q21

---

## Q1: Before vs After Triggers — When to Use Each

```apex
// BEFORE TRIGGER:
// → Record is NOT yet in database
// → Can MODIFY Trigger.new fields (changes saved automatically)
// → Can call addError() to prevent save
// → NO need to DML the record — your changes on Trigger.new are saved
// Use for: field defaults, validation, field calculations before save

trigger Case on Case (before insert, before update) {
    for (Case c : Trigger.new) {
        if (c.Priority == null) c.Priority = 'Medium';  // Saved automatically
        if (c.Description == null) {
            c.addError('Description is required');  // Prevents save
        }
    }
}

// AFTER TRIGGER:
// → Record IS in database (has an ID after insert)
// → Trigger.new fields are READ-ONLY
// → Must use DML to change related records
// Use for: creating child records, updating related objects, sending notifications

trigger Case on Case (after insert) {
    List<Task> tasks = new List<Task>();
    for (Case c : Trigger.new) {
        tasks.add(new Task(WhatId = c.Id, Subject = 'Follow up'));
    }
    insert tasks;  // DML required
}
```

---

## Q2: All Trigger Context Variables

```apex
Trigger.new          // List<SObject>: new record values (insert, update, undelete)
Trigger.old          // List<SObject>: old record values (update, delete)
Trigger.newMap       // Map<Id,SObject>: new records by ID (update, after insert)
Trigger.oldMap       // Map<Id,SObject>: old records by ID (update, delete)

Trigger.isInsert     // true if insert event
Trigger.isUpdate     // true if update event
Trigger.isDelete     // true if delete event
Trigger.isUndelete   // true if undelete event
Trigger.isBefore     // true if before context
Trigger.isAfter      // true if after context
Trigger.isExecuting  // true if trigger is currently executing
Trigger.size         // number of records in this invocation

// AVAILABILITY per event:
// INSERT before: Trigger.new ✅, Trigger.old ❌, Trigger.newMap ❌ (no ID yet)
// INSERT after:  Trigger.new ✅, Trigger.old ❌, Trigger.newMap ✅ (has ID)
// UPDATE:        Trigger.new ✅, Trigger.old ✅, Trigger.newMap ✅, Trigger.oldMap ✅
// DELETE before: Trigger.new ❌, Trigger.old ✅, Trigger.oldMap ✅
// DELETE after:  Trigger.new ❌, Trigger.old ✅, Trigger.oldMap ✅
// UNDELETE:      Trigger.new ✅, Trigger.old ❌, Trigger.newMap ✅
```

---

## Q3: Why Must Triggers Be Bulkified?

```
Salesforce can pass UP TO 200 records per trigger invocation
  → Data Loader with 200 rows = 1 trigger call with 200 records (1 SOQL for all)
  → Data Loader with 200 rows = 200 trigger calls each with 1 record (200 SOQL) ← WRONG

If you write non-bulkified code:
  for (Case c : Trigger.new) {
      List<Contact> contacts = [SELECT Id FROM Contact WHERE...];  // ❌ SOQL in loop
  }
  → 200 records × 1 SOQL = 200 SOQL → EXCEEDS 100 SOQL limit → RUNTIME ERROR

Bulkified version:
  Set<Id> ids = new Set<Id>();
  for (Case c : Trigger.new) { ids.add(c.AccountId); }
  Map<Id, Contact> map = new Map<Id, Contact>([SELECT Id... WHERE Id IN :ids]);
  → 1 SOQL for 200 records ✅
```

---

## Q4: Process 200 Records in Single Trigger Invocation

```apex
// CaseTriggerHandler.cls — real pattern from your project
protected override void beforeUpdate() {
    // Trigger.new = List of up to 200 Case records
    
    // Step 1: Collect all relevant IDs (no processing yet)
    Set<Id> accountIds = new Set<Id>();
    for (Case c : Trigger.new) {
        Case old = (Case) Trigger.oldMap.get(c.Id);
        // Only process records where relevant field changed
        if (c.AccountId != old.AccountId) {
            accountIds.add(c.AccountId);
        }
    }
    
    // Step 2: One SOQL for all IDs
    if (!accountIds.isEmpty()) {
        Map<Id, Account> accountMap = new Map<Id, Account>(
            [SELECT Id, Name FROM Account WHERE Id IN :accountIds]
        );
        
        // Step 3: Process using map lookup (no SOQL in loop)
        for (Case c : Trigger.new) {
            if (accountMap.containsKey(c.AccountId)) {
                c.Description = accountMap.get(c.AccountId).Name;
            }
        }
    }
}
```

---

## Q5: Prevent Recursive Trigger Execution — The Right Way

```apex
// WRONG approach: Static boolean flag
// Problem: One static bool is too coarse-grained
// If update of Contact from Account trigger causes Contact trigger,
// that Contact trigger is blocked even if it should run

// BETTER approach: TriggerHandler.LoopCount (from your project)
// From TriggerHandler.cls
public class LoopCount {
    private Integer max;        // Max allowed executions (default 5)
    private Integer count = 0;
    
    public Boolean increment() {
        count++;
        return count <= max;    // Returns false when exceeded
    }
    
    public void setMax(Integer max) { this.max = max; }
}

// In CaseTriggerHandler:
static {
    TriggerHandler.getLoopCount('CaseTriggerHandler').setMax(1);
    // After 1 execution, the handler won't run again in same transaction
}

// BEST approach: Handler-level bypass
// Your project: static Set<String> bypassedHandlers
// Admin can bypass specific handler: TriggerHandler.bypass('CaseTriggerHandler')
// Useful for data migration where you want to skip specific logic

// Custom Setting bypass (admin toggle):
DIVPBASE__CSR_Automation_Configuration__c.getInstance().DIVPBASE__Triggers__c
// If true → bypass ALL triggers
```

---

## Q6: Trigger Framework — What and Why

```
Without a framework:
  trigger Case on Case (before insert, before update, after insert, after update) {
      if (Trigger.isBefore && Trigger.isInsert) {
          // 100 lines of logic
      }
      if (Trigger.isAfter && Trigger.isUpdate) {
          // 200 lines of logic
      }
  }
  → Unmaintainable, can't test, no recursion control, no bypass

WITH TriggerHandler framework (your project):
  trigger CSR on Case (before insert, before update, after insert, after update) {
      new CaseTriggerHandler().run();  // 3 lines
  }
  
Benefits:
  ✅ run() method routes to correct lifecycle method
  ✅ LoopCount prevents recursion
  ✅ Custom Setting bypass (admin can disable triggers without code change)
  ✅ Testable — CaseTriggerHandler can be instantiated in tests
  ✅ Separation of concerns — handler calls service, not inline logic
  ✅ Consistent pattern across all objects
```

---

## Q7: Handle Insert, Update, Delete, Undelete in One Handler

```apex
// From CaseTriggerHandler.cls
public class CaseTriggerHandler extends TriggerHandler {
    
    protected override void beforeInsert() {
        // Trigger.new available, no IDs yet
        CaseService.setDefaults(Trigger.new);
    }
    
    protected override void beforeUpdate() {
        // Trigger.new + Trigger.oldMap available
        // Change detection: only process changed records
        CaseService.validateChanges(Trigger.new, Trigger.oldMap);
    }
    
    protected override void afterInsert() {
        // Trigger.newMap available (has IDs now)
        CaseService.createFollowUpTasks(Trigger.newMap);
    }
    
    protected override void afterUpdate() {
        // Check what actually changed before processing
        Map<Id, Case> changedCases = new Map<Id, Case>();
        for (Case c : Trigger.new) {
            Case old = (Case) Trigger.oldMap.get(c.Id);
            if (c.Status != old.Status) {  // Only status changes
                changedCases.put(c.Id, c);
            }
        }
        if (!changedCases.isEmpty()) {
            CaseService.processStatusChanges(changedCases, Trigger.oldMap);
        }
    }
    
    protected override void beforeDelete() {
        CaseService.validateDeletion(Trigger.old);
    }
}
```

---

## Q8: `addError()` in Before Triggers — Implications

```apex
// addError() on a record:
c.addError('Cannot close case without resolution');
// → This record is NOT saved
// → OTHER records in Trigger.new ARE saved (partial failure possible)

// addError() on a field:
c.Status.addError('Cannot set to Closed without resolution');
// → Shows error on the specific field in UI

// In bulk operations (Data Loader):
// By default, ALL records fail if ANY record has addError
// Unless you use "partial success" mode

// Using Database.insert(records, false):
// addError still prevents that record
// But in trigger context, addError on one record in Trigger.new
// will cause that specific record to fail while others succeed
// → This IS partial success behavior in triggers

// IMPORTANT:
// addError in AFTER trigger throws an exception and ROLLS BACK the DML
// addError in BEFORE trigger prevents the save gracefully
// → Always use addError in BEFORE triggers for user-facing validation
```

---

## Q9: Update 200 Accounts — How Related Contacts Are Updated

```apex
// WRONG - causes governor limit failure:
trigger Account on Account (after update) {
    for (Account acc : Trigger.new) {
        List<Contact> contacts = [SELECT Id FROM Contact WHERE AccountId = :acc.Id]; // ❌ SOQL in loop
        for (Contact ct : contacts) {
            ct.Description = acc.Name;
        }
        update contacts; // ❌ DML in loop
    }
}

// CORRECT — bulkified:
trigger Account on Account (after update) {
    // 1. Collect account IDs
    Set<Id> accountIds = new Set<Id>();
    for (Account acc : Trigger.new) {
        Account old = (Account) Trigger.oldMap.get(acc.Id);
        if (acc.Name != old.Name) {  // Only if Name changed
            accountIds.add(acc.Id);
        }
    }
    
    // 2. One query for ALL contacts
    if (!accountIds.isEmpty()) {
        List<Contact> toUpdate = new List<Contact>();
        for (Contact ct : [SELECT Id, AccountId FROM Contact WHERE AccountId IN :accountIds]) {
            ct.Description = Trigger.newMap.get(ct.AccountId).Name;
            toUpdate.add(ct);
        }
        
        // 3. One DML for ALL contacts
        if (!toUpdate.isEmpty()) {
            update toUpdate;
        }
    }
}
```

---

## Q10: Partial Success in Trigger DML

```apex
// In trigger's execute context, using Database.update(list, false):
List<Database.SaveResult> results = Database.update(contactsToUpdate, false);

List<Contact> failedContacts = new List<Contact>();
for (Integer i = 0; i < results.size(); i++) {
    if (!results[i].isSuccess()) {
        failedContacts.add(contactsToUpdate[i]);
        for (Database.Error err : results[i].getErrors()) {
            System.debug('Failed for ' + contactsToUpdate[i].Id + ': ' + err.getMessage());
        }
    }
}
// Log failures, alert admin, or publish Platform Event
if (!failedContacts.isEmpty()) {
    EventBus.publish(new IVPLog__e(Message__c = 'Contact update failed: ' + failedContacts.size()));
}
```

---

## Q11: Recalculate Parent Total When Children Change

```apex
// Trigger on child object (Reaction) to update parent (Case)
trigger CaseReactionTrigger on DIVPBASE__Case_Reaction__c 
    (after insert, after update, after delete, after undelete) {
    
    // Collect all affected parent Case IDs
    Set<Id> caseIds = new Set<Id>();
    
    List<DIVPBASE__Case_Reaction__c> records = 
        (Trigger.isDelete ? Trigger.old : Trigger.new);
    
    for (DIVPBASE__Case_Reaction__c reaction : records) {
        caseIds.add(reaction.DIVPBASE__Case__c);
    }
    
    // Handle updates: collect BOTH old and new parent IDs
    if (Trigger.isUpdate) {
        for (DIVPBASE__Case_Reaction__c reaction : Trigger.old) {
            caseIds.add(reaction.DIVPBASE__Case__c);  // Old parent (reparenting case)
        }
    }
    
    // Aggregate query: count per case
    Map<Id, Integer> reactionCountByCaseId = new Map<Id, Integer>();
    for (AggregateResult ar : [
        SELECT DIVPBASE__Case__c caseId, COUNT(Id) cnt
        FROM DIVPBASE__Case_Reaction__c
        WHERE DIVPBASE__Case__c IN :caseIds
        GROUP BY DIVPBASE__Case__c
    ]) {
        reactionCountByCaseId.put(
            (Id) ar.get('caseId'), 
            (Integer) ar.get('cnt')
        );
    }
    
    // Update parent cases
    List<Case> casesToUpdate = new List<Case>();
    for (Id caseId : caseIds) {
        casesToUpdate.add(new Case(
            Id = caseId,
            DIVPBASE__Reaction_Count__c = reactionCountByCaseId.containsKey(caseId) 
                ? reactionCountByCaseId.get(caseId) : 0
        ));
    }
    update casesToUpdate;
}
```

---

## Revision Notes

```
TRIGGER FRAMEWORK KEY POINTS
──────────────────────────────
1 trigger per object → handler class → service layer

BEFORE: modify Trigger.new (auto-saved), addError, validation
AFTER: read-only Trigger.new, need DML for related records

CONTEXT VARIABLE AVAILABILITY
───────────────────────────────
INSERT before: Trigger.new ✅, oldMap ❌
INSERT after:  Trigger.new ✅, newMap ✅ (ID available)
UPDATE:        Trigger.new ✅, Trigger.old ✅, both Maps ✅
DELETE before: Trigger.old ✅, Trigger.oldMap ✅

RECURSION PREVENTION
──────────────────────
static boolean flag (simplistic — not recommended)
TriggerHandler.LoopCount (max 5 — your project pattern)
Handler-level bypass (TriggerHandler.bypass('HandlerName'))
Custom Setting bypass (admin toggle — your project)

BULKIFICATION
──────────────
Step 1: Collect IDs in Set
Step 2: One SOQL with IN :idSet
Step 3: Build Map from query result
Step 4: Process using map.get() (O(1) lookup)
Step 5: Collect DML changes in List
Step 6: One DML for all changes

YOUR PROJECT
────────────
CSR.trigger → new CaseTriggerHandler().run()
TriggerHandler.cls — global virtual, LoopCount, bypass
CaseTriggerHandler.cls — extends TriggerHandler
CaseAutomationTriggerHandler.cls — automation triggers
```
