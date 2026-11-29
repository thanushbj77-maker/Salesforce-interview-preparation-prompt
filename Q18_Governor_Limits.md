# 🎯 Question 18 & 19: What are Governor Limits? What Happens When Exceeded?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"Governor Limits are per-transaction resource caps that Salesforce enforces because it's a multi-tenant platform — if one org's code consumes too many resources, it affects all other tenants on the same infrastructure. The most critical limits are 100 SOQL queries and 150 DML statements per synchronous transaction. When exceeded, Salesforce throws a `LimitException` and the entire transaction rolls back — no partial success. In our project, we handle this by using bulkification patterns, Batch Apex for large volumes, and Queueable chains for complex async operations."*

### 🔊 Detailed Answer (1–2 minutes)
> *"Governor Limits exist because Salesforce is multi-tenant — all customers share the same servers. Without limits, one poorly-written transaction could starve all other customers of resources.*
>
> *The most important limits for developers are: 100 SOQL queries per synchronous transaction, 150 DML statements, 10,000 ms CPU time, and 6 MB heap size. Async transactions (Batch, Queueable, Future) get more relaxed limits — 200 SOQL, 60,000 ms CPU, 12 MB heap.*
>
> *When a limit is exceeded, Salesforce throws a `System.LimitException` — this cannot be caught with a try-catch. The entire transaction rolls back, and an error is returned to the user.*
>
> *To avoid hitting limits, developers must: never put SOQL or DML in loops, use collections to process records in bulk, use Batch Apex for large data volumes, and use `Limits` class methods to monitor usage at runtime.*
>
> *In our project, we have classes like `CSRCaseCopyBatch` that use Batch Apex specifically to stay within limits when copying hundreds of related records. And `CSRCloneAsync` uses Queueable to process a case version creation in a fresh transaction with relaxed async limits."*

---

## 2️⃣ Concept Explanation — Full Limits Reference

### 📋 Governor Limits — Complete Table

| Resource | Synchronous | Asynchronous |
|---------|-------------|-------------|
| **SOQL queries** | 100 | 200 |
| **Records per SOQL query** | 50,000 | 50,000 |
| **DML statements** | 150 | 150 |
| **Records per DML** | 10,000 | 10,000 |
| **CPU time** | 10,000 ms | 60,000 ms |
| **Heap size** | 6 MB | 12 MB |
| **Callouts (HTTP)** | 100 | 100 |
| **Email invocations** | 10 | 10 |
| **Future calls per transaction** | 50 | 0 |
| **Queueable jobs per transaction** | 50 (1 from async) | 1 |
| **Batch execution chunks** | N/A | Unlimited |
| **Platform Events published** | 150 | 150 |
| **Describe calls** | 100 | 100 |
| **SOSL queries** | 20 | 20 |

---

### 📌 What Happens When Limits Are Exceeded?

```
Limit exceeded
      ↓
Salesforce throws: System.LimitException
      ↓
Cannot be caught with try-catch (unlike other exceptions)
      ↓
Entire transaction ROLLS BACK
      ↓
Error returned: "Apex CPU time limit exceeded" or
                "Too many SOQL queries: 101"
                "Too many DML statements: 151"
      ↓
No partial success — all DML in that transaction undone
```

> ⚠️ **`LimitException` is UNCATCHABLE.** A `try-catch (Exception e)` will NOT catch it. The transaction simply fails and rolls back.

---

### 📌 How to Check Limits Programmatically

```apex
// Check current usage vs limit
System.debug('SOQL used: ' + Limits.getQueries() + ' / ' + Limits.getLimitQueries());
System.debug('DML used: ' + Limits.getDmlStatements() + ' / ' + Limits.getLimitDmlStatements());
System.debug('CPU used: ' + Limits.getCpuTime() + ' / ' + Limits.getLimitCpuTime());
System.debug('Heap used: ' + Limits.getHeapSize() + ' / ' + Limits.getLimitHeapSize());

// Check before expensive operation
if (Limits.getQueries() < Limits.getLimitQueries() - 10) {
    // Safe to run more queries
}
```

---

### 📌 Governor Limit Best Practices

| Anti-Pattern | Fix |
|-------------|-----|
| SOQL in loop | Collect IDs, single SOQL outside loop |
| DML in loop | Collect records in list, single DML outside loop |
| Processing 100K+ records in trigger | Use Batch Apex |
| Long-running processing in trigger | Use Queueable Apex |
| HTTP callout in trigger | Use Queueable with `Database.AllowsCallouts` |
| Processing large SOQL results in memory | Use SOQL for-loop or Batch Apex |

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. `CSRCaseCopyBatch` — Solving DML/SOQL Limits with Batch Apex

```apex
public with sharing class CSRCaseCopyBatch 
    implements Database.Batchable<CSRCopyCaseParameterWrapper>, Database.Stateful {
    
    // Each copy creates 50+ related records (Patient, Reactions, Products, etc.)
    // A single copy = ~150+ DML operations in a typical Case Safety Report
    // Doing 5 copies at once = 750 DML operations = GOVERNOR LIMIT VIOLATION
    // Solution: Batch each copy in its own execute() call with fresh limits

    public void execute(Database.BatchableContext bc, List<Object> scope) {
        // Each chunk = 1 case copy in its own mini-transaction
        // Fresh governor limits per execute() call
        CSRCopyCaseService copyCaseService = new CSRCopyCaseService();
        CSRResult result = copyCaseService.copyCase((CSRCopyCaseParameterWrapper)scope[0]);
        listOfCaseCopyResult.add(result);
    }
}
```

**Why Batch solves limits:**
- Each `execute()` call is a fresh transaction with 150 DML, 200 SOQL
- `Database.Stateful` preserves the `listOfCaseCopyResult` between chunks

### B. `CSRCloneAsync` — Solving Callout-after-DML with Queueable

```apex
public with sharing class CSRCloneAsync extends CSROrchestrationBase 
    implements Queueable {
    
    public void execute(QueueableContext context) {
        // Fresh async transaction:
        // 200 SOQL, 60,000 ms CPU, 12 MB heap
        // Can chain to next Queueable if more work needed
        
        if (ccw.multiStage) {
            executeMultiStage(context, ...);
            // Chains to next Queueable: CSRCreateAssessmentAsync
        } else {
            executeSingleStage(context, ...);
        }
    }
}
```

### C. `TriggerHandler` — Recursion Prevention to Avoid Limit Waste

```apex
// LoopCount inner class prevents trigger recursion
private class LoopCount {
    private Integer max = 5;  // Max 5 trigger executions
    private Integer count = 0;
    
    public Boolean increment() {
        this.count++;
        return this.exceeded();  // Returns true if max exceeded
    }
}

// In run():
addToLoopCount();  // Increments counter
// If counter exceeds max → TriggerHandlerException thrown
// Prevents infinite loops that would exhaust all 100 SOQL limit
```

### D. `CaseTriggerHandler` — SOQL Outside Loops

```apex
protected override void beforeInsert() {
    List<Case> newCases = (List<Case>) Trigger.new;
    
    // ✅ CORRECT: Collect all IDs first
    Set<Id> caseCategories = new Set<Id>();
    for (Case c : newCases) {
        if (c.DIVPBASE__Category__c != null) {
            caseCategories.add(c.DIVPBASE__Category__c);
        }
    }
    
    // ✅ CORRECT: Single SOQL for ALL categories
    if (!caseCategories.isEmpty()) {
        // 1 SOQL even if 100 cases inserted simultaneously
        List<DIVPBASE__Ref_Case_Category__c> cats = ...;
    }
}
```

---

## 4️⃣ Real-Time Business Scenario

### Bulk Case Import — Hitting Limits Without Bulkification

**Scenario:** Pharma company migrates 500 historical cases via Data Loader.

**Without bulkification:**
```
500 cases inserted
  → Trigger fires with 200 cases (200 per batch)
  → For each case, SOQL to get Category details:
    200 cases × 1 SOQL = 200 SOQL queries
    GOVERNOR LIMIT: 100 SOQL per transaction
    RESULT: Transaction fails at case #100! → LimitException → ALL 200 cases rollback
```

**With bulkification:**
```
500 cases inserted in batches of 200
  → Trigger fires with 200 cases
  → Collect all 200 category IDs: 1 Set<Id>
  → 1 SOQL query for all 200 categories
  → Process all in memory
  → 1 DML for all updates
  RESULT: 2 SOQL, 1 DML for 200 cases → Well within limits ✅
```

---

## 5️⃣ Technical Deep Dive

### SOQL vs CPU — Hidden Limit

```apex
// CPU time includes:
// - Every line of Apex code
// - SOQL execution
// - DML execution
// - JSON serialization
// - Loops over large collections

// CPU trap — huge loop
for (Integer i = 0; i < 1000000; i++) {  // 1 million iterations
    doSomething();  // CPU limit exceeded before completion
}
```

### Heap Size Limit

```apex
// 6 MB heap for synchronous
// Large List/Map in memory can hit this
List<Case> allCases = [SELECT * FROM Case]; // 50,000 records with all fields = heap overflow
// Use specific fields: SELECT Id, CaseNumber, Status FROM Case
```

### Async Limits — Why Queueable is Preferred for Heavy Work

| Metric | Sync | Queueable | Batch |
|--------|------|-----------|-------|
| SOQL | 100 | 200 | 200 |
| DML | 150 | 150 | 150 |
| CPU ms | 10,000 | 60,000 | 60,000 |
| Heap MB | 6 | 12 | 12 |

---

## 6️⃣ Code Example — Limit-Safe Bulkified Trigger

```apex
// ❌ BAD — SOQL in loop (governor violation for >100 records)
trigger CaseTriggerBad on Case (after insert) {
    for (Case c : Trigger.new) {
        List<Contact> related = [SELECT Id FROM Contact 
                                  WHERE AccountId = :c.AccountId]; // ← SOQL IN LOOP!
    }
}

// ✅ GOOD — Bulkified, single SOQL, single DML
trigger CaseTriggerGood on Case (after insert) {
    new CaseTriggerHandler().run();
}

public with sharing class CaseTriggerHandler extends TriggerHandler {
    
    protected override void afterInsert() {
        List<Case> newCases = (List<Case>) Trigger.new;
        
        // Step 1: Collect all AccountIds (no SOQL)
        Set<Id> accountIds = new Set<Id>();
        for (Case c : newCases) {
            if (c.AccountId != null) {
                accountIds.add(c.AccountId);
            }
        }
        
        if (!accountIds.isEmpty()) {
            // Step 2: 1 SOQL for ALL AccountIds
            Map<Id, List<Contact>> contactsByAccount = new Map<Id, List<Contact>>();
            for (Contact con : [SELECT Id, AccountId FROM Contact WHERE AccountId IN :accountIds]) {
                if (!contactsByAccount.containsKey(con.AccountId)) {
                    contactsByAccount.put(con.AccountId, new List<Contact>());
                }
                contactsByAccount.get(con.AccountId).add(con);
            }
            
            // Step 3: Process in memory (no more SOQL)
            List<Task> tasksToCreate = new List<Task>();
            for (Case c : newCases) {
                List<Contact> contacts = contactsByAccount.get(c.AccountId);
                if (contacts != null) {
                    tasksToCreate.add(new Task(
                        WhatId = c.Id,
                        WhoId = contacts[0].Id,
                        Subject = 'Follow up on new case'
                    ));
                }
            }
            
            // Step 4: 1 DML for all tasks
            if (!tasksToCreate.isEmpty()) {
                insert tasksToCreate;
            }
        }
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **What is a Governor Limit?** | Per-transaction resource cap in Salesforce's multi-tenant platform |
| 2 | **Why do Governor Limits exist?** | Multi-tenancy — prevents one org from consuming all shared resources |
| 3 | **Can you catch `LimitException`?** | No — it's uncatchable. The transaction fails and rolls back entirely |
| 4 | **What is the SOQL limit?** | 100 synchronous, 200 asynchronous per transaction |
| 5 | **What is the DML limit?** | 150 statements per transaction (both sync and async) |
| 6 | **How do you check limits at runtime?** | `Limits.getQueries()`, `Limits.getDmlStatements()`, `Limits.getCpuTime()` |
| 7 | **How do you avoid SOQL limits?** | Never put SOQL in loops; use collections and query outside loops |
| 8 | **What is `Database.Batchable` for?** | Processing large volumes in separate transactions to stay within limits |
| 9 | **What happens to DML when LimitException occurs?** | Complete rollback — all DML in that transaction is undone |
| 10 | **What is the heap size limit?** | 6 MB synchronous, 12 MB asynchronous |
| 11 | **Can you have SOQL in a Selector class loop?** | No — the Selector should collect IDs and run one query outside any loop |
| 12 | **How many records can a SOQL query return?** | 50,000 per query in Apex (1,000 in Visualforce without pagination) |
| 13 | **What is `Database.QueryLocator`?** | Used in Batch Apex start() to process up to 50 million records |
| 14 | **What is the future method limit?** | 50 `@future` calls per synchronous transaction; 0 from async context |
| 15 | **Can Batch Apex exceed governor limits?** | No — each execute() chunk has fresh limits, but they're still enforced per chunk |

---

## 9️⃣ Project-Based Interview Explanation

> *"Governor limits are something we actively design around. When a user copies a Case Safety Report, the copy involves Patient, Reactions, Products, Drug Dosage, Lab Tests, Assessments, and many more objects — easily 500+ DML statements for a complex case. A single Apex transaction can't handle this.*
>
> *So we use `CSRCaseCopyBatch` — when multiple copies are requested, each copy is processed in its own Batch `execute()` chunk, getting fresh DML and SOQL limits per chunk. `Database.Stateful` lets us accumulate results across chunks to send a final success notification.*
>
> *For case version creation (cloning), we use `CSRCloneAsync` Queueable — this gives us 200 SOQL, 60,000 ms CPU, and 12 MB heap instead of the synchronous limits. For multi-stage large cases, we chain multiple Queueables.*
>
> *The `TriggerHandler` base class also has a `LoopCount` mechanism to prevent trigger recursion — this is essential because Workflow field updates can re-fire triggers, potentially hitting SOQL limits on every recursive execution."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║          GOVERNOR LIMITS — REVISION NOTES                ║
╚══════════════════════════════════════════════════════════╝

KEY LIMITS (must memorize)
───────────────────────────
              SYNC    ASYNC
SOQL:         100     200
DML:          150     150
CPU ms:    10,000  60,000
Heap MB:        6      12
Callouts:     100     100
Future:        50       0
Queueable:     50       1

WHAT HAPPENS WHEN EXCEEDED
───────────────────────────
System.LimitException thrown
UNCATCHABLE — cannot use try-catch
Entire transaction rolls back
Error message shown to user

AVOIDING LIMITS
───────────────
• No SOQL/DML in loops (most common violation)
• Collect in Set/Map/List → query/DML once
• Batch Apex for large volumes
• Queueable for complex async
• @future for simple one-off async

RUNTIME LIMIT CHECK
─────────────────────
Limits.getQueries()          // SOQL used
Limits.getLimitQueries()     // SOQL max
Limits.getDmlStatements()    // DML used
Limits.getCpuTime()          // CPU ms used
Limits.getHeapSize()         // Heap bytes used

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• CSRCaseCopyBatch.cls — Batch for 500+ DML case copies
• CSRCloneAsync.cls — Queueable for async case versioning (60k CPU)
• MedicalReviewExportPdfFuture — @future for PDF generation
• TriggerHandler.LoopCount — prevents recursion (max 5)
• CaseTriggerHandler — all SOQL collected before loop, 1 SOQL per bulk op
• SimpleQuery.execute() — centralized SOQL (never in loops)
```

---

*📌 Next: [Q20 — What is a Trigger? When would you use it?](./Q20_Apex_Triggers.md)*
