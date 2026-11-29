# 🎯 Question 14: What is Apex? Why is it Used?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"Apex is Salesforce's proprietary, strongly-typed, object-oriented programming language that runs on Salesforce's servers. It's used when declarative tools like Flow or Validation Rules can't handle complex business logic. Apex lets you write triggers, batch jobs, Queueable async classes, REST services, and scheduled jobs. In our project, Apex is the backbone — we have over 1,200 Apex classes handling everything from case creation and cloning to MedDRA medical coding integration and regulatory report generation."*

### 🔊 Detailed Answer (1–2 minutes)
> *"Apex is similar to Java in syntax — it has classes, interfaces, enums, generics (collections), exception handling, and SOQL embedded inline. The key difference from Java is that Apex runs inside Salesforce's multi-tenant environment, so it's subject to Governor Limits.*
>
> *Apex is used when you need: complex business logic that Flow can't handle, database operations in a specific order, before/after trigger logic, async processing, callouts to external systems, REST API endpoints, or scheduled jobs.*
>
> *Apex follows an execution model where everything runs in a transaction — if any DML fails, the entire transaction rolls back. This gives you ACID-like behavior.*
>
> *In our pharmacovigilance project, our Apex follows an enterprise architecture: `CSRService` orchestrates the entire case lifecycle, `CSRCaseCopyBatch` handles bulk case copying using Batch Apex, `CSRCloneAsync` uses Queueable for async case version creation, and `MedicalReviewExportPdfFuture` uses a `@future` method for async PDF generation. The variety of Apex types in our project is a great example of choosing the right async tool for the right job."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 What is Apex?

- **Strongly typed** — variable types are declared (not like JavaScript)
- **Object-oriented** — classes, interfaces, inheritance, polymorphism
- **Runs on Salesforce servers** — not in the browser
- **Tightly integrated** — SOQL/DML are native (not drivers/adapters)
- **Governor Limits enforced** — multi-tenant resource protection
- **Automatic rollback** — unhandled exceptions rollback all DML

---

### 📌 Types of Apex

| Type | Purpose | Keyword |
|------|---------|---------|
| **Regular Apex Class** | Business logic, services, utilities | `public class` |
| **Apex Trigger** | Fires on DML events | `trigger X on Object` |
| **Batch Apex** | Process large volumes async | `implements Database.Batchable` |
| **Queueable Apex** | Async, chainable processing | `implements Queueable` |
| **Future Method** | Async method (no chaining) | `@future` |
| **Schedulable Apex** | Runs on a schedule | `implements Schedulable` |
| **REST Service** | Custom HTTP endpoint | `@RestResource` |
| **Anonymous Apex** | One-off execution (dev/admin) | (via Execute Anonymous) |
| **Test Class** | Unit testing | `@isTest` |

---

### 📌 Apex vs Java — Key Differences

| Feature | Apex | Java |
|---------|------|------|
| Runs in | Salesforce cloud | JVM (anywhere) |
| DB access | Inline SOQL (`[SELECT...]`) | JDBC drivers |
| Governor Limits | Yes | No |
| Packages | Namespaces | Maven/Gradle |
| Primitives | Integer, Decimal, Date, Boolean, String, Id, Blob | int, double, etc. |
| Collections | List, Set, Map | ArrayList, HashSet, HashMap |
| Null safety | Null pointer = exception | Null pointer = exception |
| Concurrency | Single-threaded per transaction | Multi-threaded |

---

### 📌 Apex Governor Limits (Critical)

| Limit | Sync | Async |
|-------|------|-------|
| SOQL queries | 100 | 200 |
| DML statements | 150 | 150 |
| CPU time | 10,000 ms | 60,000 ms |
| Heap size | 6 MB | 12 MB |
| Callouts | 100 | 100 |
| Email invocations | 10 | 10 |
| Future calls | 50 | 0 |
| Queueable jobs | 50 | 1 |

---

### 📌 Apex Security Considerations

- Use `with sharing` by default (enforces record-level security)
- Check FLS with `Security.stripInaccessible()` or `Schema.DescribeFieldResult`
- Use `Database.query(String)` carefully — potential SOQL injection
- Use `String.escapeSingleQuotes()` on user input in dynamic SOQL
- Avoid `@future` for callouts after DML — use Queueable instead

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. `CSRService` — Main Service Class

**File:** `force-app/main/default/classes/CSRService.cls` (1,760 lines!)

```apex
public with sharing class CSRService extends CSROrchestrationBase {

    // Operation enum — defines what this service can do
    public enum OperationEnum {
        CSRCREATE, CSRMERGE, CSRCLONE, CSROWNERCHANGE, CSRPURGE, CSRCOPY
    }
    public enum MergeType { MERGETOORIGINALCASE, MERGETOCLONECASE }

    // Multiple constructors for different contexts
    public CSRService(String transactionId, ApiHeaderDto headerDto) { ... }
    public CSRService(String transactionId, ApiHeaderDto headerDto, MergeParseDTO mergeDTO) { ... }

    // Core business operations:
    public void changeCSROwner(CSRHierarchyResult csrHrResult) { ... }
    public void createCSRAsync(CSRHierarchyResult csrHrResult) { ... }
    public CSRResult createCSRVersionSync(CSRHierarchyResult ccw) { ... }
    public void createCSRVersionASync(CSRHierarchyResult ccw) { ... }
    public void cloneCSRMultiStageVersionAsync(CSRHierarchyResult ccw) { ... }
    public CSRResult mergeCSRFollowupSync(String intakeCanonicalJSON) { ... }
    public void mergeCSRFollowupAsync(String intakeCanonicalJSON) { ... }

    // Static utilities
    public static LogicalObject parseJSON(String intakeCanonicalJSON) { ... }
    public static UnitOfWork prepareSObjects(LogicalObject logicalObject, OperationEnum operation) { ... }
    public static Map<String, Result> commitWork(UnitOfWork uow) { ... }
    
    // @future method for specific async needs
    @future
    public static void performAsyncOperation(...) { ... }
}
```

**Key architectural decisions in `CSRService`:**
1. **Extends `CSROrchestrationBase`** — shared orchestration behavior via inheritance
2. **Enum for operations** — `CSRCREATE`, `CSRMERGE`, `CSRCLONE` — type-safe operation routing
3. **Sync + Async variants** — `createCSRVersionSync` vs `createCSRVersionASync` — same operation, different execution contexts
4. **Static utility methods** — `parseJSON`, `prepareSObjects`, `commitWork` — reusable across sync/async paths

### B. `CSRCaseCopyBatch` — Batch Apex

**File:** `force-app/main/default/classes/CSRCaseCopyBatch.cls`

```apex
public with sharing class CSRCaseCopyBatch 
    implements Database.Batchable<CSRCopyCaseParameterWrapper>, Database.Stateful {

    private List<CSRCopyCaseParameterWrapper> listOfCaseCopyReq;
    private List<CSRResult> listOfCaseCopyResult;  // Database.Stateful preserves this

    // start() — defines the scope of work
    public Iterable<CSRCopyCaseParameterWrapper> start(Database.BatchableContext bc) {
        return listOfCaseCopyReq;  // Returns list to process
    }

    // execute() — called once per batch chunk
    public void execute(Database.BatchableContext bc, List<Object> scope) {
        CSRCopyCaseService copyCaseService = new CSRCopyCaseService();
        CSRResult result = copyCaseService.copyCase((CSRCopyCaseParameterWrapper)scope[0]);
        listOfCaseCopyResult.add(result);
    }

    // finish() — called once after all chunks complete
    public void finish(Database.BatchableContext bc) {
        // Send notification to user with results
    }
}
```

### C. `CSRCloneAsync` — Queueable Apex

**File:** `force-app/main/default/classes/CSRCloneAsync.cls`

```apex
public with sharing class CSRCloneAsync extends CSROrchestrationBase 
    implements Queueable {
    
    private CSRHierarchyResult ccw;

    public void execute(QueueableContext context) {
        if (ccw.multiStage) {
            executeMultiStage(context, ...);  // Chains to next Queueable
        } else {
            executeSingleStage(context, ...);
        }
    }
}
```

### D. `MedicalReviewExportPdfFuture` — Future Method

**File:** `force-app/main/default/classes/MedicalReviewExportPdfFuture.cls`

```apex
public class MedicalReviewExportPdfFuture {
    @future  // ← Runs in separate async context
    public static void generate(String requestId, String caseNumber,
                                 String caseIdValue, String requesterIdValue) {
        Medical_Review_Export_Event__e exportEvent = new Medical_Review_Export_Event__e(
            Request_Id__c = requestId,
            Case_Number__c = caseNumber,
            Case_Id__c = caseIdValue,
            Requester_Id__c = requesterIdValue
        );
        MedicalReviewExportPdfService.generateAndDeliver(exportEvent);
    }
}
```

**Why `@future` here?**
- The PDF generation needs to run after the current transaction completes
- It triggers a Platform Event asynchronously
- `@future` is simpler than Queueable when no chaining is needed

---

## 4️⃣ Real-Time Business Scenario

### Case Safety Report Lifecycle in Apex

```
User clicks "Create New Version"
       ↓
CaseTriggerHandler.afterUpdate()
       ↓
CSRService.createCSRVersionASync()
       ↓
System.enqueueJob(new CSRCloneAsync(params))
       ↓
CSRCloneAsync.execute() — in new transaction
       ↓
performCoreClone() → creates 50+ child records
       ↓
Chain next Queueable: CSRCreateAssessmentAsync
       ↓
Chain next Queueable: CSRListednessLocalAsync
       ↓
Finish: publishJobLogEvent() via Platform Events
       ↓
LWC receives Platform Event → shows success notification
```

This shows the full power of Apex — trigger, service, Queueable chain, Platform Events, and LWC all working together.

---

## 5️⃣ Technical Deep Dive

### When to Use Which Apex Type

| Requirement | Use |
|------------|-----|
| Validation logic, complex calculations | Regular Apex class |
| Before/After record DML | Trigger + Handler class |
| Process 1M+ records | Batch Apex |
| Async processing with chaining | Queueable Apex |
| Single async operation (no chain, no callout in trigger) | @future |
| Making callout after DML | Queueable with `Database.AllowsCallouts` |
| Run at scheduled time | Schedulable |
| Custom HTTP endpoint | @RestResource |

### SOQL in Apex — Inline vs Dynamic

```apex
// Inline SOQL — compile-time checked, type-safe, no injection risk
List<Case> cases = [SELECT Id, Status FROM Case WHERE Id IN :caseIds];

// Dynamic SOQL — runtime only, injection risk
String query = 'SELECT Id FROM Case WHERE Status = \'' + String.escapeSingleQuotes(status) + '\'';
List<Case> cases = Database.query(query);  // Must escape user input!
```

---

## 6️⃣ Code Example — Production-Ready Apex Service

```apex
public with sharing class CaseService {
    
    private static final String STATUS_OPEN = 'Open';
    private static final String STATUS_CLOSED = 'Closed';

    // Bulkified — handles lists, not single records
    public static void processStatusChange(
        Map<Id, Case> newMap, Map<Id, Case> oldMap
    ) {
        Set<Id> closedCaseIds = new Set<Id>();
        
        for (Id caseId : newMap.keySet()) {
            Case newCase = newMap.get(caseId);
            Case oldCase = oldMap.get(caseId);
            
            if (newCase.Status == STATUS_CLOSED && oldCase.Status != STATUS_CLOSED) {
                closedCaseIds.add(caseId);
            }
        }
        
        if (!closedCaseIds.isEmpty()) {
            closeTasks(closedCaseIds);  // ← All logic in separate method
        }
    }

    // Single SOQL query for all cases ✅
    @TestVisible
    private static void closeTasks(Set<Id> caseIds) {
        List<Task> tasks = [
            SELECT Id, Status 
            FROM Task 
            WHERE WhatId IN :caseIds 
            AND Status != 'Completed'
        ];
        
        for (Task t : tasks) {
            t.Status = 'Completed';
        }
        
        if (!tasks.isEmpty()) {
            update tasks;  // Single DML ✅
        }
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **What is Apex?** | Strongly-typed OOP language on Salesforce servers; Java-like; subject to Governor Limits |
| 2 | **What Governor Limits apply to Apex?** | SOQL 100, DML 150, CPU 10,000ms, Heap 6MB per synchronous transaction |
| 3 | **What is SOQL injection?** | Injecting malicious SOQL via dynamic queries; prevent with `String.escapeSingleQuotes()` |
| 4 | **What is `Database.Batchable`?** | Interface for Batch Apex — processes large data in chunks |
| 5 | **What is `Queueable`?** | Interface for async processing — can chain, can make callouts |
| 6 | **When use `@future` vs `Queueable`?** | `@future` for simple one-off async; Queueable when you need chaining, state, or Iterable params |
| 7 | **What is `with sharing`?** | Class keyword that enforces the user's record-level sharing rules |
| 8 | **What is `Database.Stateful`?** | Batch interface that preserves instance variable state between execute() chunks |
| 9 | **What is anonymous Apex?** | One-off code execution via Developer Console or VS Code; not saved as metadata |
| 10 | **What is a test class in Apex?** | A class annotated with `@isTest` for unit testing; must achieve 75% org coverage |

---

## 9️⃣ Project-Based Interview Explanation

> *"Apex is the core of our application. We have over 1,200 Apex classes organized in a strict enterprise pattern. `CSRService` is our main service class — 1,760 lines — handling case creation, cloning, merging, owner changes, and version management. It extends `CSROrchestrationBase` and uses an enum `OperationEnum` to route different operations.*
>
> *We use all types of Apex: `CSRCaseCopyBatch` for bulk case copying (implements Batchable with Stateful for accumulating results), `CSRCloneAsync` Queueable for chained async case version creation, `MedicalReviewExportPdfFuture` using `@future` for one-off PDF generation, and `CSRPurgeVersionSchedulable` for scheduled nightly cleanup.*
>
> *What I'm most proud of is the Queueable chaining pattern — when creating a new case version, we chain: CSRCloneAsync → CSRCreateAssessmentAsync → CSRListednessLocalAsync — each Queueable doing its part and passing the result to the next, all within governor limits."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║              APEX — REVISION NOTES                       ║
╚══════════════════════════════════════════════════════════╝

WHAT IS APEX
─────────────
• Salesforce's Java-like server-side language
• Strongly typed, OOP (classes, interfaces, inheritance)
• Runs in Salesforce multi-tenant cloud
• SOQL/DML inline — no DB drivers needed
• Transaction-based — rollback on unhandled exceptions

TYPES OF APEX
─────────────
Trigger    → before/after DML events
Class      → business logic, services, utilities
Batch      → Database.Batchable — large volume async
Queueable  → Queueable — async + chainable
Future     → @future — simple async, one-way
Schedulable → Schedulable — time-based execution
REST       → @RestResource — custom HTTP endpoint
Test       → @isTest — unit tests

KEY LIMITS (SYNC)
─────────────────
SOQL: 100 | DML: 150 | CPU: 10,000ms | Heap: 6MB

BEST PRACTICES
──────────────
• No SOQL/DML in loops
• Bulkify all code (use lists/maps/sets)
• Use with sharing by default
• @TestVisible for testable private methods
• Specific catch (not generic Exception)
• Use Queueable over @future for new code

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• CSRService.cls (1760 lines) - main service, extends CSROrchestrationBase
• CSRCaseCopyBatch.cls - Batchable + Stateful for case copying
• CSRCloneAsync.cls - Queueable, multi-stage case versioning
• MedicalReviewExportPdfFuture.cls - @future for PDF generation
• CSRPurgeVersionSchedulable.cls - Schedulable for nightly cleanup
• 1,230+ total Apex classes
```

---

*📌 Next: [Q15 — What are the methods in Apex?](./Q15_Apex_Methods.md)*
