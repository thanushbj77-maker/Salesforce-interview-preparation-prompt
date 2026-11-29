# 📘 Section 4: Governor Limits and Order of Execution — Deep Dive

> **Experience Level:** 4.4–5 Years | **Skips:** Basic limits table already in Q18-Q19

---

## Q1: Per-Transaction Limits vs Platform-Wide Limits

```
PER TRANSACTION (resets for each trigger, Queueable, Batch execute(), @future, etc.):
  SOQL queries:         100 (sync) / 200 (async)
  SOQL rows:            50,000
  DML statements:       150
  DML rows:             10,000
  CPU time:             10,000ms (sync) / 60,000ms (async)
  Heap size:            6MB (sync) / 12MB (async)
  Callouts:             100
  Future calls:         50
  Enqueue jobs:         50 (1 from async)

PLATFORM-WIDE (org-level, do not reset per transaction):
  Scheduled Apex jobs:  100 total active
  Batch Apex jobs:      5 concurrent in queue/active
  Bulk API daily:       Org limit (varies by edition)
  API calls/24hrs:      Org-level daily limit
  Email sends/day:      1,000 per org
  Custom objects:       3,000 (Developer), varies by edition
```

---

## Q2: SOQL Limit in Sync vs Async

```
Synchronous Apex (Trigger, @AuraEnabled, VF controller):
  SOQL statements: 100
  SOQL rows: 50,000

Asynchronous Apex (@future, Queueable, Batch execute(), Scheduled):
  SOQL statements: 200
  SOQL rows: 50,000
  CPU time: 60,000ms (6x more than sync)

This is why:
  → CSRCloneAsync is Queueable (gets 200 SOQL, 60s CPU for complex clone)
  → CSRCaseCopyBatch: each execute() chunk has fresh 200 SOQL
  → Cloning a full case hierarchy (50+ objects) would exceed sync limits
```

---

## Q3: Salesforce Order of Execution — Record Save

```
COMPLETE ORDER OF EXECUTION (when a record is saved):

1.  System Validation (required fields, data type, field length)

2.  BEFORE Triggers (before insert, before update)

3.  System Validation again + Custom Validation Rules

4.  Duplicate Rules

5.  Record saved to database (not committed yet)

6.  AFTER Triggers (after insert, after update)

7.  Assignment Rules (Lead, Case)

8.  Auto-Response Rules (Case, Lead)

9.  Workflow Rules
    → If WF has field update → record saved again → triggers fire AGAIN from step 2
       (This is where recursion issues come from)

10. Processes (Process Builder) — DEPRECATED
    → Each process runs sequentially
    → If process updates a record → new save transaction starts

11. Escalation Rules

12. Record-Triggered Flows (after-save)
    → If flow updates record → new order of execution starts

13. Entitlement Rules

14. Roll-up Summary Field Recalculation (parent object)

15. Criteria-Based Sharing Recalculation

16. Commit to database

17. Post-commit logic:
    → Sending email (Workflow email alerts)
    → Enqueuing Queueable, @future, publishing Platform Events
```

---

## Q4: Before-Save vs After-Save Flows in the Sequence

```
BEFORE-SAVE Record-Triggered Flow:
  → Runs BEFORE the record is saved to database (step 2.5 — after before triggers)
  → Can modify record fields (like before trigger)
  → NO new SOQL governor limit transaction starts
  → FASTER — runs in same context as trigger
  → Cannot create/update RELATED records

AFTER-SAVE Record-Triggered Flow:
  → Runs in step 12 (after assignment rules, workflow)
  → Can create/update RELATED records
  → Slower — runs in a separate sub-transaction
  → Each after-save flow scheduled action may start new order of execution

IMPLICATION:
  BEFORE-SAVE Flow fires AFTER before Apex triggers but BEFORE validation rules
  AFTER-SAVE Flow fires AFTER all triggers AND workflow

  Order: Before Trigger → Before-Save Flow → Validation → After Trigger → Workflow → After-Save Flow
```

---

## Q5: How Before Triggers, Validation Rules, Flows, After Triggers Interact

```
Scenario: Account.Name changes

1. Before Trigger fires: can modify Name, can addError
2. Before-Save Flow fires: can modify fields (runs in same transaction)
3. Validation Rules fire: if formula TRUE → save blocked
4. Duplicate Rules fire: if duplicate → error
5. Record saved to DB
6. After Trigger fires: creates related records (can't modify Account here)
7. Workflow Rule fires: if criteria met → field update on Account
   → If field update: steps 1-6 repeat (recursion risk!)
8. After-Save Flow fires: can query and update related records

KEY INSIGHT FOR INTERVIEW:
  "A workflow field update re-triggers the before trigger and validation rules
   but NOT after triggers. This one-time re-execution is by Salesforce design.
   This is why TriggerHandler.LoopCount matters — it tracks how many times
   the handler has run to prevent more than N executions."
```

---

## Q6: Workflow Field Update Causes Another Update — Problem and Solution

```
Problem:
  Account trigger (after update) updates Contacts
  Contact update fires Contact trigger
  Contact trigger updates Account
  Account trigger fires AGAIN
  → Infinite recursion!

Your project solution (TriggerHandler.cls):
  static Set<String> bypassedHandlers = new Set<String>();
  
  public static void bypass(String handlerName) {
      bypassedHandlers.add(handlerName);
  }
  
  public static void clearBypass(String handlerName) {
      bypassedHandlers.remove(handlerName);
  }
  
  // In run() method:
  if (bypassedHandlers.contains(getHandlerName())) return;
  
  // Usage in service:
  TriggerHandler.bypass('AccountTriggerHandler');
  update contacts;  // This Contact update won't re-trigger Account handler
  TriggerHandler.clearBypass('AccountTriggerHandler');
```

---

## Q7: Max Trigger Depth / Recursion

```
Salesforce allows 16 levels of trigger re-execution
(Workflow field update causes re-execution but Salesforce tracks depth)

If you hit 16 levels: System.LimitException: Maximum trigger depth exceeded

Best practice limits:
  TriggerHandler.LoopCount.max = 1 (run handler only once)
  = prevents any re-entry of that specific handler

For intended multi-level processing:
  Service pattern: skip trigger re-execution using bypass mechanism
  Then explicitly call service methods in correct sequence
```

---

## Q8: Transaction with 200 Records — Redesign

```
Scenario: 1 Apex transaction processes 200 Accounts
Each Account has ~50 Contacts → 10,000 contacts total
Need to update each contact with their account name

NAIVE APPROACH (fails):
  200 Account trigger → loop → SOQL for contacts per account = 200 SOQL (exceeds 100 limit)

OPTIMAL APPROACH:
  Option A: Bulkified trigger (all in one transaction)
    Set<Id> accountIds = new Set<Id>(Trigger.newMap.keySet());
    Map<Id,Account> accountMap = Trigger.newMap;
    for (Contact ct : [SELECT Id, AccountId FROM Contact WHERE AccountId IN :accountIds]) {
        ct.Description = accountMap.get(ct.AccountId).Name;
        toUpdate.add(ct);
    }
    update toUpdate;  // 1 DML, 10,000 rows — OK within limits

  Option B: If 10,000 contacts pushes row limits → Queueable
    After trigger: enqueue Queueable
    Queueable processes contacts with fresh limits

  Option C: If truly millions → Batch Apex
    start() returns Database.QueryLocator for contacts
    execute() processes 200 at a time
```

---

## Q9: CPU Time vs Database Query Time

```
CPU TIME (10,000ms sync, 60,000ms async):
  Counts: Apex execution time, string operations, loop processing, math
  Does NOT count: SOQL execution time, callout time, Queueable wait time
  
DATABASE QUERY TIME:
  SOQL query execution on Salesforce DB
  NOT included in CPU time governor
  But subject to SOQL count (100/200) and row (50,000) limits
  Selective queries = fast DB time
  Non-selective queries = slow DB time (may cause timeout, not governor exception)

INTERVIEW ANSWER for "difference between CPU and DB limits":
  "CPU time is the time your Apex code RUNS — processing, loops, string ops.
   Database query time is how long Salesforce's DB takes to execute your SOQL.
   They're separate. You can hit CPU limit with complex in-memory processing
   even with zero SOQL. You can hit DB timeout with 1 non-selective SOQL on 
   100M records. CPU limit throws LimitException. DB timeout may throw a 
   SOQL timeout exception or just slow down the transaction."
```

---

## Q10: Reduce CPU Time in a Complex Transaction

```apex
// 1. MINIMIZE LOOPS — combine multiple loops into one
// ❌ BAD:
for (Case c : cases) { /* loop 1 */ }
for (Case c : cases) { /* loop 2 */ }
for (Case c : cases) { /* loop 3 */ }

// ✅ GOOD:
for (Case c : cases) { /* all logic in one loop */ }

// 2. AVOID REGEX in loops
// Regex is CPU-expensive
// Pre-compile patterns outside loops

// 3. MOVE WORK to ASYNC
// If transaction is CPU-heavy: break into Queueable chain
// Each Queueable = fresh 60,000ms CPU budget

// 4. Use MAPS instead of nested loops
// ❌ BAD: O(n²)
for (Case c : cases) {
    for (Reaction r : reactions) {
        if (r.CaseId == c.Id) { ... }
    }
}
// ✅ GOOD: O(n)
Map<Id, List<Reaction>> reactionsByCaseId = groupByCase(reactions);
for (Case c : cases) {
    List<Reaction> caseReactions = reactionsByCaseId.get(c.Id);
}

// 5. Use Limits class to track in complex operations
System.debug('CPU used: ' + Limits.getCpuTime() + '/' + Limits.getLimitCpuTime());
System.debug('SOQL used: ' + Limits.getQueries() + '/' + Limits.getLimitQueries());

// In your project: CSRService.cls (1760 lines) uses these patterns extensively
// Complex case operations broken into async Queueable chains to avoid CPU limits
```

---

## Revision Notes

```
ORDER OF EXECUTION
──────────────────
1. System validation
2. BEFORE triggers
3. Custom validation rules
4. Duplicate rules
5. Save to DB (not committed)
6. AFTER triggers
7. Assignment/Auto-response rules
8. Workflow rules (if field update → restart from step 2!)
9. Process Builder (deprecated)
10. After-save flows
11. Entitlement rules
12. Roll-up recalculation
13. COMMIT

KEY FACTS
──────────
Workflow field update → re-runs before trigger + validation (NOT after trigger)
After-save flow → can create/update related records
Before-save flow → runs between before trigger and validation rules

LIMITS: SYNC vs ASYNC
──────────────────────
                    Sync    Async
SOQL queries:       100     200
CPU time:         10,000  60,000 ms
Heap:               6MB    12MB

CPU TIME ≠ DB QUERY TIME
CPU: your Apex code running
DB: SOQL execution on database (not counted in CPU)

YOUR PROJECT
────────────
CSRCloneAsync (Queueable): gets 200 SOQL + 60s CPU
CSRCaseCopyBatch: each execute() = fresh limits
TriggerHandler.LoopCount: max=5, prevents recursion
BusinessUnitService: setSavepoint() for atomic ops
Limits.getCpuTime() used in complex service operations
```
