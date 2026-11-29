# 🎯 Question 38: How Do You Optimize Performance in Salesforce?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"Salesforce performance optimization covers SOQL optimization, DML reduction, async processing, caching, and UI rendering. For SOQL: use selective filters on indexed fields, avoid SOQL in loops, use relationship queries instead of nested SOQL. For DML: batch similar DML into collections, use `Database.SavePoint` for rollbacks without extra queries. For large volumes: use Batch Apex instead of single transactions. For UI: use cacheable Apex methods, wire adapters, and lazy loading. In our project, `SimpleQuery` centralizes SOQL execution, Queueable chains handle heavy processing, and `BasePollingManager` uses `@AuraEnabled(cacheable=true)` for read-heavy UI queries."*

---

## 2️⃣ Performance Optimization Areas

### 1. SOQL Optimization

```apex
// ❌ BAD: SOQL in loop
for (Case c : cases) {
    List<Contact> contacts = [SELECT Id FROM Contact WHERE AccountId = :c.AccountId]; // ❌
}

// ✅ GOOD: One SOQL, then map lookup
Set<Id> accountIds = new Set<Id>();
for (Case c : cases) {
    accountIds.add(c.AccountId);
}
Map<Id, List<Contact>> contactsByAccount = new Map<Id, List<Contact>>();
for (Contact ct : [SELECT Id, AccountId FROM Contact WHERE AccountId IN :accountIds]) {
    if (!contactsByAccount.containsKey(ct.AccountId)) {
        contactsByAccount.put(ct.AccountId, new List<Contact>());
    }
    contactsByAccount.get(ct.AccountId).add(ct);
}

// ✅ SELECTIVE QUERIES — use indexed fields in WHERE
// Good: WHERE Id =, WHERE Name =, WHERE External_Id__c =
// Bad: WHERE Description LIKE '%term%' (not selective)
```

### 2. DML Optimization

```apex
// ❌ BAD: DML in loop
for (Case c : cases) {
    c.Status = 'Processed';
    update c;  // ❌ One DML per record — hits 150 DML limit fast
}

// ✅ GOOD: Collect then DML once
List<Case> toUpdate = new List<Case>();
for (Case c : cases) {
    c.Status = 'Processed';
    toUpdate.add(c);
}
update toUpdate;  // ✅ One DML for all records
```

### 3. Caching — `@AuraEnabled(cacheable=true)`

```apex
// BasePollingManager.cls
@AuraEnabled(cacheable=true)  // Browser + Salesforce CDN cache
public static SObject getSobjectRecord(Id recordId) {
    return SimpleQuery.execute('Case', 'Id,Status', 'Id = \'' + recordId + '\'', null, 1, false)[0];
}

// cacheable=true: 
// - Response cached in browser
// - Can use @wire in LWC
// - 15-minute cache duration
// - Cannot perform DML
```

### 4. Async for Heavy Processing

```apex
// Don't block the UI transaction with heavy work
// ❌ BAD: 500-record DML in synchronous trigger
// ✅ GOOD: Queue to Queueable/Batch
public static void processLargeCSR(Id caseId) {
    System.enqueueJob(new CSRCloneAsync(caseId));  // Returns immediately
    // User doesn't wait; LWC polls for completion via Job_Event__e
}
```

---

## 3️⃣ Project Implementation

### `SimpleQuery.cls` — Query Optimization

```apex
// All queries go through SimpleQuery — centralized, optimized
public static List<SObject> execute(
    String objectApiName, String fields, String whereClause,
    String orderBy, Integer limitRecords, Boolean withoutSharing
) {
    // Benefits:
    // 1. Dynamic field list — only fetch needed fields
    // 2. Sharing enforcement at one place
    // 3. Query logging for performance monitoring
    // 4. Data masking for sensitive fields
}
```

### `CSRCaseCopyBatch` — Batch for Large Volume

```apex
// Copying 1 CSR = 500+ DML operations
// Without batch: hits 150 DML limit
// With batch: each execute() = fresh limits
implements Database.Batchable<CSRCopyCaseParameterWrapper>, Database.Stateful {
    public void execute(...) {
        // Fresh 150 DML per execute() chunk
        // Stateful to track results across chunks
    }
}
```

### Polling Pattern — Non-Blocking UI

```javascript
// casePollingManager.js — polls instead of blocking
connectedCallback() {
    this.startPolling();
}

startPolling() {
    this.pollingTimer = setTimeout(() => {
        this.checkForChanges();  // Calls cacheable Apex
        this.startPolling();     // Reschedule
    }, this.pollingInterval);
}
// When change detected → publish to LMS → UI refreshes
```

---

## 4️⃣ Performance Checklist

| Area | Best Practice |
|------|---------------|
| SOQL | Indexed WHERE clause, relationship queries, no SOQL in loops |
| DML | Collect in list, single DML call, Database.SavePoint for rollback |
| Async | Batch for 1000+, Queueable for complex chains |
| Caching | cacheable=true for read Apex, Custom Settings (no SOQL) |
| LWC | @wire over imperative, getRecord, avoid redundant renders |
| Sharing | with sharing by default (smaller result sets) |
| Limits | Limits.getQueries(), Limits.getDMLRows() for debugging |

---

## 5️⃣ Revision Notes

```
PERFORMANCE OPTIMIZATION
─────────────────────────
1. NO SOQL IN LOOPS — collect IDs, one SOQL, use Map
2. NO DML IN LOOPS — collect records, single DML
3. SELECTIVE QUERIES — indexed fields in WHERE
4. ASYNC for large volumes — Batch, Queueable
5. cacheable=true — browser cache, wire-compatible
6. Custom Settings — getInstance() = no SOQL cost
7. LIMIT in SOQL — always use limit when fetching records

TOOLS TO DEBUG PERFORMANCE
───────────────────────────
Developer Console → Log Inspector → Execution Log
Setup → Apex Jobs → check batch execution time
Setup → Debug Logs → capture governor limit usage
Limits class: Limits.getQueries(), Limits.getDMLRows()

YOUR PROJECT
────────────
• SimpleQuery.cls — centralized SOQL, fetch only needed fields
• CSRCaseCopyBatch — batch for 500+ DML operations
• BasePollingManager.getSobjectRecord() — cacheable=true
• CSRCloneAsync/CSRCreateAsync — Queueable chains
• BusinessUnitService.cls — Database.setSavepoint() for rollback
• TriggerHandler.LoopCount — prevents recursive trigger loops (perf)
```
