# 🎯 Question 28: What is Approval Process?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"An Approval Process is a declarative Salesforce feature for routing records through one or more steps for formal approval. It defines who can approve (a specific user, their manager, a queue, or a formula), what happens when approved or rejected (field updates, emails, tasks), and what the entry criteria is. In our pharma project, approval processes are relevant for case closure authorization — before a Case Safety Report can be finalized, it may need sign-off from a medical director or regulatory reviewer. These are typically triggered by status changes and can be initiated manually or programmatically via `Approval.ProcessSubmitRequest`."*

---

## 2️⃣ Concept Explanation

### Approval Process Components

```
Entry Criteria → Initial Submission Actions → Approval Steps → Final Actions

Step 1: Assign to Medical Director
  → Approved → Step 2: Assign to Regulatory Head
  → Rejected → Send back to submitter with comments
  
Step 2: Regulatory Head
  → Approved → Final Approval Actions (field update: Status = Approved)
  → Rejected → Final Rejection Actions (field update: Status = Rejected)
```

### Key Elements

| Element | Description |
|---------|-------------|
| **Entry Criteria** | Conditions record must meet to enter approval |
| **Initial Submission Actions** | Happen when submitted (field updates, email) |
| **Approval Steps** | Who approves, in what order |
| **Approval Actions** | Actions when each step approved |
| **Rejection Actions** | Actions when rejected |
| **Recall Actions** | Actions when submitter recalls |
| **Final Approval Actions** | After all steps approved |
| **Final Rejection Actions** | After any step rejected |

### Programmatic Approval via Apex

```apex
// Submit for Approval
Approval.ProcessSubmitRequest req = new Approval.ProcessSubmitRequest();
req.setObjectId(caseId);
req.setSubmitterId(UserInfo.getUserId());
req.setProcessDefinitionNameOrId('Case_Approval_Process');
req.setSkipEntryCriteria(false);
req.setComments('Submitting case for final approval');

Approval.ProcessResult result = Approval.process(req);
System.debug('Success: ' + result.isSuccess());
System.debug('Instance ID: ' + result.getInstanceId());

// Approve a step
Approval.ProcessWorkitemRequest approveReq = new Approval.ProcessWorkitemRequest();
approveReq.setAction('Approve');
approveReq.setComments('Approved by medical director');
approveReq.setWorkitemId(workItemId);
Approval.ProcessResult approveResult = Approval.process(approveReq);
```

---

## 3️⃣ Pharma Safety Context

In a pharmacovigilance application:
- Cases require medical director sign-off before regulatory submission
- Programmatic submission triggered when case reaches "Pending Approval" status
- Approval/Rejection updates case status and notifies submitter via Platform Events

---

## 4️⃣ Revision Notes

```
APPROVAL PROCESS
─────────────────
• Declarative multi-step approval workflow
• Approvers: User, Manager, Queue, Formula
• Actions: Field Update, Email, Task, Outbound Message
• Programmatic: Approval.ProcessSubmitRequest, Approval.process()

KEY APEX CLASSES
────────────────
Approval.ProcessSubmitRequest — submit for approval
Approval.ProcessWorkitemRequest — approve/reject/recall
Approval.process(request) — execute approval action
ProcessInstance, ProcessInstanceWorkitem — query approval state

RECALL vs REJECT
────────────────
Recall: submitter takes back (before any approval)
Reject: approver rejects (goes to rejection actions)
```
