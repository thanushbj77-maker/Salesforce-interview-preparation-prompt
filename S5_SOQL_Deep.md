# 📘 Section 5: SOQL and SOSL — Deep Dive

> **Experience Level:** 4.4–5 Years | **Skips:** Basic SOQL/SOSL intro already in Q17

---

## Q1: Parent-to-Child and Child-to-Parent Relationship Queries

```apex
// CHILD-TO-PARENT (access parent fields from child record)
// Use dot notation: Parent.Field
List<Case> cases = [
    SELECT Id, Subject, Account.Name, Account.Industry,
           Owner.Name, Owner.Email        // Owner is User (polymorphic)
    FROM Case
    WHERE Account.Industry = 'Pharma'    // Filter on parent field
];
// Max 5 levels deep: Case.Account.Owner.Manager.Name

// PARENT-TO-CHILD (access child records from parent)
// Use subquery (inner SELECT)
List<Account> accounts = [
    SELECT Id, Name,
           (SELECT Id, Subject, Status FROM Cases WHERE Status = 'Open'),  // Child list
           (SELECT Id, FirstName, LastName FROM Contacts)  // Another child
    FROM Account
    WHERE Industry = 'Pharma'
];
// Access children:
for (Account acc : accounts) {
    for (Case c : acc.Cases) { ... }      // Relationship name (plural)
    for (Contact ct : acc.Contacts) { ... }
}

// Max 20 child subqueries per query
// Child subquery uses relationship name (not API name): Cases, Contacts, DIVPBASE__Case_Reactions__r
```

---

## Q2: Query Accounts with Related Contacts in One SOQL

```apex
// Parent-to-child: Account WITH related Contacts
List<Account> accountsWithContacts = [
    SELECT Id, Name,
           (SELECT Id, FirstName, LastName, Email 
            FROM Contacts 
            WHERE IsActive__c = true 
            ORDER BY LastName)
    FROM Account
    WHERE Id IN :accountIds
];

for (Account acc : accountsWithContacts) {
    System.debug('Account: ' + acc.Name);
    for (Contact ct : acc.Contacts) {
        System.debug('  Contact: ' + ct.FirstName + ' ' + ct.LastName);
    }
}
```

---

## Q3: Aggregate Functions and GROUP BY

```apex
// COUNT, SUM, MIN, MAX, AVG, COUNT_DISTINCT

// COUNT: count records
Integer total = [SELECT COUNT() FROM Case WHERE Status = 'Open'];

// GROUP BY with aggregates
List<AggregateResult> results = [
    SELECT Status, COUNT(Id) cnt, AVG(DIVPBASE__Days_Open__c) avgDays
    FROM Case
    GROUP BY Status
    ORDER BY COUNT(Id) DESC
];

for (AggregateResult ar : results) {
    String status = (String) ar.get('Status');
    Integer count = (Integer) ar.get('cnt');
    Double avg = (Double) ar.get('avgDays');
    System.debug(status + ': ' + count + ' cases, avg ' + avg + ' days');
}

// HAVING — filter on aggregate (like WHERE but for groups)
List<AggregateResult> highVolume = [
    SELECT AccountId, COUNT(Id) cnt
    FROM Case
    GROUP BY AccountId
    HAVING COUNT(Id) > 10   // Only accounts with more than 10 cases
];

// In your project — reaction count per case:
List<AggregateResult> reactionCounts = [
    SELECT DIVPBASE__Case__c caseId, COUNT(Id) cnt
    FROM DIVPBASE__Case_Reaction__c
    WHERE DIVPBASE__Case__c IN :caseIds
    GROUP BY DIVPBASE__Case__c
];
```

---

## Q4: Semi-Join and Anti-Join

```apex
// SEMI-JOIN: records WHERE a related record EXISTS
// "Give me Accounts that HAVE at least one open Case"
List<Account> accountsWithOpenCases = [
    SELECT Id, Name
    FROM Account
    WHERE Id IN (
        SELECT AccountId FROM Case WHERE Status = 'Open'
    )
];

// ANTI-JOIN: records WHERE a related record does NOT EXIST
// "Give me Accounts that have NO Contacts"
List<Account> accountsWithNoContacts = [
    SELECT Id, Name
    FROM Account
    WHERE Id NOT IN (
        SELECT AccountId FROM Contact WHERE AccountId != null
    )
];

// Your project example — Cases with no reactions:
List<Case> casesWithNoReactions = [
    SELECT Id
    FROM Case
    WHERE Id NOT IN (
        SELECT DIVPBASE__Case__c FROM DIVPBASE__Case_Reaction__c
    )
];
```

---

## Q5: Dynamic SOQL — What It Is and Injection Protection

```apex
// STATIC SOQL (compiled, safe, type-checked):
List<Case> cases = [SELECT Id FROM Case WHERE Status = :userStatus];

// DYNAMIC SOQL (built at runtime as string):
String query = 'SELECT Id FROM Case WHERE Status = \'' + userStatus + '\'';
List<Case> cases = Database.query(query);

// WHY USE DYNAMIC:
// - Object name determined at runtime
// - Field list varies (custom metadata drives fields)
// - WHERE clause built dynamically
// In SimpleQuery.cls: objectApiName, fields, whereClause are all dynamic

// SOQL INJECTION RISK:
// If userStatus = "Open' OR Status != 'Open"
// Query becomes: WHERE Status = 'Open' OR Status != 'Open' — returns ALL records!

// FIX 1: String.escapeSingleQuotes()
String safeStatus = String.escapeSingleQuotes(userStatus);
String query = 'SELECT Id FROM Case WHERE Status = \'' + safeStatus + '\'';
// Escapes: Open' OR Status != 'Open → Open\' OR Status != \'Open (safe)

// FIX 2: Bind variables in dynamic SOQL (BEST — no injection possible)
String query = 'SELECT Id FROM Case WHERE Status = :userStatus';
List<Case> cases = Database.query(query);
// Bind variable :userStatus references the local variable — injection-proof

// Your SimpleQuery.cls uses bind variables and escaping for security
```

---

## Q6: `Database.query()` vs Static SOQL

| Feature | Static SOQL | `Database.query()` |
|---------|-------------|-------------------|
| Compiled | ✅ At save time | ❌ At runtime |
| Type-safe | ✅ Yes | ❌ Returns `List<SObject>` |
| Injection risk | ❌ No (bind vars) | ✅ Yes (if concatenating user input) |
| Dynamic fields | ❌ No | ✅ Yes |
| Performance | Slightly faster | Slightly slower |
| IDE validation | ✅ Yes | ❌ No |

```apex
// When to use Database.query():
// 1. Object type determined at runtime
// 2. Field list from Custom Metadata
// 3. WHERE clause built from user filters

// Your SimpleQuery.cls uses Database.query() with dynamic parameters:
String soql = 'SELECT ' + fields + ' FROM ' + objectApiName;
if (String.isNotBlank(whereClause)) soql += ' WHERE ' + whereClause;
if (String.isNotBlank(orderBy)) soql += ' ORDER BY ' + orderBy;
if (limitRecords != null) soql += ' LIMIT ' + limitRecords;
return Database.query(soql);  // With sharing context determined by inner class
```

---

## Q7: Query Selectivity — Why It Matters

```
SELECTIVE QUERY: uses an indexed field in WHERE clause
  → Salesforce DB can use index → fast
  → Examples: Id, Name, External ID fields, fields marked as indexed

NON-SELECTIVE QUERY: filters on non-indexed field
  → Full table scan (reads every record)
  → Slow for large datasets (1M+ records)
  → May throw "System.QueryException: Non-selective query against large object type"
  
WHAT MAKES A FIELD INDEXED:
  - Standard ID fields (Id, Name, RecordTypeId, OwnerId)
  - Fields marked as "External ID" or "Unique"
  - Fields Salesforce automatically indexes (formula results, some standard fields)
  - You can request custom indexes via Salesforce Support for high-volume orgs

SELECTIVITY THRESHOLD:
  For a query to be selective, the WHERE clause must filter to <10% of records
  (or <1M records, whichever is less)
  
  If your filter returns 500,000 of 600,000 cases → non-selective
  If your filter returns 500,000 of 10,000,000 cases → may be selective

HOW TO CHECK: Query Plan Tool in Developer Console
  Analyze button on SOQL → shows "Cost" and index usage
```

---

## Q8: Query Plan Tool

```
Location: Developer Console → Query Editor → Query Plan button

Shows:
  Cardinality: estimated record count matching the query
  Fields: which fields are used in the filter
  Index type: "Index" vs "TableScan"
  Leading Operation Type: Filter, Index Scan, Full Table Scan
  Cost: 0-1 scale (lower is better, < 1 means indexed, > 1 means table scan)
  
USE IT WHEN:
  - SOQL is slow in production
  - Governor limit errors from row count
  - Testing new SOQL before deployment to large data org
```

---

## Q9: Why Can an Indexed Field Be Non-Selective?

```
Scenario: Status field on Case is indexed
But Status has only 3 values: Open, Closed, New
Query: WHERE Status = 'Open'
If 80% of 1M cases are 'Open' → 800,000 records → non-selective

An index helps when it narrows down results significantly
If the index returns too many records, DB still does a large scan
→ Salesforce may ignore the index and do a full table scan anyway

SOLUTION:
  Combine filters: WHERE Status = 'Open' AND CreatedDate > LAST_MONTH
  This may bring selectivity below threshold
  
In your project: CSR queries always filter on specific case number, case type, 
or external ID → highly selective → fast even with millions of records
```

---

## Q10: Retrieve Records in Batches Without Loading All into Memory

```apex
// METHOD 1: Batch Apex (Database.QueryLocator)
// start() with QueryLocator → Salesforce manages chunking
// Can process up to 50M records

// METHOD 2: OFFSET + LIMIT (paginated SOQL)
Integer batchSize = 200;
Integer offset = 0;
Boolean hasMore = true;

while (hasMore) {
    List<Case> batch = [
        SELECT Id FROM Case 
        ORDER BY Id 
        LIMIT :batchSize OFFSET :offset
    ];
    // Process batch
    processBatch(batch);
    
    offset += batchSize;
    hasMore = !batch.isEmpty() && batch.size() == batchSize;
}
// LIMITATION: OFFSET max = 2,000 (Salesforce limit on OFFSET)

// METHOD 3: ID cursor (better than OFFSET)
Id lastId = null;
Boolean hasMore = true;

while (hasMore) {
    String whereClause = lastId == null ? '' : 'WHERE Id > :lastId';
    List<Case> batch = [
        SELECT Id FROM Case
        WHERE Id > :lastId  // ID > last processed — cursor pattern
        ORDER BY Id
        LIMIT 200
    ];
    if (batch.isEmpty()) { hasMore = false; break; }
    lastId = batch[batch.size()-1].Id;
    processBatch(batch);
}
// Works with any volume, no OFFSET limit
```

---

## Q11: Relationship Query Limits and Considerations

```
CHILD-TO-PARENT:
  Max 5 levels deep (Account.Owner.Manager.Division.Company.Parent is 5)
  
PARENT-TO-CHILD (subquery):
  Max 1 level deep (cannot nest subquery inside subquery)
  Max 20 subqueries per query
  Child records loaded lazily (may require additional SOQL in some contexts)
  
POLYMORPHIC RELATIONSHIPS:
  Owner, WhoId, WhatId — can be multiple types
  Use TYPEOF to query:
  SELECT Id, TYPEOF Owner WHEN User THEN Name, Email WHEN Group THEN Name END FROM Case
  
  Or use:
  SELECT Id, Owner.Name FROM Case WHERE Owner.Type = 'User'
```

---

## Q12: LIMIT vs OFFSET — Limitations

```apex
// LIMIT: restricts result count
// No real limit on the value (but subject to 50,000 row limit overall)
SELECT Id FROM Case LIMIT 10000  // Returns max 10,000

// OFFSET: skips N records
// HARD LIMIT: 2,000 records
SELECT Id FROM Case ORDER BY Id LIMIT 100 OFFSET 2000  // ✅ Works
SELECT Id FROM Case ORDER BY Id LIMIT 100 OFFSET 2001  // ❌ Error: OFFSET > 2000

// Use ID cursor pattern for pagination beyond 2,000 (see Q10 above)

// INTERVIEW QUESTION: "How would you paginate through 100,000 records?"
// WRONG: OFFSET (hits 2,000 limit)
// RIGHT: ID cursor pattern or Batch Apex with QueryLocator
```

---

## Revision Notes

```
SOQL DEEP KEY POINTS
─────────────────────
Child-to-Parent: dot notation (Case.Account.Name)
Parent-to-Child: subquery (SELECT Id, (SELECT Id FROM Cases) FROM Account)

AGGREGATE FUNCTIONS
────────────────────
COUNT, SUM, MIN, MAX, AVG, COUNT_DISTINCT
GROUP BY + HAVING (like WHERE but for aggregates)
Returns List<AggregateResult>, access via .get('alias')

SEMI-JOIN / ANTI-JOIN
─────────────────────
Semi: WHERE Id IN (SELECT ParentId FROM Child)
Anti: WHERE Id NOT IN (SELECT ParentId FROM Child WHERE ...)

DYNAMIC SOQL
─────────────
Database.query(stringQuery)
INJECTION: String.escapeSingleQuotes() OR bind variables :varName
Bind variables in dynamic SOQL = injection-proof ✅

SELECTIVITY
───────────
Selective = WHERE filters to < 10% or < 1M records
Indexed fields: Id, External ID, Unique, Name
Query Plan tool: Developer Console → Query Plan
Non-selective on large data → System.QueryException

PAGINATION
──────────
OFFSET limit = 2,000 records
For large sets: ID cursor pattern (WHERE Id > :lastId)
Or Batch Apex with QueryLocator (50M records)

YOUR PROJECT
────────────
SimpleQuery.cls: dynamic SOQL with String.escapeSingleQuotes + bind vars
CSRCaseCopyBatch: QueryLocator for large volume
Aggregate queries in trigger handlers for child counts
Indexed external IDs for Mulesoft upsert matching
```
