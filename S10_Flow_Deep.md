# 📘 Section 10: Salesforce Flow and Automation — Deep Dive

> **Experience Level:** 4.4–5 Years | **Skips:** Basic Flow types already in Q26–Q27

---

## Q1: Before-Save vs After-Save Record-Triggered Flows

```
BEFORE-SAVE:
  Runs: Between before Apex trigger and validation rules
  Can: Modify record fields (like before trigger, auto-saved)
  Cannot: Create/update RELATED records
  Performance: Same transaction as trigger — FASTER
  Governor limits: Shares limits with the trigger transaction
  
AFTER-SAVE:
  Runs: After assignment rules, workflow rules, escalation rules
  Can: Create/update RELATED records
  Cannot: Modify the TRIGGERING record (read-only)
  Performance: Separate sub-transaction — SLOWER
  Governor limits: Gets new sub-transaction limits

CHOOSING:
  Before-Save → Set default values, calculate fields, format data
  After-Save → Create related records, update parent, send notifications

ORDER IN EXECUTION:
  1. Before Trigger (Apex)
  2. Before-Save Flow
  3. Validation Rules
  4. Record saved to DB
  5. After Trigger (Apex)
  6. Workflow Rules (may cause re-execution)
  7. After-Save Flow
```

---

## Q2: Entry Conditions and Reducing Unnecessary Execution

```
ENTRY CONDITIONS on Record-Triggered Flow:
  Option 1: "Only when a record is created" → fires only on insert
  Option 2: "Only when a record is created or updated" → fires on both
  Option 3: Custom conditions → fires when specific fields match criteria

REDUCE UNNECESSARY EXECUTION:
  1. Use "Only when a record is updated" + check "if the record was changed to match"
     This prevents the flow from firing on every save when nothing relevant changed
  
  2. Add entry criteria: Status CHANGES TO 'Closed'
     → Only fires when Status becomes 'Closed', not on every update
  
  3. Use "Advanced" condition: Prior Value check
     → "Status changed FROM [anything] TO Closed"
     → Prevents re-execution if record is already Closed and re-saved
  
  4. Set $Record.Status != $Record__Prior.Status
     → Only process if status actually changed

FLOW RECURSION PREVENTION:
  Record-triggered flows can cause infinite loops:
  Flow updates Case → Case trigger fires → Case trigger updates Case → Flow fires again
  
  Prevention:
  - Add entry condition: "Changed fields include Status" (not every field)
  - Use process metadata / custom field flag to track flow execution
  - Salesforce limits: Maximum 10 re-executions of same flow in one transaction
```

---

## Q3: When Should Business Logic Be in Flow vs Apex?

```
USE FLOW WHEN:
  ✅ No complex programming needed
  ✅ Admin can maintain it without developer
  ✅ Simple conditional logic (Decision elements)
  ✅ Standard DML on 1-2 objects
  ✅ Email notifications
  ✅ Simple field updates
  ✅ User wizard/guided input (Screen Flow)
  
USE APEX WHEN:
  ✅ Complex calculations or algorithms
  ✅ Loops with SOQL (governor limit awareness needed)
  ✅ Large volume (200+ records per transaction)
  ✅ Complex error handling and rollback
  ✅ Integration / HTTP callouts
  ✅ Async processing (Queueable, Batch)
  ✅ Cross-object logic requiring SOQL
  ✅ Logic that needs to be unit tested precisely
  ✅ Performance-critical operations

HYBRID (best practice):
  Flow for user interaction / simple orchestration
  Apex Action (@InvocableMethod) for complex logic called FROM Flow
  
  Flow: "Gather user input about case closure"
  → Calls Apex Action: "Execute complex case closure logic"
  → Apex handles the complex work
```

---

## Q4: Faults in Flow — How to Handle

```
EVERY FLOW ELEMENT that can fail (DML, Apex Action, Subflow) has a FAULT path
  → Drag a connector from the ⚡ fault icon to an error handler

BEST PRACTICE FAULT HANDLING:
  1. Add Screen (Screen Flow) or Custom Notification to show error message
  2. Send Email to Admin with fault message
  3. Create a Log Record for debugging
  4. Decide: Pause flow vs fail completely vs show user-friendly message

FAULT VARIABLE:
  {!$Flow.FaultMessage} — the error that caused the fault
  Show this in notification: "An error occurred: {!$Flow.FaultMessage}"

FLOW WITH TRY-CATCH PATTERN:
  → Put risky elements in one path
  → Connect fault to recovery path
  → Log + notify → End

DEFAULT FAULT PATH (if none added):
  Flow shows generic error message: "An unhandled fault occurred..."
  Always add fault handling for production flows!
```

---

## Q5: Subflows — What and When

```
SUBFLOW: Call one flow from another flow
  Parent flow → Subflow (child flow) → returns to parent

USE WHEN:
  Reusable logic needed in multiple flows
  Breaking complex flow into manageable pieces
  Team development: different people own different subflows

HOW:
  Add "Subflow" element in parent flow
  Select the child flow (must be Autolaunched or same type)
  Pass input variables TO subflow
  Receive output variables FROM subflow

LIMITATIONS:
  Cannot call Screen Flow as subflow from Record-Triggered Flow
  Subflow runs in same transaction as parent
  Error in subflow → fault in parent (handle fault at parent level)
```

---

## Q6: Pass Values Between Screen Flow and LWC

```javascript
// Method 1: Screen Flow in LWC with output variables
// LWC component:
import { LightningElement } from 'lwc';

export default class FlowLauncher extends LightningElement {
    handleFlowStatusChange(event) {
        if (event.detail.status === 'FINISHED') {
            const outputVariables = event.detail.outputVariables;
            const result = outputVariables.find(v => v.name === 'OutputCaseId');
            console.log('Case created:', result.value);
        }
    }
}

// LWC template:
<template>
    <lightning-flow 
        flow-api-name="Case_Creation_Wizard"
        onstatuschange={handleFlowStatusChange}>
    </lightning-flow>
</template>

// Method 2: Pass data INTO flow from LWC
// Set flow input variables:
<lightning-flow 
    flow-api-name="Case_Wizard"
    flow-input-variables={inputVariables}>
</lightning-flow>

get inputVariables() {
    return [
        { name: 'recordId', type: 'String', value: this.recordId },
        { name: 'caseType', type: 'String', value: 'Initial' }
    ];
}
```

---

## Q7: Flow for Large Number of Records — Considerations

```
FLOW vs APEX for large datasets:
  Record-Triggered Flow: triggered per RECORD (not per batch)
    → 200 records saved → 200 flow invocations? NO
    → Salesforce batches: 200 records per transaction, flow uses bulkification
    → BUT: Flow has governor limits too (not as flexible as Apex)
  
  Schedule-Triggered Flow:
    → Can process a collection of records
    → But limited batch size (2,000 records per execution)
    → For > 2,000: Apex Batch recommended
  
  FOR LARGE VOLUMES (>2,000 records):
    Use Apex Batch (not Flow)
    Flow is not designed for high-volume batch processing
    
  GOVERNOR LIMIT CONCERN in Flows:
    Each record-triggered flow execution shares limits with triggers
    Complex flows with many DML/SOQL = may hit limits on bulk operations
    Solution: Move complex logic to Apex (via Apex Action), simpler in flow
    
  RULE: If flow is processing 200+ records with complex logic → move to Apex Batch
```

---

## Q8: Avoid Recursion in Record-Triggered Flows

```
RECURSION SCENARIO:
  Flow fires on Case update → Flow updates Case's related Contact
  Contact update triggers Contact flow → Contact flow updates Case
  Case update triggers Case flow AGAIN → infinite loop
  
SOLUTIONS:
  1. ENTRY CONDITIONS: add condition "RecordWasChanged to match criteria"
     Use "Only when a record is UPDATED to meet condition requirements"
     → If condition already met, flow doesn't re-fire ✅
  
  2. CUSTOM FIELD FLAG:
     Add Flow_Executed__c (Checkbox) to Case
     Flow entry condition: Flow_Executed__c = FALSE
     First action: Set Flow_Executed__c = TRUE (before-save)
     → Second execution: Flow_Executed__c = TRUE → entry condition fails → skipped ✅
  
  3. CHANGED FIELD CHECK:
     $Record.Status != $Record__Prior.Status
     → Flow only executes when Status ACTUALLY changes, not on every save
  
  4. MAX EXECUTIONS:
     Salesforce allows max 10 re-executions of same flow per transaction
     (not infinite — but 10 is still bad for performance)
```

---

## Revision Notes

```
FLOW DEEP KEY POINTS
─────────────────────
5 types (from Q26 — not repeated here)

BEFORE-SAVE vs AFTER-SAVE
──────────────────────────
Before-Save: modify record fields, runs between before trigger and validation
After-Save: create/update related records, runs after workflow/triggers

GOVERNOR LIMITS IN FLOWS
─────────────────────────
Before-Save: shares transaction limits with triggers
After-Save: separate sub-transaction limits
Schedule-Triggered: max 2,000 records per batch

FAULT HANDLING
──────────────
Every DML element has ⚡ fault connector
{!$Flow.FaultMessage} = error message
Always add fault path to production flows!
Default fault = generic error page (bad UX)

RECURSION PREVENTION
──────────────────────
Entry condition: "Only when record changes to meet criteria"
Custom flag field: set to TRUE on first execution
Changed check: $Record.Field != $Record__Prior.Field

FLOW vs APEX
─────────────
Flow: simple, admin-maintainable, < 2,000 records
Apex: complex logic, large volume, integrations
Hybrid: Flow orchestrates + Apex Action for complex parts

LWC + Flow Communication
─────────────────────────
<lightning-flow> component
onstatuschange event → event.detail.outputVariables

YOUR PROJECT
────────────
WorkflowConfigurationInstallHandler.cls — flow config setup
LocalWorkflowConfigurationInstallHandler.cls — local configs
CSR_Form_Rule__mdt — metadata-driven form rules (config for flow behavior)
@InvocableMethod bridge from Flow to complex Apex
```
