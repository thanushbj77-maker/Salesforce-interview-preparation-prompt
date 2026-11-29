# 🎯 Question 23: What is a Future Method? When Should You Use It?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"A `@future` method is an Apex method that runs asynchronously in its own transaction after the current transaction completes. It's the simplest async Apex — good for one-off async operations like making a callout after DML or sending notifications. The restrictions are: must be static, must return void, and can only accept primitive types as parameters. In our project, `MedicalReviewExportPdfFuture` uses `@future` to publish a Platform Event that triggers PDF generation after the main request is processed."*

---

## 2️⃣ Concept Explanation

### `@future` Syntax

```apex
public class MyClass {
    
    // Basic @future method
    @future
    public static void sendNotification(Id caseId, String message) {
        // Runs in separate async transaction
        // Fresh governor limits (200 SOQL, 60,000ms CPU, 12MB heap)
    }
    
    // @future with callout — allows HTTP callouts
    @future(callout=true)
    public static void callExternalAPI(String endpoint, String payload) {
        HttpRequest req = new HttpRequest();
        req.setEndpoint(endpoint);
        // ... make callout
    }
}
```

### Rules / Restrictions

| Rule | Detail |
|------|--------|
| **Must be static** | Cannot be instance method |
| **Must return void** | Cannot return a value |
| **Parameters** | Only primitives, `String`, `Id`, `List<primitive>`, `Set<primitive>` |
| **No SObject params** | Cannot pass `List<Case>` — pass `List<Id>` and re-query |
| **No @future from @future** | Cannot chain future methods |
| **Limit per transaction** | 50 future calls |
| **Cannot be tested synchronously** | Must use `Test.startTest()` / `Test.stopTest()` |

### When to Use `@future`

| Scenario | Use `@future`? |
|---------|---------------|
| HTTP callout after DML | ✅ Yes (`@future(callout=true)`) |
| Simple one-off async (no chaining needed) | ✅ Yes |
| Need to chain to another async | ❌ Use Queueable |
| Need to pass SObject parameters | ❌ Use Queueable |
| Need to track job status | ❌ Use Queueable |
| Mixed DML (Standard + Setup objects) | ✅ Yes |

### `@future` vs Queueable

| Feature | `@future` | Queueable |
|---------|----------|-----------|
| Chaining | ❌ No | ✅ Yes (System.enqueueJob) |
| SObject params | ❌ No | ✅ Yes |
| Callouts | ✅ (callout=true) | ✅ (AllowsCallouts) |
| Job ID | ❌ No | ✅ Yes |
| Monitor in Setup | ❌ No | ✅ Yes |
| Recommended for new code | ❌ | ✅ |

---

## 3️⃣ Project Implementation

### `MedicalReviewExportPdfFuture.cls`

```apex
public class MedicalReviewExportPdfFuture {
    
    @future  // ← Runs asynchronously after current transaction
    public static void generate(
        String requestId,     // ← Only primitives allowed
        String caseNumber,
        String caseIdValue,
        String requesterIdValue
    ) {
        // Create Platform Event to trigger PDF generation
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

**Why `@future` here (not Queueable)?**
- Simple one-off operation — no chaining needed
- Lightweight — just creates a Platform Event
- No SObject params needed — primitives suffice
- Called from a context after DML, so needs async execution

**Other `@future` in project:**
- `CSRService.cls` (line 743) — specific async operation
- `CSRLocalHierarchyQueueable.cls` (line 8) — `@Future` annotation variant
- `MedicalReviewExportPdfCallout.cls` — `@future(callout=true)` for HTTP

---

## 4️⃣ Common Use Case — Mixed DML

```apex
// Mixed DML problem:
// You can't insert a standard object AND a setup object in the same transaction
// (e.g., insert Account + insert PermissionSetAssignment)
// Solution: Use @future for one of them

public class UserSetupService {
    
    public static void createUserAndAssignPerms(User newUser, Id permSetId) {
        insert newUser;  // Standard DML
        // Cannot do: insert PermissionSetAssignment here (mixed DML error)
        assignPermissionSet(newUser.Id, permSetId);  // Call @future instead
    }
    
    @future
    public static void assignPermissionSet(Id userId, Id permSetId) {
        // Runs in separate transaction — no mixed DML issue
        insert new PermissionSetAssignment(
            AssigneeId = userId,
            PermissionSetId = permSetId
        );
    }
}
```

---

## 5️⃣ Revision Notes

```
@FUTURE METHOD
──────────────
• Runs async in separate transaction after current completes
• Must be: static, void return, primitive params only
• @future(callout=true) for HTTP callouts
• No chaining, no SObject params, no return value
• Limit: 50 per transaction

USE WHEN
────────
• HTTP callout after DML (simplest solution)
• Mixed DML (standard + setup objects)
• One-off async (no chaining needed)
• Don't need job ID or monitoring

YOUR PROJECT
────────────
• MedicalReviewExportPdfFuture.cls — @future publishes Platform Event
• MedicalReviewExportPdfCallout.cls — @future(callout=true) for HTTP
• CSRService.cls (line 743) — @future for specific async op
```
