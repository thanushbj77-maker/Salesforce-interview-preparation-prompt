# 🎯 Question 17: What are SOQL and SOSL? How are they Different?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"SOQL — Salesforce Object Query Language — is used to query records from a specific Salesforce object, similar to SQL's SELECT statement. SOSL — Salesforce Object Search Language — is used for full-text search across multiple objects at once. SOQL is for structured queries; SOSL is for text search. In our project, all queries go through a custom `SimpleQuery` utility class that wraps dynamic SOQL while enforcing sharing context and providing query building utilities."*

### 🔊 Detailed Answer (1–2 minutes)
> *"SOQL is the primary way to query data in Apex. It works on a single object at a time, supports parent-child and child-parent relationships, and allows filtering, ordering, grouping, and aggregation. The key difference from SQL is that SOQL doesn't support JOINs — instead, you traverse relationships: `SELECT Id, Account.Name FROM Contact` traverses Contact→Account.*
>
> *SOSL is for full-text searching. It searches across multiple objects simultaneously and matches any field that contains the search term — like a search engine. The result is a `List<List<SObject>>` grouped by object.*
>
> *When to use which: use SOQL when you know which object to query and need filtered results. Use SOSL when searching for a term across multiple objects or when you don't know which field contains the value.*
>
> *In our project, we have a `SimpleQuery` global utility class that provides a consistent, dynamic SOQL execution interface. It supports `with sharing` and `without sharing` contexts, includes query building for WHERE, ORDER BY, LIMIT, and subqueries, and prevents raw `Database.query()` calls scattered across the codebase."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 SOQL — Salesforce Object Query Language

```apex
// Basic SOQL
List<Case> cases = [SELECT Id, CaseNumber, Status FROM Case WHERE Status = 'Open'];

// Parent-to-child relationship (Case has Activities)
List<Case> casesWithActivities = [
    SELECT Id, CaseNumber,
    (SELECT Id, Subject FROM Activities)  // Child subquery
    FROM Case
    WHERE Status = 'Open'
];

// Child-to-parent relationship (Contact → Account)
List<Contact> contacts = [
    SELECT Id, Name, Account.Name, Account.Industry  // Parent traversal
    FROM Contact
    WHERE Account.Industry = 'Technology'
];

// Aggregate query
List<AggregateResult> results = [
    SELECT Status, COUNT(Id) total
    FROM Case
    GROUP BY Status
    HAVING COUNT(Id) > 5
];
```

**SOQL Operators:**
- Comparison: `=`, `!=`, `<`, `>`, `<=`, `>=`
- Text: `LIKE` (`%` wildcard), `NOT LIKE`
- Set: `IN`, `NOT IN`
- Null: `= null`, `!= null`
- Logical: `AND`, `OR`, `NOT`

---

### 📌 SOSL — Salesforce Object Search Language

```apex
// SOSL — search across multiple objects
List<List<SObject>> results = [
    FIND 'John Smith'
    IN ALL FIELDS
    RETURNING
        Contact(Id, Name, Phone),
        Lead(Id, Name, Email),
        Account(Id, Name)
    LIMIT 25
];

// Access results by object
List<Contact> contacts = (List<Contact>) results[0];
List<Lead> leads = (List<Lead>) results[1];
List<Account> accounts = (List<Account>) results[2];
```

**SOSL Search Groups:**
- `ALL FIELDS` — searches all fields
- `NAME FIELDS` — searches Name-type fields only
- `EMAIL FIELDS` — searches email fields
- `PHONE FIELDS` — searches phone fields

---

### 📌 SOQL vs SOSL — Full Comparison

| Feature | SOQL | SOSL |
|---------|------|------|
| **Purpose** | Query specific object | Full-text search |
| **Objects** | 1 object at a time | Multiple objects at once |
| **Result type** | `List<SObject>` | `List<List<SObject>>` |
| **Empty search** | ❌ No search term needed | ✅ Always needs search term |
| **Relationships** | ✅ Full relationship traversal | Limited |
| **Aggregate** | ✅ GROUP BY, HAVING | ❌ No aggregation |
| **DML equivalent** | SELECT only | No DML equivalent |
| **Governor Limits** | 100 per transaction | 20 per transaction |
| **Used for** | Specific filtered queries | Search bars, global search |
| **Performance** | Faster for indexed fields | Full-text index search |

---

### 📌 SOQL Best Practices

```apex
// ❌ BAD — SOQL in loop (governor limit violation)
for (Case c : cases) {
    List<Contact> contacts = [SELECT Id FROM Contact WHERE AccountId = :c.AccountId]; 
}

// ✅ GOOD — Collect IDs, single query outside loop
Set<Id> accountIds = new Set<Id>();
for (Case c : cases) {
    accountIds.add(c.AccountId);
}
Map<Id, Contact> contactMap = new Map<Id, Contact>(
    [SELECT Id, AccountId FROM Contact WHERE AccountId IN :accountIds]
);

// ✅ GOOD — Bind variables (not string concatenation)
List<Case> cases = [SELECT Id FROM Case WHERE Status = :statusFilter]; // Bind variable

// ❌ BAD — Potential SOQL injection
List<Case> cases = Database.query('SELECT Id FROM Case WHERE Status = \'' + status + '\'');

// ✅ GOOD — Escape user input in dynamic SOQL
List<Case> cases = Database.query('SELECT Id FROM Case WHERE Status = \'' 
    + String.escapeSingleQuotes(status) + '\'');
```

---

### 📌 SOQL Relationship Queries

```apex
// 1. Child-to-Parent (Lookup): Contact → Account
// Use dot notation: Relationship.Field
Contact c = [SELECT Id, Account.Name, Account.Industry FROM Contact LIMIT 1];
String accountName = c.Account.Name;

// 2. Parent-to-Child (Master-Detail or Lookup): Case → Activities
// Use subquery in SELECT: (SELECT ... FROM ChildRelationshipName)
Case caseWithActivities = [
    SELECT Id, CaseNumber,
    (SELECT Id, Subject, Status FROM Tasks WHERE Status = 'Open')
    FROM Case
    LIMIT 1
];
List<Task> tasks = caseWithActivities.Tasks;

// DIVPBASE namespace example from your project:
List<Case> csrWithPatients = [
    SELECT Id, CaseNumber,
    (SELECT Id, DIVPBASE__Age__c FROM DIVPBASE__CSR_Patients__r)
    FROM Case
    WHERE Status = 'Open'
];
```

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. `SimpleQuery` — Your Custom SOQL Abstraction

**File:** `force-app/main/default/classes/SimpleQuery.cls`

```apex
global class SimpleQuery {
    
    // Main query execution method
    global static List<SObject> execute(
        String objectApiName,     // e.g., 'Case'
        String fields,            // e.g., 'Id, Status, CaseNumber'
        String whereClause,       // e.g., 'Status = \'Open\'' (no WHERE keyword)
        String orderBy,           // e.g., 'CaseNumber DESC' (no ORDER BY keyword)
        Integer limitRecords,     // e.g., 50
        Boolean withoutSharing    // false = with sharing (default safe)
    ) {
        String soql = buildSoql(objectApiName, fields, whereClause, orderBy, limitRecords);
        if (withoutSharing) {
            return new WithoutSharingExecutor().run(soql);  // Bypass sharing
        } else {
            return new WithSharingExecutor().run(soql);     // Respect sharing ✅
        }
    }

    // Aggregate query support
    global static List<AggregateResult> executeAggregate(
        String objectApiName, String fields, String whereClause,
        String groupBy, String strHaving, String orderBy,
        Integer limitRecords, Boolean withoutSharing
    ) { ... }

    // Subquery builder
    global static String buildSubQuery(
        String objectApiName, String fields,
        String whereClause, String orderBy, Integer limitRecords
    ) {
        return '(' + buildSoql(objectApiName, fields, whereClause, orderBy, limitRecords) + ')';
    }
    
    // Data masking version (security-aware)
    @NamespaceAccessible
    public static List<SecureSObject> executeWithDataMasking(...) {
        List<SObject> resultList = execute(...);
        return (new DataMaskService()).applyDataMask(resultList, fields.split(','));
    }
}
```

**Usage pattern in project:**

```apex
// From CaseTriggerHandler or CaseSelector
List<Case> cases = (List<Case>) SimpleQuery.execute(
    'Case',
    'Id, CaseNumber, Status, DIVPBASE__Business_Unit__c',
    'Id IN (' + String.join(new List<String>(idSet), '\',\'') + ')',
    'CaseNumber ASC',
    200,
    false  // with sharing — users only see their cases
);
```

**Why `SimpleQuery` is a great architectural decision:**
1. **Centralized query control** — all queries go through one class
2. **Sharing enforcement** — explicit `withoutSharing` parameter forces developers to consciously decide
3. **Prevents scattered dynamic SOQL** — reduces SOQL injection risk
4. **Consistent query building** — WHERE/ORDER BY/LIMIT always formatted correctly
5. **Data masking integration** — `executeWithDataMasking` for PII fields
6. **Global accessibility** — works from dependent packages (`DIVPBASE.SimpleQuery.execute(...)`)

### B. SOQL in `CaseTriggerHandler`

```apex
// From beforeInsert method
protected override void beforeInsert() {
    List<Case> newCases = (List<Case>) Trigger.new;
    
    // SOQL outside loop ✅ — bulkified
    Set<Id> caseCategories = new Set<Id>();
    for (Case c : newCases) {
        if (c.DIVPBASE__Category__c != null) {
            caseCategories.add(c.DIVPBASE__Category__c);
        }
    }
    if (!caseCategories.isEmpty()) {
        // Single SOQL for all categories ✅
        List<DIVPBASE__Ref_Case_Category__c> cats = SimpleQuery.execute(
            'DIVPBASE__Ref_Case_Category__c', 
            'Id, DIVPBASE__Priority__c',
            'Id IN (...)',
            null, null, false
        );
    }
}
```

---

## 4️⃣ Real-Time Business Scenario

### SOQL for Case Safety Report Query

```apex
// Query case with entire hierarchy in one transaction
List<Case> csrWithAll = [
    SELECT Id, CaseNumber, Status,
    DIVPBASE__Report_Type__c,
    // Child relationship queries
    (SELECT Id, DIVPBASE__Age__c, DIVPBASE__Sex__c 
     FROM DIVPBASE__CSR_Patients__r 
     ORDER BY DIVPBASE__Age__c),
    (SELECT Id, DIVPBASE__Meddra_Term__c, DIVPBASE__Serious__c 
     FROM DIVPBASE__CSR_Reactions__r),
    (SELECT Id, DIVPBASE__Product_Name__c 
     FROM DIVPBASE__CSR_Products__r)
    FROM Case
    WHERE Id IN :caseIds
    AND Status != 'Closed'
];
// All related data loaded in ONE query — no loop queries!
```

### SOSL for Global Case Search

```apex
// Search "aspirin" across cases, products, and reactions
List<List<SObject>> searchResults = [
    FIND 'aspirin'
    IN ALL FIELDS
    RETURNING
        Case(Id, CaseNumber WHERE Status != 'Closed'),
        DIVPBASE__CSR_Product__c(Id, Name),
        DIVPBASE__CSR_Reaction__c(Id, DIVPBASE__Meddra_Term__c)
];
```

---

## 5️⃣ Technical Deep Dive

### SOQL for Loops (Batch-safe pattern)

```apex
// Use SOQL for-loop when processing millions of records
// Each chunk is released from heap after processing
for (List<Case> cases : [SELECT Id, Status FROM Case WHERE Status = 'Open']) {
    // Process chunk — heap is freed after each iteration
    for (Case c : cases) { process(c); }
}
// BUT: This still counts as 1 SOQL query limit!
// Use this in Batch Apex start() with QueryLocator instead
```

### Aggregate Functions

```apex
// COUNT, SUM, AVG, MIN, MAX
List<AggregateResult> results = [
    SELECT Status, 
           COUNT(Id) caseCount,
           COUNT_DISTINCT(DIVPBASE__Business_Unit__c) buCount
    FROM Case
    GROUP BY Status
    HAVING COUNT(Id) > 10
];

for (AggregateResult ar : results) {
    String status = (String) ar.get('Status');
    Integer count = (Integer) ar.get('caseCount');
}
```

---

## 6️⃣ Code Example

```apex
public with sharing class CaseSearchService {

    // SOQL — query specific cases
    public static List<Case> findCasesByStatus(String status, Integer maxResults) {
        if (String.isBlank(status)) return new List<Case>();
        
        return [
            SELECT Id, CaseNumber, Status, Subject, OwnerId,
            (SELECT Id, Subject FROM Tasks WHERE Status != 'Completed' LIMIT 5)
            FROM Case
            WHERE Status = :status   // Bind variable — no injection risk
            ORDER BY CaseNumber ASC
            LIMIT :maxResults
        ];
    }

    // SOSL — search term across multiple objects
    public static Map<String, List<SObject>> searchAcrossObjects(String searchTerm) {
        if (String.isBlank(searchTerm) || searchTerm.trim().length() < 2) {
            return new Map<String, List<SObject>>();
        }

        // Escape SOSL reserved chars: ? & | ! { } [ ] ( ) ^ ~ * : \ " ' + -
        String safeTerm = String.escapeSingleQuotes(searchTerm);

        List<List<SObject>> results = [
            FIND :safeTerm
            IN ALL FIELDS
            RETURNING
                Case(Id, CaseNumber, Subject),
                Contact(Id, Name, Email)
            LIMIT 25
        ];

        return new Map<String, List<SObject>>{
            'cases'    => results[0],
            'contacts' => results[1]
        };
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **What is SOQL?** | Salesforce Object Query Language — queries records from a specific SObject |
| 2 | **What is SOSL?** | Salesforce Object Search Language — full-text search across multiple objects |
| 3 | **What is the return type of SOSL?** | `List<List<SObject>>` — a list of lists, one per object in RETURNING clause |
| 4 | **What is a bind variable?** | Using `:variableName` in SOQL to reference an Apex variable safely (no injection) |
| 5 | **How do you traverse parent relationships in SOQL?** | Dot notation: `SELECT Account.Name FROM Contact` |
| 6 | **How do you query child records in SOQL?** | Subquery in SELECT: `(SELECT Id FROM Tasks)` using the child relationship name |
| 7 | **What is the SOQL query limit?** | 100 synchronous, 200 asynchronous per transaction |
| 8 | **What is dynamic SOQL?** | Building SOQL as a string and executing with `Database.query(String)` |
| 9 | **How do you prevent SOQL injection?** | Use bind variables (`:variable`) or `String.escapeSingleQuotes()` |
| 10 | **What does `WITH SECURITY_ENFORCED` do?** | Throws an exception if the user doesn't have FLS access to any queried field |
| 11 | **What is `Database.QueryLocator`?** | Used in Batch Apex `start()` to query up to 50M records for processing |
| 12 | **Can SOSL do DML?** | No — SOSL only searches/reads data |
| 13 | **What is `ALL ROWS` in SOQL?** | Queries deleted records too (from recycle bin) |
| 14 | **What is the SOSL limit per transaction?** | 20 SOSL queries per transaction |
| 15 | **What is aggregate query?** | SOQL with GROUP BY, HAVING, COUNT(), SUM() etc. Returns `List<AggregateResult>` |

---

## 9️⃣ Project-Based Interview Explanation

> *"Our project uses a custom `SimpleQuery` global class as the standard for all queries. It's a great architectural pattern — instead of `Database.query()` or inline SOQL scattered everywhere, all dynamic queries go through `SimpleQuery.execute()`. It has explicit `withoutSharing` boolean parameter, forcing every developer to consciously decide whether to bypass sharing or not.*
>
> *It also supports `executeAggregate` for grouped queries, `buildSubQuery` for embedding child subqueries, and `executeWithDataMasking` for PII-sensitive fields that need masking based on user permissions.*
>
> *In our `CaseTriggerHandler`, all SOQL is properly bulkified — we collect all IDs from `Trigger.new` first, then run a single query. We never run SOQL inside any loop. This is critical for large-volume imports where hundreds of cases might be inserted in one batch."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║           SOQL vs SOSL — REVISION NOTES                  ║
╚══════════════════════════════════════════════════════════╝

SOQL
─────
• SELECT fields FROM object WHERE ... ORDER BY ... LIMIT ...
• One object at a time + relationships
• Returns List<SObject>
• Limit: 100 sync, 200 async
• Use for: specific filtered data

SOSL
─────
• FIND 'term' IN GROUP RETURNING Object1(), Object2()
• Multiple objects at once
• Returns List<List<SObject>>
• Limit: 20 per transaction
• Use for: search bars, global text search

RELATIONSHIP SYNTAX
────────────────────
Parent→Child: SELECT Id, (SELECT Id FROM Tasks) FROM Case
Child→Parent: SELECT Id, Account.Name FROM Contact

BIND VARIABLES (prevent injection)
────────────────────────────────────
✅ WHERE Status = :status          (safe — Apex variable)
❌ WHERE Status = '" + status + "' (injection risk)

DYNAMIC SOQL
─────────────
Database.query(soqlString)
Must escape: String.escapeSingleQuotes(input)

AGGREGATE
──────────
SELECT Status, COUNT(Id) n FROM Case GROUP BY Status
Result: List<AggregateResult>
Get values: (Integer) ar.get('n')

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• SimpleQuery.cls — global SOQL abstraction (key class!)
  execute(objectName, fields, where, orderBy, limit, withoutSharing)
  executeAggregate(objectName, fields, where, groupBy, having, orderBy, limit, withoutSharing)
  buildSubQuery(childRelName, fields, where, orderBy, limit)
  executeWithDataMasking(...) — for PII fields
• CaseTriggerHandler — all SOQL bulkified, outside loops
• All queries: SimpleQuery.execute() — no raw Database.query() in business logic
```

---

*📌 Next: [Q18 — What is Governor Limits in Salesforce?](./Q18_Governor_Limits.md)*
