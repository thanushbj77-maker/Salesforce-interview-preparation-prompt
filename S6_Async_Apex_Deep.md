# 📘 Section 6: Asynchronous Apex — Deep Dive

> **Experience Level:** 4.4–5 Years | **Skips:** Basic intro already in Q22–Q24

---

## Q1: When to Choose Future vs Queueable vs Batch vs Scheduled

```
DECISION GUIDE:
                    @future      Queueable    Batch         Scheduled
─────────────────────────────────────────────────────────────────────
SObject params?     ❌ No        ✅ Yes        ✅ Yes         ✅ Yes
Chaining?          ❌ No        ✅ Yes         ❌ No*         ❌ No
Callouts?          ✅ callout=   ✅ AllowsCallouts ✅        ✅ No (unless calls async)
Job ID/monitor?    ❌ No        ✅ Yes         ✅ Yes         ✅ Yes
Volume?            Small        Medium        50M records    Small
Time trigger?      ❌ No        ❌ No          ❌ No          ✅ Yes
Sequential chunks? ❌ No        ✅ Manual chain ✅ Auto       ❌ No
When to choose:    One-off,     Complex,      Large volume,  Regular schedule
                   mixed DML,  rich data,    50K+ records,  nightly jobs,
                   simple callout chaining   data cleanup   maintenance

*Batch can chain to another Batch from finish() but not recommended

QUICK RULE:
  Small + no data needed → @future
  Small + need SObject/chaining → Queueable
  Large volume (1000+) → Batch
  Time-based → Scheduled (which calls Batch or Queueable)
```

---

## Q2: Limitations of `@future` Methods

```
1. MUST be static — cannot be instance method
2. MUST return void — cannot return value
3. Parameters: only primitives, String, Id, List/Set of primitives — NO SObjects
4. Cannot call another @future from @future (no chaining)
5. Max 50 @future calls per transaction
6. No job ID → cannot monitor execution
7. Cannot be called from Batch execute() without AllowsCallouts context
8. Order of execution: queued after CURRENT transaction commits
9. If the queuing transaction rolls back → @future is NOT called
   (unlike EventBus.publish Publish Immediately behavior)
10. Cannot mock easily in tests without Test.startTest()/stopTest()
```

---

## Q3: Queueable Advantages Over `@future`

```apex
// ADVANTAGE 1: SObject parameters
public class CloneQueueable implements Queueable {
    private Case caseToClone;         // ✅ Full SObject
    private List<Reaction__c> reactions; // ✅ Related records
    
    public CloneQueueable(Case c, List<Reaction__c> r) {
        this.caseToClone = c;
        this.reactions = r;
    }
}
// @future can only accept: Id, String, List<Id>... no Case object

// ADVANTAGE 2: Chaining
public void execute(QueueableContext ctx) {
    // ... process ...
    if (needsMoreWork) {
        System.enqueueJob(new NextQueueable(results));  // ✅ Chain
    }
}
// @future: cannot call another @future from @future

// ADVANTAGE 3: Job ID and monitoring
Id jobId = System.enqueueJob(new MyQueueable());
// Can query: AsyncApexJob where Id = :jobId
// Visible in Setup > Apex Jobs

// ADVANTAGE 4: Inner classes allowed
public class MyQueueable implements Queueable {
    class ResultWrapper { ... }  // ✅ Inner class allowed
}
```

---

## Q4: Pass Complex Data to Queueable

```apex
// Method 1: Pass SObjects directly
public class CSRCloneAsync implements Queueable {
    private CSRHierarchyResult ccw;    // Complex wrapper with SObjects
    private ApiHeaderDto headerDto;    // DTO
    private String transactionId;
    
    public CSRCloneAsync(CSRHierarchyResult ccw, String txId, ApiHeaderDto header) {
        this.ccw = ccw;
        this.transactionId = txId;
        this.headerDto = header;
    }
    // ✅ Rich state passed — only possible with Queueable, not @future
}

// Method 2: Serialize to JSON (useful for very complex state)
public class MyQueueable implements Queueable {
    private String serializedData;
    
    public MyQueueable(ComplexWrapper data) {
        this.serializedData = JSON.serialize(data);
    }
    
    public void execute(QueueableContext ctx) {
        ComplexWrapper data = (ComplexWrapper) JSON.deserialize(
            serializedData, ComplexWrapper.class
        );
    }
}

// LIMITATION: Heap size limit applies (6MB sync, 12MB async)
// Don't pass 10,000 SObjects — query them inside execute() instead
// Pass IDs, then re-query in execute() for efficiency
```

---

## Q5: Queueable Chaining Considerations

```apex
// RULES:
// 1. Only 1 Queueable can be enqueued from an async context (not 50 like sync)
// 2. No limit on depth of chaining (chain can be infinite if careful)
// 3. Each link in chain = new transaction (new limits)
// 4. Test context: only 1 level deep allowed in tests

// DEPTH PATTERN in your project:
// CSRCloneAsync → CSRCreateAssessmentAsync → CSRListednessLocalAsync → Platform Event

// CIRCUIT BREAKER — always have an exit condition:
public class ChainedQueueable implements Queueable {
    private Integer iteration;
    private static final Integer MAX_ITERATIONS = 10;
    
    public void execute(QueueableContext ctx) {
        // ... process ...
        if (iteration < MAX_ITERATIONS && hasMoreWork()) {
            System.enqueueJob(new ChainedQueueable(iteration + 1));
        }
        // If no exit condition → infinite loop → clogs org's async queue
    }
}

// In your project: CSRCloneAsync.multiStage flag controls whether to chain
// to CSRCreateAssessmentAsync or complete in one stage
```

---

## Q6: Flex Queue in Batch Apex

```
WHAT IS THE FLEX QUEUE:
  When you submit a Batch job (Database.executeBatch), it goes into the Flex Queue first
  Flex Queue can hold up to 100 batch jobs (waiting)
  
  From Flex Queue → Active Queue (up to 5 jobs can run simultaneously)
  
  Order: FIFO (first in, first out) — unless you reorder in Setup
  
  Job Status flow:
  Holding → Queued (in Flex) → Preparing → Processing → Completed/Failed/Aborted

FLEX QUEUE OPERATIONS:
  Database.executeBatch() → returns jobId
  System.FlexQueue.moveBeforeJob(jobId, referenceId)   // Move up in queue
  System.FlexQueue.moveAfterJob(jobId, referenceId)    // Move down
  System.FlexQueue.moveJobToFront(jobId)               // Top priority
  System.FlexQueue.moveJobToEnd(jobId)                 // Lowest priority

USE CASE: Priority batch execution
  Critical compliance batch needs to run before bulk data cleanup batch
  → Use moveJobToFront() for the compliance batch
```

---

## Q7: `start()`, `execute()`, `finish()` Methods of Batch Apex

```apex
global class CSRCaseCopyBatch 
    implements Database.Batchable<CSRCopyCaseParameterWrapper>, Database.Stateful {
    
    // START: called once, defines scope
    global Iterable<CSRCopyCaseParameterWrapper> start(Database.BatchableContext bc) {
        // Options:
        // 1. Database.getQueryLocator(...) — up to 50M records
        // 2. Return List/Iterable — up to 50K items
        
        // bc.getJobId() = this batch's AsyncApexJob ID
        Logger.info('Batch started: ' + bc.getJobId());
        
        return listOfCaseCopyReq;  // Custom iterable — 1 item = 1 case to copy
    }
    
    // EXECUTE: called for each chunk (default 200 items from start())
    global void execute(Database.BatchableContext bc, List<Object> scope) {
        // Fresh governor limits per execute()!
        // With Database.Stateful: instance variables persist from start() 
        // and between execute() calls
        
        try {
            CSRResult result = copyCaseService.copyCase((CSRCopyCaseParameterWrapper) scope[0]);
            listOfCaseCopyResult.add(result);  // Stateful accumulation ✅
        } catch (Exception e) {
            // Don't rethrow — log and continue to next scope
            listOfErrors.add(e.getMessage());  // Stateful error collection ✅
        }
    }
    
    // FINISH: called once after all execute() calls complete
    global void finish(Database.BatchableContext bc) {
        // bc.getJobId() still available
        // Can query AsyncApexJob for stats:
        AsyncApexJob job = [SELECT Status, NumberOfErrors, TotalJobItems 
                            FROM AsyncApexJob WHERE Id = :bc.getJobId()];
        
        // Send completion email/notification
        // Chain to next batch if needed
        // Publish Platform Event with results
        EventBus.publish(new Job_Event__e(
            Job_Id__c = bc.getJobId(),
            Status__c = 'Completed',
            Message__c = 'Processed: ' + listOfCaseCopyResult.size()
        ));
    }
}
```

---

## Q8: `Database.Stateful` — When and Why

```
WITHOUT Database.Stateful (default):
  Instance variables RESET between each execute() call
  Can't accumulate counters, errors, or results across chunks
  Each execute() starts fresh state

WITH Database.Stateful:
  Instance variables PERSIST across start() and all execute() calls
  Finish() can see accumulated state
  
  COST: Stateful objects are serialized between execute() calls
  → Uses more Apex CPU and heap for serialization
  → For large state (10,000s of objects) can hit heap limits
  
USE STATEFUL WHEN:
  Need to count total processed records
  Need to collect all errors from all chunks
  Need to track IDs of created records for finish() processing
  Need to pass data from start() to finish()

YOUR PROJECT:
  CSRCaseCopyBatch: 
    private List<CSRResult> listOfCaseCopyResult = new List<CSRResult>(); (Stateful)
    Accumulates copy results across all execute() calls
    finish() uses full list to notify user of all completed copies
```

---

## Q9: `Database.AllowsCallouts` in Batch Class

```apex
// Without AllowsCallouts: HTTP callouts BLOCKED in execute()
// With AllowsCallouts: HTTP callouts ALLOWED in execute()

public class IntegrationBatch 
    implements Database.Batchable<SObject>, Database.AllowsCallouts {
    
    global Database.QueryLocator start(Database.BatchableContext bc) {
        return Database.getQueryLocator([SELECT Id FROM Case WHERE Status = 'Pending']);
    }
    
    global void execute(Database.BatchableContext bc, List<Case> scope) {
        // ✅ Can make HTTP callouts here
        for (Case c : scope) {
            HttpResponse response = sendToMulesoft(c.Id);
            // Process response
        }
    }
}

// LIMITATION: batch size should be 1 when making callouts in execute()
// Because: each callout counts toward the 100 callout limit per execute()
// With batch size 200 and 1 callout per record = 200 callouts → exceeds limit
Database.executeBatch(new IntegrationBatch(), 1);  // 1 record = 1 callout per execute()

// In your project: BusinessUnitSharingServiceAsync implements Queueable, Database.AllowsCallouts
// Creates Sharing Rules via Metadata API callout in async context
```

---

## Q10: Monitoring Async Apex Jobs

```apex
// QUERY AsyncApexJob object:
AsyncApexJob job = [
    SELECT Id, Status, NumberOfErrors, TotalJobItems, JobItemsProcessed,
           ExtendedStatus, MethodName, ApexClassId
    FROM AsyncApexJob
    WHERE Id = :jobId
];

// Status values:
// Queued, Preparing, Processing, Completed, Failed, Aborted, Holding

// Setup UI:
// Setup > Apex Jobs — see all recent jobs
// Setup > Scheduled Jobs — see active Scheduled Apex

// In your project:
// CSRPurgeVersionSchedulable enqueues CSRPurgeVersionQueueable
// Job progress published via Job_Event__e Platform Event
// LWC subscribes to Job_Event__e for real-time progress display
// casePollingManager.js — polls BasePollingManager.fetchPollingConfigurations()
```

---

## Q11: Handle Failed Batch Scopes

```apex
global void execute(Database.BatchableContext bc, List<Case> scope) {
    List<Database.SaveResult> results = Database.update(scope, false); // ← partial success
    
    for (Integer i = 0; i < results.size(); i++) {
        if (!results[i].isSuccess()) {
            // This record failed — log it, don't fail the entire scope
            String errorMsg = results[i].getErrors()[0].getMessage();
            
            // Option 1: Log to Custom Object
            failedRecords.add(new Failed_Processing__c(
                Record_Id__c = scope[i].Id,
                Error_Message__c = errorMsg,
                Batch_Job_Id__c = bc.getJobId()
            ));
            
            // Option 2: Publish Platform Event for immediate alerting
            EventBus.publish(new IVPLog__e(
                Message__c = 'Batch scope failure: ' + errorMsg
            ));
        }
    }
}

global void finish(Database.BatchableContext bc) {
    // Insert all collected failed records
    if (!failedRecords.isEmpty()) {
        Database.insert(failedRecords, false);
    }
    
    // Notify admin if failures occurred
    AsyncApexJob job = [SELECT NumberOfErrors FROM AsyncApexJob WHERE Id = :bc.getJobId()];
    if (job.NumberOfErrors > 0) {
        // Send email to admin
    }
}
```

---

## Q12: Schedule Batch Apex

```apex
// Step 1: Create Schedulable class that calls Batch
global class CSRPurgeVersionSchedulable implements Schedulable {
    global void execute(SchedulableContext sc) {
        Database.executeBatch(new CSRPurgeBatch(), 10);
    }
}

// Step 2: Schedule from Apex (programmatic)
String cronExp = '0 0 2 * * ?';  // Every day at 2 AM
System.schedule('Nightly CSR Purge', cronExp, new CSRPurgeVersionSchedulable());
// CRON: Seconds Minutes Hours Day Month Weekday Year

// Step 3: OR schedule from Setup > Apex Classes > Schedule Apex

// In your project: CSRPurgeVersionSchedulable.cls
// Runs nightly, checks custom permission (PERM_PURGE_CSR), purges old versions
// Max 5 pending/active scheduled jobs at once
// Max 100 scheduled jobs total
```

---

## Revision Notes

```
ASYNC APEX CHOOSING GUIDE
──────────────────────────
@future:    static, void, primitive params, no chain, no job ID
Queueable:  SObject params, chain (1 from async), job ID, context.getJobId()
Batch:      50M records, start/execute/finish, fresh limits per chunk
Scheduled:  time trigger, calls batch/queueable, cron expression

BATCH DETAILS
─────────────
Flex Queue: 100 jobs waiting → 5 active
start(): QueryLocator (50M) OR Iterable (50K)
execute(): fresh 200 SOQL, 150 DML per chunk
Database.Stateful: persists instance vars (serialized between chunks)
Database.AllowsCallouts: enables HTTP in execute()
batch size 1 when making callouts in execute()

QUEUEABLE CHAINING
───────────────────
1 enqueue from async context (not 50)
Always have exit condition (circuit breaker)
Test: only 1 level deep allowed

JOB MONITORING
──────────────
SELECT Status, NumberOfErrors FROM AsyncApexJob WHERE Id = :jobId
Job_Event__e Platform Event for real-time progress
casePollingManager LWC for UI monitoring

YOUR PROJECT
────────────
CSRCaseCopyBatch: Batchable + Stateful, custom Iterable
CSRCloneAsync: Queueable with multiStage chain
CSRCreateAsync: Queueable for new case hierarchy
BusinessUnitSharingServiceAsync: Queueable + AllowsCallouts (Metadata API)
CSRPurgeVersionSchedulable: Schedulable → Queueable chain
```
