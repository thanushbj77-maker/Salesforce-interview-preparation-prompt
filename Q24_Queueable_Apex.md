# 🎯 Question 24: What is Queueable Apex?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"Queueable Apex is the recommended async processing mechanism in Salesforce. It implements the `Queueable` interface with a single `execute(QueueableContext)` method. Unlike `@future`, Queueable can accept SObject parameters, can be chained (one Queueable can enqueue another), and provides a job ID for monitoring. In our project, `CSRCloneAsync` is a Queueable that creates a new case version — it clones 50+ related objects, publishes Platform Events for progress tracking, and can chain to `CSRCreateAssessmentAsync` for multi-stage processing."*

---

## 2️⃣ Concept Explanation

### Queueable Syntax

```apex
public class MyQueueable implements Queueable {
    private List<Id> recordIds;  // Can hold SObjects!
    
    public MyQueueable(List<Id> ids) {
        this.recordIds = ids;
    }
    
    public void execute(QueueableContext context) {
        // Async transaction: 200 SOQL, 150 DML, 60,000ms CPU, 12MB heap
        // context.getJobId() = this job's ID for tracking
        
        List<Case> cases = [SELECT Id FROM Case WHERE Id IN :recordIds];
        // ... process ...
        
        // Chain to next Queueable
        if (needsMoreWork) {
            System.enqueueJob(new NextQueueable(results));
        }
    }
}

// Enqueue:
Id jobId = System.enqueueJob(new MyQueueable(caseIds));
```

### Queueable Advantages Over `@future`

| Feature | `@future` | Queueable |
|---------|----------|-----------|
| SObject params | ❌ | ✅ |
| Chaining | ❌ | ✅ |
| Job monitoring | ❌ | ✅ (AsyncApexJob) |
| Return job ID | ❌ | ✅ |
| Callouts | callout=true | AllowsCallouts interface |
| Inner classes | ❌ | ✅ |

---

## 3️⃣ Project Implementation

### `CSRCloneAsync` — Multi-Stage Queueable Chain

```apex
public with sharing class CSRCloneAsync extends CSROrchestrationBase 
    implements Queueable {
    
    private CSRHierarchyResult ccw;    // ✅ SObject-containing wrapper
    String transactionId;
    private ApiHeaderDto headerDto;

    public void execute(QueueableContext context) {
        DML.skipRecordLockCheck = true;
        String csrNumber = ccw.CSRNumber;
        Map<String, String> publishContext = new Map<String, String>{
            'CSR_Number' => csrNumber, 'FollowUp_ID' => ccw.followupId
        };

        if (ccw.multiStage) {
            executeMultiStage(context, publishContext, csrNumber);
        } else {
            executeSingleStage(context, publishContext, csrNumber);
        }
    }

    private void executeMultiStage(QueueableContext context, ...) {
        // 1. Clone core CSR object
        Map<String, Result> commitResult = performCoreClone();
        
        // 2. Publish progress Platform Event
        super.publishJobLogEvent(transactionId, 'ASYNC', 'Large', context.getJobId(),
            'CREATE_CSR_VERSION_TSK_1_CLONE_CSRCORE', 'In-Progress', ...);
        
        // 3. Chain next Queueable if successful
        if (isCommitSuccessful) {
            handleSuccessfulMultiStageCommit(commitResult, context, publishContext);
            // ← This chains to: CSRCreateAssessmentAsync
        }
    }
}
```

### Queueable Chain in Your Project

```
System.enqueueJob(new CSRCloneAsync(params))
       ↓ clones Case core
System.enqueueJob(new CSRCreateAssessmentAsync(params))
       ↓ creates assessments
System.enqueueJob(new CSRListednessLocalAsync(params))
       ↓ processes listedness
Platform Event → UI notification
```

**Other Queueables:**
- `CSRCreateAsync` — creates new case hierarchy
- `CSRLocalHierarchyQueueable` — builds local case hierarchy
- `BusinessUnitSharingServiceAsync` — creates sharing rules
- `CSRPurgeVersionQueueable` — purges old case versions
- `CaseVersionDelUndelPostActionQueueable` — post delete/undelete
- `TaskAutomationAsync` — async task creation

---

## 4️⃣ Queueable Limits

| Limit | Value |
|-------|-------|
| Enqueue per transaction | 50 (1 from async) |
| Chaining | Unlimited (1 at a time) |
| Concurrent jobs | No hard limit (queued) |
| Governor limits | 200 SOQL, 150 DML, 60,000ms CPU |

---

## 5️⃣ Revision Notes

```
QUEUEABLE APEX
──────────────
implements Queueable { execute(QueueableContext ctx) {} }
implements Queueable, Database.AllowsCallouts { ... } // For callouts

ADVANTAGES OVER @FUTURE
────────────────────────
✅ SObject parameters (not just primitives)
✅ Can chain: System.enqueueJob(new Next()) inside execute()
✅ Returns job ID: Id jobId = System.enqueueJob(...)
✅ Visible in Apex Jobs (Setup > Apex Jobs)
✅ Can implement Database.AllowsCallouts

USE WHEN
────────
• Complex async processing
• Chaining multiple async operations
• Passing rich data (SObjects, wrapper classes)
• Callout after DML
• Need job monitoring

YOUR PROJECT
────────────
• CSRCloneAsync — clones case version, chains to assessment async
• CSRCreateAsync — creates new case hierarchy
• CSRLocalHierarchyQueueable — builds local hierarchy
• BusinessUnitSharingServiceAsync — creates sharing rules async
• Full chain: Clone → Assessment → Listedness → Platform Event
```
