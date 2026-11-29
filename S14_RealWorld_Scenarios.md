# 📘 Section 14: Real-World Scenario-Based Interview Questions

> **Experience Level:** 4.4–5 Years | Scenario-based responses drawing on actual project patterns

---

## Scenario 1: Bulk Data Processing — 200 Accounts, Many Contacts, Update Eligible

> *"Bulk data load: 200 Accounts updated. Each has many Contacts. You must update eligible Contacts without hitting SOQL, DML, or CPU limits. Describe your design."*

```apex
// DESIGN APPROACH:
// 1. Identify WHICH contacts are eligible (filter upfront)
// 2. ONE SOQL for all contacts across all 200 accounts
// 3. ONE DML for all updates

// In AfterUpdate Account trigger handler:
protected override void afterUpdate() {
    // Step 1: Find accounts where EligibilityCriteria changed
    Set<Id> changedAccountIds = new Set<Id>();
    for (Account acc : (List<Account>) Trigger.new) {
        Account old = (Account) Trigger.oldMap.get(acc.Id);
        if (acc.Eligibility_Status__c != old.Eligibility_Status__c 
            && acc.Eligibility_Status__c == 'Approved') {
            changedAccountIds.add(acc.Id);
        }
    }
    if (changedAccountIds.isEmpty()) return;
    
    // Step 2: ONE SOQL for ALL eligible contacts
    // Filter to eligible contacts only (don't load 10,000 contacts you won't update)
    List<Contact> eligibleContacts = [
        SELECT Id, AccountId, Status__c
        FROM Contact
        WHERE AccountId IN :changedAccountIds
        AND IsEligible__c = true            // Server-side filter
        AND Status__c != 'Activated'        // Avoid unnecessary update
        WITH USER_MODE
    ];
    
    // Step 3: Build update list (no SOQL in loop — using Trigger.newMap)
    List<Contact> toUpdate = new List<Contact>();
    for (Contact ct : eligibleContacts) {
        ct.Status__c = 'Activated';
        ct.Activated_Date__c = Date.today();
        toUpdate.add(ct);
    }
    
    // Step 4: ONE DML for all contacts
    if (!toUpdate.isEmpty()) {
        List<Database.SaveResult> results = Database.update(toUpdate, false);
        // Handle partial failures
        logDmlErrors(results, toUpdate);
    }
}

// TEST STRATEGY:
// Test: 200 accounts updated → verify only eligible contacts updated
// Test: No contacts eligible → verify no DML fired
// Test: Mixed eligible/ineligible → verify correct subset updated
// Test: Governor limit: insert 200 accounts via Data Loader → 1 SOQL, 1 DML
```

---

## Scenario 2: Trigger Recursion — Account ↔ Contact Loop

> *"Account trigger updates Contacts. Contact automation updates Account. Infinite loop. Identify and fix."*

```
IDENTIFY:
  1. Enable Debug Logs for the user
  2. Reproduce → open log
  3. Look for: MAXIMUM_STACK_DEPTH_EXCEEDED or repeated trigger executions
  4. Count trigger executions: AccountTrigger fires → ContactTrigger → AccountTrigger again...
  5. Check TriggerHandler execution count in logs

FIX (using your project's TriggerHandler pattern):

Option A: Handler bypass mechanism
  In AccountTriggerHandler.afterUpdate():
    TriggerHandler.bypass('AccountTriggerHandler');  // Prevent re-entry
    update contacts;  // This contact update won't re-trigger Account handler
    TriggerHandler.clearBypass('AccountTriggerHandler');

Option B: Filter — only process CHANGED fields
  protected override void afterUpdate() {
      List<Account> changed = new List<Account>();
      for (Account acc : Trigger.new) {
          Account old = (Account) Trigger.oldMap.get(acc.Id);
          if (acc.Name != old.Name) {  // Only if Name changed
              changed.add(acc);
          }
      }
      // If nothing changed → no update → no loop
  }

Option C: Custom Setting trigger bypass
  DIVPBASE__CSR_Automation_Configuration__c.getInstance().DIVPBASE__Triggers__c = true
  → Disable triggers in migration/data-fix context

PRODUCTION HOTFIX:
  Set Custom Setting bypass = true → stops all triggers immediately
  → Buy time to deploy the proper fix
```

---

## Scenario 3: Governor Limit Failure — 101 SOQL in Production

> *"Production transaction fails with 'Too many SOQL queries: 101'. Multiple triggers and flows run. How do you trace the source?"*

```
STEP 1: Enable debug log for the failing user
  Setup > Debug Logs > New > User: [user] > Apex Profiling: INFO, Apex Code: FINE

STEP 2: Reproduce the error (or find log if already captured)

STEP 3: Search the log for:
  SOQL_EXECUTE_BEGIN — each SOQL query
  Look for the PATTERN: "SOQL_EXECUTE_BEGIN" appearing inside a loop
  "METHOD_ENTRY" → loop identifier → "SOQL_EXECUTE_BEGIN" = SOQL in loop

STEP 4: Count SOQL per code unit
  Developer Console → Log Inspector → Execution Log tab
  Filter by SOQL_EXECUTE_BEGIN
  Look for: same class/method appearing 50+ times

STEP 5: Identify the source
  Is it: Trigger? Flow? Process Builder? Workflow?
  Check: FLOW_CREATE_INTERVIEW for flows, CODE_UNIT_STARTED for Apex

STEP 6: Fix
  Move SOQL outside the loop:
  Set<Id> ids = collect from all records
  Run one SOQL with IN :ids
  Map results for lookup

STEP 7: Check flows separately
  Some SOQL counts come from Record-Triggered Flows (each GET element = 1 SOQL)
  Review flows: are they getting records inside a loop element?
  Fix: Get Records ONCE before the loop, store in variable
```

---

## Scenario 4: Integration Timeout — Mulesoft Sends Request, Times Out

> *"Salesforce sends a request to Mulesoft but response times out. Mulesoft may already have processed the request. How do you retry safely?"*

```
PROBLEM: Idempotency
  If we retry blindly: Mulesoft may process TWICE → duplicate case created

SOLUTION: Idempotency Key + Retry Logic

Step 1: Include idempotency key in every request
  Request: { "requestId": "SF-TXN-001", "caseId": "0015e...", ...data }
  Mulesoft: If requestId already processed → return success (don't re-process)
  → Safe to retry!

Step 2: Retry with exponential backoff
  @future(callout=true)  or Scheduled Apex:
  
  List<Integration_Queue__c> pendingRequests = [
      SELECT Id, Request_Body__c, Retry_Count__c, Next_Retry__c
      FROM Integration_Queue__c
      WHERE Status__c = 'Failed' AND Next_Retry__c <= :DateTime.now()
  ];
  
  for (Integration_Queue__c req : pendingRequests) {
      try {
          HttpResponse res = RestUtility.post(req.Request_Body__c);
          if (res.getStatusCode() == 200) {
              req.Status__c = 'Completed';
          } else {
              scheduleRetry(req);  // Exponential backoff
          }
      } catch (CalloutException e) {
          scheduleRetry(req);
      }
  }
  
  void scheduleRetry(Integration_Queue__c req) {
      Integer retryCount = (Integer) req.Retry_Count__c;
      if (retryCount >= 5) {
          req.Status__c = 'Dead Letter';  // Alert admin
      } else {
          req.Retry_Count__c = retryCount + 1;
          req.Next_Retry__c = DateTime.now().addMinutes(
              (Integer) Math.pow(2, retryCount) * 5  // 5, 10, 20, 40, 80 minutes
          );
      }
  }
```

---

## Scenario 5: LWC Stale Data — Component Shows Old Data

> *"User saves a record via Apex, closes a modal. The parent component still shows old data. UI unreliable."*

```
CAUSES:
  1. @wire uses cached data — doesn't re-fetch after imperative save
  2. Lightning Data Service (LDS) cache not refreshed
  3. Parent component not listening for child's save event

SOLUTIONS:

Option 1: refreshApex after save
  handleSave() {
      return updateRecord({ fields: { Id: this.recordId, Status__c: 'Closed' } })
          .then(() => refreshApex(this.wiredResult))  // Force re-fetch
          .catch(err => this.handleError(err));
  }

Option 2: Use LDS updateRecord (auto-refreshes LDS cache)
  import { updateRecord } from 'lightning/uiRecordApi';
  // After updateRecord() → all @wire(getRecord) on same record auto-refresh
  // No manual refreshApex needed!

Option 3: Publish LMS message on save → parent subscribes + refreshes
  // In child (after save):
  publish(this.messageContext, IVP_CHANGE_NOTIFIER, { recordId: this.recordId });
  
  // In parent (subscriber):
  handleMessage(msg) {
      refreshApex(this.wiredResult);
  }

Option 4: Fire CustomEvent from child → parent re-fetches
  // child saves → dispatches 'recordsaved' event
  // parent handles: this.recordId = event.detail.recordId → re-queries

Your project uses Option 3:
  casePollingManager.js publishes to IVP_ChangeNotifierLightningService__c
  medicalReview.js subscribes and refreshes
```

---

## Scenario 6: Security Mismatch — Works for Admin, Fails for Standard User

> *"An Apex method works for admin but returns too many records (or too few) for a standard user. How do you review sharing, CRUD, and FLS enforcement?"*

```
DIAGNOSIS:

1. SHARING issue (too many/few records):
   Admin = System Admin → no sharing restrictions → sees ALL records
   Standard user → limited by OWD + Role + Sharing Rules
   
   Check your Apex class:
   - Is it: public without sharing? → Sees all records regardless of user
   - Should be: public with sharing → Respects user's sharing
   
   Fix: Change to 'with sharing' (or test with sharing behavior)

2. FLS issue (field visible for admin, hidden for standard user):
   Admin → all fields visible
   Standard user → FLS restricts some fields
   
   Your Apex: SELECT Id, DIVPBASE__Unblinded_Drug__c FROM Case
   If standard user can't see Unblinded_Drug__c → WITH SECURITY_ENFORCED throws exception
   OR: SecurityException in System.debug
   
   Fix: Use Security.stripInaccessible() or WITH USER_MODE
   
3. CRUD issue (can admin insert, standard can't):
   Check: Profile → Object-level permissions for standard user
   
HOW TO DEBUG:
  System.runAs(standardUser) {
      List<Case> cases = [SELECT Id FROM Case WITH USER_MODE];
      System.debug('User sees: ' + cases.size() + ' cases');
  }
  
  Compare with:
  List<Case> allCases = [SELECT Id FROM Case];  // Admin without sharing
```

---

## Scenario 7: SOQL Query Timeout in Production

> *"A SOQL query works in sandbox but times out or returns poor performance in production."*

```
CAUSE: Non-selective query on large data volume
  Sandbox: 1,000 cases → fast
  Production: 10,000,000 cases → full table scan → timeout

DIAGNOSIS:
  1. Run Query Plan tool in Developer Console on the production query
  2. If it shows: "TableScan" → non-selective
  3. Check the WHERE clause — is it on an indexed field?

COMMON PROBLEMS:
  WHERE Status = 'Open'   → low selectivity (80% of records are Open)
  WHERE Description LIKE '%patient%'  → no index on text search
  WHERE CreatedDate > LAST_YEAR   → too broad

SOLUTIONS:
  1. Add more selective filters:
     WHERE Status = 'Open' AND CreatedDate = LAST_N_DAYS:30
     → Narrows to recent open cases
  
  2. Use External ID or indexed field:
     WHERE External_Case_Id__c = :externalId  → External ID is indexed
  
  3. Request custom index:
     Salesforce Support can add custom indexes for high-volume fields
  
  4. Use Batch Apex instead of one large query:
     start() returns QueryLocator → processes in chunks
  
  5. Check for implicit sharing queries:
     with sharing + non-indexed filter → may scan all accessible records

In your project:
  SimpleQuery.cls: always uses specific WHERE filters
  Case queries: use Case Number (indexed) or External ID
  Avoid: WHERE Status = 'Open' on 10M cases without date filter
```

---

## Scenario 8: Partial DML — Valid + Invalid Records Mixed

> *"A bulk update contains valid and invalid records. Business wants successful records committed while failures are reported."*

```apex
// PATTERN: Database.update/insert/delete with allOrNone=false (partial success)

public class BulkCaseProcessor {
    
    public static BulkResult processCases(List<Case> cases) {
        BulkResult result = new BulkResult();
        
        // Partial success DML
        List<Database.SaveResult> saveResults = Database.update(cases, false);
        
        for (Integer i = 0; i < saveResults.size(); i++) {
            if (saveResults[i].isSuccess()) {
                result.successIds.add(saveResults[i].getId());
            } else {
                result.failures.add(new BulkFailure(
                    cases[i].Id,
                    cases[i].Subject,
                    saveResults[i].getErrors()[0].getMessage(),
                    saveResults[i].getErrors()[0].getFields()
                ));
            }
        }
        return result;
    }
    
    public class BulkResult {
        public List<Id> successIds = new List<Id>();
        public List<BulkFailure> failures = new List<BulkFailure>();
        public Boolean hasErrors() { return !failures.isEmpty(); }
    }
    
    public class BulkFailure {
        public Id recordId;
        public String subject;
        public String errorMessage;
        public List<String> affectedFields;
        
        public BulkFailure(Id id, String sub, String msg, List<String> fields) {
            this.recordId = id; this.subject = sub; 
            this.errorMessage = msg; this.affectedFields = fields;
        }
    }
}

// TEST:
// Insert 10 records, make 2 deliberately invalid
// Assert: 8 success, 2 failures, success IDs exist in DB, failures have correct messages
```

---

## Scenario 9: Async Job Failure — Nightly Batch Partially Fails

> *"A nightly batch partially fails. Operations need to identify failed records and re-run only the failed work."*

```apex
// DESIGN: Store failures + support partial re-run

// 1. STATEFUL batch that tracks failures
global class NightlyCSRPurgeBatch 
    implements Database.Batchable<SObject>, Database.Stateful {
    
    private List<Id> failedRecordIds = new List<Id>();
    private Boolean isRerun;
    private Set<Id> rerunTargets;
    
    // Constructor for RERUN: only process previously failed records
    public NightlyCSRPurgeBatch(Set<Id> failedIds) {
        this.isRerun = true;
        this.rerunTargets = failedIds;
    }
    
    global Database.QueryLocator start(Database.BatchableContext bc) {
        // On rerun: only query failed records
        if (isRerun) {
            return Database.getQueryLocator(
                [SELECT Id FROM Case WHERE Id IN :rerunTargets]
            );
        }
        return Database.getQueryLocator([SELECT Id FROM Case WHERE Status = 'Pending_Purge__c']);
    }
    
    global void execute(Database.BatchableContext bc, List<Case> scope) {
        List<Database.DeleteResult> results = Database.delete(scope, false);
        for (Integer i = 0; i < results.size(); i++) {
            if (!results[i].isSuccess()) {
                failedRecordIds.add(scope[i].Id);  // Stateful: track failures
                // Log each failure
                EventBus.publish(new IVPLog__e(
                    Message__c = 'Purge failed for: ' + scope[i].Id + 
                    ' - ' + results[i].getErrors()[0].getMessage()
                ));
            }
        }
    }
    
    global void finish(Database.BatchableContext bc) {
        if (!failedRecordIds.isEmpty()) {
            // Store failed IDs for admin visibility and re-run
            Batch_Failure_Log__c log = new Batch_Failure_Log__c(
                Batch_Name__c = 'NightlyCSRPurgeBatch',
                Failed_Record_Ids__c = JSON.serialize(failedRecordIds),
                Run_Time__c = DateTime.now()
            );
            insert log;
            
            // Alert admin via Platform Event
            EventBus.publish(new Job_Event__e(
                Status__c = 'Failed',
                Message__c = 'Nightly purge: ' + failedRecordIds.size() + ' failures'
            ));
        }
    }
}

// RERUN by admin: query Batch_Failure_Log__c → extract failed IDs → re-execute
```

---

## Scenario 10: Flow and Apex Both Update the Same Field — Conflict

> *"A record-triggered Flow and an Apex trigger both update the same field. Users report inconsistent values."*

```
THE PROBLEM:
  Trigger runs (after insert) → sets Status = 'Processing'
  After-save Flow runs AFTER → sets Status = 'Pending'  ← OVERWRITES trigger
  
  Result: Status is 'Pending' (Flow wins)
  
  But on SOME saves, the Flow doesn't meet entry criteria
  → Status stays 'Processing'  ← Trigger wins
  → Inconsistent behavior!

DIAGNOSIS:
  1. Enable Debug Log, reproduce, search for Flow execution and Trigger execution
  2. Check order: Trigger fires first (after trigger), then After-Save Flow
  3. Last writer wins — Flow always overwrites Trigger (runs later)

SOLUTIONS:

Option 1: Move logic to ONE place only
  → Remove from Trigger OR remove from Flow
  → Decide: should this be in Apex (complex, governor-aware) or Flow (simple, admin-friendly)?
  → For CSR: Status is complex → move to Apex, remove from Flow

Option 2: Conditional override
  → In After-Save Flow: add condition "Only set Status if Status is currently [X]"
  → Prevents Flow from overwriting Trigger's value

Option 3: Before-Save Flow (runs BEFORE trigger)
  → Switch Flow from after-save to before-save
  → Trigger's after-update value will now WIN (runs after Flow)

Option 4: Apex sets a "processed flag"
  → Trigger sets: Trigger_Processed__c = true
  → Flow entry condition: Trigger_Processed__c = false
  → Flow skips when trigger already ran

BEST PRACTICE:
  "One source of truth for each field"
  Document which fields are owned by Trigger vs Flow vs Workflow
  Avoid having both touch the same field
```

---

## Revision Notes

```
SCENARIO PATTERN LIBRARY
──────────────────────────
Bulk data: collect IDs → 1 SOQL → Map → collect changes → 1 DML
Recursion: bypass handler OR filter on changed fields
101 SOQL: Debug Log → SOQL_EXECUTE_BEGIN in loop → move outside
Timeout: Query Plan tool → non-selective → add indexed field filter
Idempotency: external ID in request → Mulesoft deduplicates
Stale LWC: refreshApex / updateRecord (LDS) / LMS publish
Security mismatch: without sharing → with sharing; check FLS/CRUD
Partial DML: Database.update(list, false) → check SaveResult
Batch failure: Stateful → track failures → re-run on failed IDs
Flow+Apex conflict: last writer wins → one source of truth per field

YOUR PROJECT PROOF POINTS
──────────────────────────
CSRCaseCopyBatch → Stateful failure tracking
TriggerHandler.bypass() → recursion prevention
RestUtility → retry pattern with timeout
casePollingManager → LMS for stale data refresh
CSR_Automation_Configuration__c → production safety bypass
Database.setSavepoint() → atomic multi-step DML
SimpleQuery → selective queries with indexed filters
Job_Event__e → async job failure notifications
```
