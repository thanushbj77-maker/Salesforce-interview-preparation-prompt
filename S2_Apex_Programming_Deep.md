# 📘 Section 2: Apex Programming — Deep Dive

> **Experience Level:** 4.4–5 Years | **Skips:** Basic Apex intro already in Q14–Q16

---

## Q1: Key Differences Between Apex and Java

| Feature | Apex | Java |
|---------|------|------|
| Runs on | Salesforce multi-tenant cloud | JVM (any server) |
| Governor limits | ✅ Yes (SOQL, DML, CPU) | ❌ No |
| Database built-in | ✅ SOQL inline | ❌ JDBC/JPA |
| Null safety | Variables default to null | Same |
| Access modifiers | private, public, global, protected | private, package, protected, public |
| Interfaces | Yes | Yes |
| Generics | No (typed collections) | Yes |
| Inner classes | Yes (not static nested) | Yes (static nested + inner) |
| Compilation | Server-side, saved to org | Local |
| Test framework | @isTest (built-in) | JUnit (separate) |
| `global` keyword | ✅ (cross-package access) | ❌ |
| Deployment | Metadata API, SFDX | JAR, Maven, Gradle |

---

## Q2: Data Types in Apex

```apex
// PRIMITIVES
Integer count = 10;
Long bigNum = 123456789L;
Double rate = 1.5;
Decimal price = 99.99;         // Use for money (not Double — precision)
String name = 'CSR-2024-001';
Boolean isActive = true;
Date today = Date.today();
DateTime now = DateTime.now();
Blob data = Blob.valueOf('encoded');
ID recordId = '0015e00000xxxxx';

// SOBJECT
Case c = new Case(Status = 'New');
SObject generic = c;           // Generic SObject — dynamic field access

// COLLECTIONS
List<Case> cases = new List<Case>();
Set<Id> caseIds = new Set<Id>();
Map<Id, Case> caseMap = new Map<Id, Case>([SELECT Id FROM Case]);

// USER-DEFINED (Apex class)
CSRResult result = new CSRResult();
```

---

## Q3: List vs Set vs Map — When to Use Each

```apex
// LIST: ordered, allows duplicates, index access
List<String> statuses = new List<String>{'New', 'Open', 'Closed', 'New'};
// Use: preserve order, allow duplicates, iterate by index

// SET: unordered, NO duplicates, fast lookup (O(1))
Set<Id> caseIds = new Set<Id>();
caseIds.add(c.Id);  // Duplicates silently ignored
// Use: collect unique IDs for SOQL IN clause, deduplication

// MAP: key-value pairs, fast lookup by key (O(1))
Map<Id, Case> caseMap = new Map<Id, Case>(
    [SELECT Id, Status FROM Case WHERE Id IN :caseIds]
);
Case c = caseMap.get(someId);  // O(1) lookup
// Use: lookup record by ID, group records by field value

// PATTERN: Collect IDs in Set → query → put in Map → process
Set<Id> accountIds = new Set<Id>();
for (Case c : cases) { accountIds.add(c.AccountId); }
Map<Id, Account> accountMap = new Map<Id, Account>(
    [SELECT Id, Name FROM Account WHERE Id IN :accountIds]
);
for (Case c : cases) {
    Account acc = accountMap.get(c.AccountId);  // O(1), no SOQL in loop ✅
}
```

---

## Q4: `==` vs `.equals()` in Apex

```apex
// For PRIMITIVES and STRINGS: == works (value comparison)
String a = 'hello';
String b = 'HELLO';
System.assertEquals(true, a == b);    // ✅ TRUE — Apex String == is case-INSENSITIVE
System.assertEquals(true, a.equals(b)); // ❌ FALSE — .equals() is case-SENSITIVE

// For SOBJECTS: == compares by reference
Case c1 = new Case(Subject = 'Test');
Case c2 = new Case(Subject = 'Test');
System.assertEquals(false, c1 == c2);  // Different objects in heap

// Key insight:
// == on Strings is case-INSENSITIVE in Apex (unlike Java)
// Use .equalsIgnoreCase() to be explicit about intent
// Use == for ID comparisons (IDs are equal regardless of case)

// NULL SAFE:
String s = null;
Boolean result = s == null;      // ✅ safe
// s.equals('x')                // ❌ NullPointerException
```

---

## Q5: Static vs Instance Variables — When Static Causes Problems

```apex
public class TriggerHandler {
    // STATIC variable: shared across ALL instances in a transaction
    public static Boolean isRunning = false;  // Recursion flag
    
    // INSTANCE variable: separate per object instance
    public Integer processedCount = 0;
}

// PROBLEM with static variables:
// They persist for the ENTIRE transaction (all trigger executions)
// Use for: recursion prevention (intentional persistence)
// Problem: if you rely on static for config data, it won't reset between test methods
//           unless you explicitly null it

// In TriggerHandler.cls:
// static DISABLE_ALL_TRIGGERS — if true, blocks all trigger logic this transaction
// static Set<String> bypassedHandlers — handlers to skip this transaction
// These are INTENTIONALLY static for cross-object recursion prevention
```

---

## Q6: Access Modifiers

```apex
private:   // This class only
public:    // Any Apex in same namespace/package
protected: // This class + subclasses (only in virtual/abstract)
global:    // Any Apex in ANY namespace (required for managed package APIs)

// @NamespaceAccessible:
// Makes a public member accessible from OTHER namespaces
// Used in DIVPBASE package so namespace_tivpcore can call it

// Example from your project:
@NamespaceAccessible
public inherited sharing class RestUtility {
    @NamespaceAccessible
    public static Boolean skipLogCapture = false;
}
```

---

## Q7: `with sharing` vs `without sharing` vs `inherited sharing`

```apex
// WITH SHARING: enforces running user's sharing rules
// → User only sees records they have access to
// → DEFAULT choice for all production code

public with sharing class CSRService { }  // ← Your standard pattern

// WITHOUT SHARING: bypasses sharing rules
// → Sees ALL records regardless of user's access
// → Required for: system operations, admin-only batch, cross-user logic

public without sharing class SystemMaintenanceService { }

// INHERITED SHARING: inherits the calling context's sharing
// → If called from with-sharing class → enforces sharing
// → If called from without-sharing class → bypasses sharing
// → If called from anonymous apex → with sharing behavior

public inherited sharing class PlatformEventsFactory { }  // ← Your project pattern

// When to use inherited sharing:
// Utility classes called from both contexts
// You want the CALLER to decide the sharing enforcement

// IMPORTANT: "without sharing" does NOT bypass FLS (field-level security)
// You still need Security.stripInaccessible() or WITH USER_MODE for FLS
```

---

## Q8: Savepoints and Rollback

```apex
// Savepoint: marks a point in transaction you can rollback to
// Useful for: atomic operations — if step 3 fails, undo steps 1 and 2

// From BusinessUnitService.cls pattern:
Savepoint sp = Database.setSavepoint();
try {
    insert roles;           // Step 1
    insert publicGroups;    // Step 2
    insert queues;          // Step 3
    // If any step throws, catch and rollback ALL
} catch (Exception e) {
    Database.rollback(sp);  // Undoes all DML since savepoint
    throw new ApplicationException('BU creation failed: ' + e.getMessage());
}

// LIMITS:
// Max 5 savepoints per transaction
// Rollback does NOT decrement DML governor limit counter
// (you've still used those DML operations, just data is reversed)
// DOES release DML row count toward limit

// IMPORTANT: Savepoints across async boundaries don't work
// (each @future / Queueable execute() is its own transaction)
```

---

## Q9: `Database.insert(records, false)` vs `insert records`

```apex
// insert records; (or Database.insert(records, true))
// → ALL OR NOTHING: if any record fails, ENTIRE operation rolls back
// → Throws DmlException on failure

// Database.insert(records, false)
// → PARTIAL SUCCESS: successful records commit, failures reported
// → Returns List<Database.SaveResult>
// → Does NOT throw exception — check results manually

List<Database.SaveResult> results = Database.insert(caseList, false);
for (Database.SaveResult result : results) {
    if (!result.isSuccess()) {
        for (Database.Error err : result.getErrors()) {
            System.debug('Failed: ' + err.getMessage() + ' on fields: ' + err.getFields());
            // Log error, notify, exclude from success list
        }
    }
}

// When to use partial success (false):
// Bulk imports where some records may be invalid
// Integration endpoints where you want to commit valid records
// Batch Apex where you don't want one bad record to fail the chunk

// In your project: CSRCaseCopyBatch uses partial success pattern
// to report failures without rolling back successful copies
```

---

## Q10: `addError()` vs Throwing an Exception

```apex
// addError() — used in BEFORE triggers to prevent DML and show user-friendly error
trigger CaseTrigger on Case (before insert) {
    for (Case c : Trigger.new) {
        if (c.Status == null) {
            c.addError('Status is required');   // Prevents save, shows in UI
            // Can also do: c.Status.addError('Status is required'); (field-level)
        }
    }
}
// addError: shows validation message in Salesforce UI
// Record is NOT saved. Transaction does NOT throw exception to caller (UI shows gracefully)

// throw new DmlException() — escalates to calling code
// Use in service layer when you need programmatic callers to handle the error
public class CSRService {
    public void createCase(Case c) {
        if (c.Status == null) {
            throw new ApplicationException('Status is required');
            // Caller must catch and handle
        }
    }
}

// When to use which:
// addError(): trigger validation, show error in UI
// throw Exception: service layer, programmatic callers, complex error handling
```

---

## Q11: Custom Exceptions

```apex
// WHY custom exceptions:
// Catch SPECIFIC exceptions differently from DmlException, QueryException
// Provide meaningful error types for callers

// Define:
public class CSRApplicationException extends Exception {}
public class CSRValidationException extends Exception {
    private List<String> validationErrors;
    
    public CSRValidationException(List<String> errors) {
        this('Validation failed: ' + String.join(errors, '; '));
        this.validationErrors = errors;
    }
    
    public List<String> getValidationErrors() {
        return validationErrors;
    }
}

// Use:
try {
    throw new CSRValidationException(new List<String>{'Patient age required', 'Onset date required'});
} catch (CSRValidationException e) {
    // Handle validation specifically
    for (String error : e.getValidationErrors()) {
        System.debug(error);
    }
} catch (Exception e) {
    // Handle everything else
}
```

---

## Q12: Transient vs Static Variables (Visualforce Context)

```apex
// In Visualforce controllers:
public class MyController {
    
    // STATIC: persists for the entire transaction (single request)
    // Shared across all instances in that transaction
    
    // TRANSIENT: NOT stored in View State
    // Recalculated on each page request
    // Use for: large objects, things that shouldn't serialize
    
    public transient List<Case> cases { get; set; }  // Not in view state
    
    // View State limit: 170 KB
    // Mark large data as transient to stay under limit
}

// In Apex general context:
// static variables persist for the ENTIRE transaction
// instance variables are per-object lifetime
// In Batch Apex: static resets each execute() UNLESS Database.Stateful
```

---

## Q13: Structure Apex Classes — Business Logic, Selector, Service

```
RECOMMENDED LAYER PATTERN
──────────────────────────
Trigger → TriggerHandler → Service → Selector → Database
                                 ↘ Utility/Helper
                                 ↘ Async (Queue/Batch)

TriggerHandler:
  → Routes trigger events (beforeInsert, afterUpdate, etc.)
  → NO business logic
  → Calls Service methods

Service Layer (CSRService.cls):
  → Business logic
  → Orchestration
  → Calls Selector for SOQL

Selector Layer (SimpleQuery / CSR*Selector):
  → All SOQL queries
  → Reusable, testable query methods
  → with sharing enforcement

Utility/Helper:
  → Static helper methods (parsing, formatting)
  → No SOQL, no DML

Domain Layer (optional):
  → Record-level logic (validate, transform before DML)
  → Equivalent to Domain classes in FFLib

Your project follows this:
  TriggerHandler.cls → CaseTriggerHandler.cls → CSRService.cls → SimpleQuery.cls
```

---

## Revision Notes

```
APEX DEEP KEY POINTS
─────────────────────
== vs .equals(): String == is case-INSENSITIVE in Apex

COLLECTIONS
────────────
List: ordered, duplicates allowed → preserve order
Set: unordered, unique → collect IDs for IN queries
Map: key-value, O(1) lookup → lookup record by ID

SHARING MODES
─────────────
with sharing → enforce user's sharing (default)
without sharing → bypass sharing (admin/system ops)
inherited sharing → inherit caller's context (utility classes)

DATABASE.INSERT FALSE
──────────────────────
Partial success → returns List<SaveResult>
Doesn't throw → check each result.isSuccess()
Use for: bulk imports, batch, integration

SAVEPOINT
─────────
Database.setSavepoint() → Database.rollback(sp)
Max 5 per transaction
Doesn't refund DML limit count

CUSTOM EXCEPTION
────────────────
public class MyException extends Exception {}
Allows specific catch handling

YOUR PROJECT
────────────
BusinessUnitService.cls — Database.setSavepoint() pattern
PlatformEventsFactory — inherited sharing
CSRService.cls — service layer
SimpleQuery.cls — selector layer
TriggerHandler.cls — with sharing global virtual
CaseTriggerHandler — handler layer
```
