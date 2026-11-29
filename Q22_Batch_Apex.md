# 🎯 Question 22: What is a Batch Apex?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"Batch Apex is used to process large volumes of records that exceed governor limits. It implements the `Database.Batchable` interface with three methods: `start()` returns the scope of records to process, `execute()` processes each batch chunk (default 200 records) in its own transaction with fresh limits, and `finish()` runs after all chunks complete for notifications or cleanup. In our project, `CSRCaseCopyBatch` uses Batch Apex to copy case safety reports — each copy creates 500+ related records which would exceed limits in a single transaction."*

---

## 2️⃣ Concept Explanation

### Three Methods of Batch Apex

```apex
global class MyBatch implements Database.Batchable<SObject> {

    // 1. START — defines scope of work
    global Database.QueryLocator start(Database.BatchableContext bc) {
        return Database.getQueryLocator([SELECT Id, Status FROM Case]);
        // Can process up to 50 MILLION records with QueryLocator
    }

    // 2. EXECUTE — processes each chunk (default 200 records)
    global void execute(Database.BatchableContext bc, List<Case> scope) {
        // Fresh governor limits per execute() call:
        // 200 SOQL, 150 DML, 60,000 ms CPU, 12 MB heap
        for (Case c : scope) {
            c.Status = 'Processed';
        }
        update scope;
    }

    // 3. FINISH — after all chunks complete
    global void finish(Database.BatchableContext bc) {
        // Send email notification
        // Chain another batch
    }
}

// Execute batch:
Database.executeBatch(new MyBatch(), 200);  // 200 = batch size
```

### Key Interfaces

| Interface | Purpose |
|-----------|---------|
| `Database.Batchable<SObject>` | Standard batch with SOQL start |
| `Database.Batchable<Iterable>` | Batch over custom list (not SOQL) |
| `Database.Stateful` | Preserves instance variables between execute() chunks |
| `Database.AllowsCallouts` | Allows HTTP callouts in execute() |

### `Database.Stateful` — Important!

```apex
// Without Stateful: instance variables RESET between execute() chunks
// With Stateful: instance variables PERSIST across all chunks
global class CountingBatch implements Database.Batchable<SObject>, Database.Stateful {
    global Integer processedCount = 0;  // Persists because of Stateful
    
    global void execute(Database.BatchableContext bc, List<Case> scope) {
        processedCount += scope.size();  // Accumulates across chunks
    }
    
    global void finish(Database.BatchableContext bc) {
        System.debug('Total processed: ' + processedCount);  // Correct total
    }
}
```

---

## 3️⃣ Project Implementation

### `CSRCaseCopyBatch` — Your Real Batch

```apex
public with sharing class CSRCaseCopyBatch 
    implements Database.Batchable<CSRCopyCaseParameterWrapper>, Database.Stateful {
    
    private List<CSRCopyCaseParameterWrapper> listOfCaseCopyReq;
    private List<CSRResult> listOfCaseCopyResult = new List<CSRResult>();  // Stateful ✅
    
    public Iterable<CSRCopyCaseParameterWrapper> start(Database.BatchableContext bc) {
        return listOfCaseCopyReq;  // Custom iterable, not SOQL
    }
    
    public void execute(Database.BatchableContext bc, List<Object> scope) {
        // Each execute() = 1 case copy in fresh transaction
        // Case copy creates: Patient, Reactions, Products, Drug Dosage, Lab Tests...
        // = 500+ DML operations — only possible in fresh async transaction
        CSRCopyCaseService copyCaseService = new CSRCopyCaseService();
        CSRResult result = copyCaseService.copyCase((CSRCopyCaseParameterWrapper)scope[0]);
        listOfCaseCopyResult.add(result);  // Stateful accumulation ✅
    }
    
    public void finish(Database.BatchableContext bc) {
        // Send notification to user with all copy results
        // Uses listOfCaseCopyResult accumulated across all execute() calls
    }
}
```

**Other Batch classes in project:**
- `DraftReportRequestBatch` — batch process report generation requests
- `RecalculateDVCSeverityBatch` — recalculate DVC severity for large datasets
- `StudyAndProductGroupCreatorBatch` — bulk study/product group creation
- `ScheduledGenerationCleanupBatch` — cleanup scheduled generation records

---

## 4️⃣ Key Points

| Feature | Detail |
|---------|--------|
| Max records (QueryLocator) | 50 million |
| Max records (Iterable) | 50,000 |
| Default batch size | 200 |
| Max batch size | 2,000 |
| Recommended batch size | 200 (default) |
| Concurrent batch jobs | 5 (queued/active) |
| Run from trigger? | ❌ No (use Queueable instead) |

---

## 5️⃣ Revision Notes

```
BATCH APEX
───────────
start()   → Database.QueryLocator (50M) OR Iterable (50K)
execute() → processes each chunk; fresh limits per chunk
finish()  → after all chunks; cleanup/notify

Database.Stateful → preserves instance vars across chunks
Database.AllowsCallouts → allows HTTP in execute()

Governor Limits per execute():
  SOQL: 200 | DML: 150 | CPU: 60,000ms | Heap: 12MB

Execute: Database.executeBatch(new MyBatch(), 200);

YOUR PROJECT
────────────
• CSRCaseCopyBatch: Batchable + Stateful, copies case hierarchy
• DraftReportRequestBatch: report generation
• RecalculateDVCSeverityBatch: large dataset recalculation
```
