# 🎯 Question 26 & 27: What is Salesforce Flow? Types of Flows? Process Builder vs Flow?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"Salesforce Flow is the declarative automation tool — it lets admins and developers build complex business logic without writing Apex code, using a visual canvas of elements: Get Records, Create Records, Decision, Loop, etc. There are 5 types: Screen Flow (user-facing), Record-Triggered Flow (replaces Workflow/Process Builder), Schedule-Triggered Flow, Autolaunched Flow (called from Apex/Flow), and Platform Event-Triggered Flow. Process Builder is older and being retired — Salesforce recommends migrating everything to Flow. In our project, we use Flows for workflow state management, configured through Custom Metadata Types."*

---

## 2️⃣ Concept Explanation

### 5 Types of Salesforce Flows

| Type | Trigger | UI? | Use Case |
|------|---------|-----|---------|
| **Screen Flow** | User action | ✅ Yes | Guided data entry, wizards |
| **Record-Triggered Flow** | Record DML | ❌ No | Replace Workflow, Process Builder |
| **Schedule-Triggered Flow** | Date/Time schedule | ❌ No | Regular batch processing |
| **Autolaunched Flow** | Apex/Flow/API call | ❌ No | Called from code or other flows |
| **Platform Event-Triggered** | Platform Event received | ❌ No | Event-driven automation |

### Flow Elements

| Element | Purpose |
|---------|---------|
| **Get Records** | SOQL query |
| **Create Records** | Insert records |
| **Update Records** | Update records |
| **Delete Records** | Delete records |
| **Decision** | if/else branching |
| **Loop** | Iterate over collections |
| **Assignment** | Set/modify variables |
| **Screen** | UI elements (Screen Flow only) |
| **Subflow** | Call another flow |
| **Apex Action** | Call @InvocableMethod |
| **Wait** | Time-based pause |
| **Send Email** | Email alerts |
| **Custom Notification** | Bell notifications |

### Record-Triggered Flow (Most Important)

```
Trigger: Before/After Record Save OR Before Delete
Entry criteria: Conditions on record fields
Actions:
  - Immediate: Run when record saves
  - Scheduled: Run at a scheduled time
  - Scheduled based on paths: Run when condition met after delay
```

### Process Builder (Legacy) vs Flow

| Feature | Process Builder | Flow |
|---------|----------------|------|
| Status | ⚠️ Being retired | ✅ Active development |
| Complexity | Simple | Complex (loops, decisions) |
| Subflows | ❌ | ✅ |
| DML operations | Insert only | Full CRUD |
| UI elements | ❌ | ✅ (Screen Flow) |
| Performance | Slower | Faster |
| Recommendation | Migrate to Flow | Use this ✅ |

> **Salesforce officially announced Process Builder retirement.** Migrate all Process Builder logic to Record-Triggered Flows.

---

## 3️⃣ Project Implementation

### Flow in `WorkflowConfigurationInstallHandler`

```apex
// Flows configured via Custom Metadata
// WorkflowConfigurationInstallHandler.cls — installs default flow configs
// LocalWorkflowConfigurationInstallHandler.cls — local workflow configs
```

Your project uses Custom Metadata Types to configure workflow rules that drive Flow behavior — this is the **Configuration as Metadata** pattern where Flow behavior is controlled by CMT records rather than hardcoded logic.

### `@InvocableMethod` — Apex Called by Flow

```apex
// Flow can call Apex via @InvocableMethod
// Your project likely has these for complex operations Flow can't handle
@InvocableMethod(label='Close Case' description='Closes a case safety report')
public static List<Result> closeCase(List<Id> caseIds) {
    // ... Apex logic called by Flow
}
```

---

## 4️⃣ Flow vs Apex Decision Guide

| Scenario | Use |
|---------|-----|
| Simple field update on record save | Record-Triggered Flow |
| Complex multi-object processing | Apex Trigger |
| User wizard/guided input | Screen Flow |
| Complex conditions with loops | Apex |
| Email on record change | Record-Triggered Flow |
| Cross-object updates | Flow (simple) or Apex (complex) |
| Large volume (1000s of records) | Apex Batch |

---

## 5️⃣ Revision Notes

```
SALESFORCE FLOW
───────────────
5 types:
1. Screen Flow         — UI wizard
2. Record-Triggered    — DML events (replace Workflow/PB)
3. Schedule-Triggered  — time-based
4. Autolaunched        — called from Apex/Flow
5. Platform Event-Triggered — event-driven

RECORD-TRIGGERED FLOW TIMING
──────────────────────────────
Before Save: modify record fields (like before trigger)
After Save: create/update related records (like after trigger)
Before Delete: pre-delete logic

PROCESS BUILDER
───────────────
• Legacy — being retired
• Migrate to Record-Triggered Flow
• Only insert, can't loop, slower

FLOW vs APEX
─────────────
Flow: simple automation, no governor limit awareness needed
Apex: complex logic, large volumes, integrations

YOUR PROJECT
────────────
• WorkflowConfigurationInstallHandler.cls — flow config setup
• LocalWorkflowConfigurationInstallHandler.cls — local configs  
• Custom Metadata drives flow behavior (CSR_Form_Rule__mdt)
• @InvocableMethod — bridge from Flow to Apex
```
