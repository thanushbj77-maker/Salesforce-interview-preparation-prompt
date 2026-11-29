# 🎯 Question 39: What are Best Practices in Salesforce Development?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"Salesforce development best practices cover code quality, security, performance, testing, and architecture. The key ones are: one trigger per object using handler classes, bulkified code (never SOQL or DML in loops), `with sharing` by default, 90%+ test coverage with meaningful assertions, Custom Metadata for configuration over hardcoded values, Named Credentials for integrations, and async Apex for heavy processing. Our project demonstrates all of these — single-trigger-per-object pattern, `TriggerHandler` base class, `SimpleQuery` for centralized SOQL, `CSRCaseCopyBatch` for bulk operations, 26 permission sets for fine-grained security, and Named Credentials for 5 Mulesoft environments."*

---

## 2️⃣ Best Practices by Category

### Apex Development

```apex
// ✅ 1. One trigger per object
trigger CSR on Case (before insert, before update, after insert, after update) {
    new CaseTriggerHandler().run();
}

// ✅ 2. Never SOQL in loops — use collections
Map<Id, Account> accountMap = new Map<Id, Account>(
    [SELECT Id, Name FROM Account WHERE Id IN :accountIds]
);

// ✅ 3. Never DML in loops — collect then operate
List<Case> toUpdate = new List<Case>();
for (Case c : cases) {
    c.Status = 'Processed';
    toUpdate.add(c);
}
update toUpdate;

// ✅ 4. with sharing by default
public with sharing class MyService { }

// ✅ 5. Meaningful exception handling
try {
    // ... operation
} catch (DmlException e) {
    Logger.error('DML failed: ' + e.getMessage());
    throw new ApplicationException('Failed to process case: ' + e.getMessage());
}

// ✅ 6. No hardcoded IDs — use Custom Metadata or labels
String status = CSR_Status_Configuration__mdt.getInstance('Active').Status__c;
```

### Security Best Practices

```apex
// ✅ FLS enforcement
List<Case> cases = [SELECT Id FROM Case WITH USER_MODE];

// ✅ Security.stripInaccessible for DML
SObjectAccessDecision decision = Security.stripInaccessible(
    AccessType.CREATABLE, recordsToInsert
);
insert decision.getRecords();

// ✅ Avoid SOQL injection
String safeInput = String.escapeSingleQuotes(userInput);
String query = 'SELECT Id FROM Case WHERE Name = \'' + safeInput + '\'';
// Better: use bind variables
List<Case> cases = [SELECT Id FROM Case WHERE Name = :userInput];
```

### Testing Best Practices

```apex
// ✅ Test isolation — no SeeAllData
@IsTest(SeeAllData=false)

// ✅ Test Data Factory
@TestSetup
static void setupTestData() {
    TestDataFactory.createCases(200);  // Bulk test with 200 records
}

// ✅ Assert, don't just run
System.assertEquals(expected, actual, 'Error message describing what failed');
System.assertNotEquals(null, result, 'Result should not be null');

// ✅ Test governor limits
Test.startTest();
// ... execute code
Test.stopTest();  // Flushes async operations (@future, Queueable, Batch)
```

---

## 3️⃣ Project Best Practices Demonstrated

### 1. TriggerHandler Pattern

```apex
// CaseTriggerHandler.cls — extends TriggerHandler
public class CaseTriggerHandler extends TriggerHandler {
    
    // Recursion prevention (LoopCount = 5 max)
    // Bypass via Custom Setting
    // Separation of concerns — handler calls service
    
    protected override void beforeInsert() {
        new CaseService().processNewCases(Trigger.new);
    }
    
    protected override void afterUpdate() {
        new CaseService().processUpdates(Trigger.new, Trigger.oldMap);
    }
}
```

### 2. Service Layer Separation

```
Trigger → Handler → Service → Selector (SimpleQuery) → Database
                 ↘ async (Queueable/Batch) ↗
```

### 3. Configuration Over Hardcoding

```apex
// ✅ Rules from Custom Metadata (CSR_Form_Rule__mdt)
// ✅ Status config from DIVPBASE__CSR_Status_Configuration__mdt
// ✅ Navigation from DIVPBASE__CSR_Navigation_Configuration__mdt
// ✅ Trigger bypass from CSR_Automation_Configuration__c (Custom Setting)
// ✅ 5 Named Credentials for different environments
```

### 4. `Database.Savepoint` for Atomic Operations

```apex
// BusinessUnitService.cls
Savepoint sp = Database.setSavepoint();
try {
    insert roles;
    insert publicGroups;
    insert queues;
} catch (Exception e) {
    Database.rollback(sp);
    throw e;
}
```

---

## 4️⃣ Complete Best Practices Checklist

| Category | Best Practice |
|---------|---------------|
| Triggers | 1 trigger per object, handler class, recursion prevention |
| SOQL | Never in loops, selective, only needed fields, WITH USER_MODE |
| DML | Never in loops, bulkify, Database.SavePoint for rollback |
| Security | with sharing, Security.stripInaccessible, Named Credentials |
| Config | Custom Metadata for rules, Custom Settings for flags |
| Async | Batch for large volumes, Queueable for chaining |
| Testing | 90%+, mock callouts, TestDataFactory, no SeeAllData |
| Error | Meaningful messages, logging, don't swallow exceptions |
| Naming | Descriptive class/method names, follow Salesforce conventions |
| Comments | ApexDoc style, explain WHY not WHAT |

---

## 5️⃣ Revision Notes

```
TOP 10 SALESFORCE BEST PRACTICES
──────────────────────────────────
1. One trigger per object + handler class
2. NO SOQL in loops (use Map collection pattern)
3. NO DML in loops (collect then operate)
4. with sharing by default
5. Security.stripInaccessible() or WITH USER_MODE for FLS
6. Named Credentials (never hardcode URLs/secrets)
7. Custom Metadata for config (deployable)
8. 90%+ test coverage, meaningful assertions
9. Async (Batch/Queueable) for large data processing
10. Savepoint for atomic multi-step DML

YOUR PROJECT DEMONSTRATES
──────────────────────────
• TriggerHandler base class — recursion prevention, bypass
• CaseTriggerHandler — clean separation of concerns
• SimpleQuery.cls — centralized, optimized SOQL layer
• CSRCaseCopyBatch — proper bulk processing
• BusinessUnitService — Database.setSavepoint()
• CSRStatusConfigurationMdtService — config from CMT
• 26 Permission Sets — fine-grained security
• 5 Named Credentials for Mulesoft integration
```
