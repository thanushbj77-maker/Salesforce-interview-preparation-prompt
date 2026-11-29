# 🎯 Question 3: Explain the Architecture of Salesforce

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"Salesforce is built on a multi-tenant, metadata-driven architecture hosted on the cloud. The core idea is that all customers share the same underlying server infrastructure and application code, but their data and configurations are completely isolated. Everything in Salesforce — from objects to Apex code to page layouts — is stored as metadata. This metadata-driven approach is what makes Salesforce so configurable and deployable without touching raw databases. On top of this, it follows an MVC pattern: objects are the model, LWC/Aura/Visualforce are the view, and Apex with Flow is the controller."*

### 🔊 Detailed Answer (1–2 minutes)
> *"Salesforce architecture has several key layers. At the foundation is the cloud infrastructure layer hosted on AWS and other providers. On top of that is the multi-tenant kernel — this is what enforces governor limits and isolates customer data.*
>
> *The next layer is the metadata engine. Everything — custom objects, fields, Apex classes, triggers, LWC components — is stored as metadata in Salesforce's database. When you deploy code from a sandbox to production, you're actually deploying metadata.*
>
> *Salesforce also follows an MVC pattern: Objects form the data model (M), Lightning pages with LWC/Aura are the view (V), and Apex classes with Flow are the controller (C).*
>
> *In terms of APIs, Salesforce exposes multiple API layers: REST API, SOAP API, Bulk API, Streaming API, Metadata API, and Tooling API — each serving different purposes.*
>
> *In our project, we leverage this architecture deeply. Our Apex follows a layered pattern: trigger → handler → service → selector. We use Platform Events for async messaging, Queueable Apex for chaining, and Named Credentials for secure external API calls to Box, MedDRA, and WHO Drug."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 🏛️ The 5 Architectural Layers of Salesforce

```
┌─────────────────────────────────────────────────┐
│          USER INTERFACE LAYER                    │
│  Lightning Experience | LWC | Aura | Visualforce │
├─────────────────────────────────────────────────┤
│          BUSINESS LOGIC LAYER                    │
│    Apex | Flow | Process Builder | Validation    │
├─────────────────────────────────────────────────┤
│          DATA MODEL LAYER                        │
│  Standard Objects | Custom Objects | Metadata    │
├─────────────────────────────────────────────────┤
│          MULTI-TENANT KERNEL                     │
│  Governor Limits | Isolation | Security          │
├─────────────────────────────────────────────────┤
│          CLOUD INFRASTRUCTURE                    │
│       AWS | Azure | GCP | Salesforce DCs         │
└─────────────────────────────────────────────────┘
```

---

### 🔑 Core Architectural Concepts

#### 1️⃣ Multi-Tenant Architecture (THE most important concept)

```
Physical Server
├── Org A (Customer 1) ← Isolated namespace + data
├── Org B (Customer 2) ← Isolated namespace + data
├── Org C (Customer 3) ← Isolated namespace + data
└── Org D (Customer 4) ← Isolated namespace + data
        All share the SAME codebase and infrastructure
```

**How Salesforce achieves isolation:**
- Every database row has an `OrgId` column — Salesforce automatically filters all queries by this ID
- Apex runs in a separate JVM context per org
- Namespace isolation prevents custom metadata conflicts
- Governor Limits prevent one org from starving others

**Why this matters for developers:**
- You cannot use traditional SQL — you use SOQL (Salesforce-abstracted)
- You cannot exceed Governor Limits — they protect ALL tenants
- You don't manage servers, upgrades, or patches

#### 2️⃣ Metadata-Driven Architecture

> Everything in Salesforce is **metadata** — not raw code or database schemas.

```
You create a custom field on the Case object
         ↓
Salesforce does NOT add a column to a database table
         ↓
Salesforce stores the field DEFINITION as a metadata record
         ↓
When a user views the page, Salesforce RENDERS the field dynamically
```

**Types of Metadata:**
| Metadata Type | Examples |
|--------------|---------|
| **Structural** | Custom Objects, Custom Fields |
| **Behavioral** | Apex Classes, Triggers, Flows |
| **Presentational** | Page Layouts, Lightning Pages, LWC |
| **Security** | Profiles, Permission Sets, Sharing Rules |
| **Configuration** | Custom Metadata Types, Custom Settings |

**Why this enables Salesforce DX:**
- All metadata is stored as XML/JSON files in your project repository
- You push/pull metadata between orgs using `sf deploy` and `sf retrieve`
- Enables Git-based version control of your entire Salesforce configuration

#### 3️⃣ MVC Pattern in Salesforce

| Layer | Salesforce Component | Your Project Example |
|-------|---------------------|---------------------|
| **Model (M)** | Case object + Custom Objects | CSR (Case Safety Report), CSRPatient, CSRReaction |
| **View (V)** | LWC, Aura, Lightning Pages | medicalReview LWC, CSR_Summary Aura |
| **Controller (C)** | Apex Service/Handler, Flow | CSRService.cls, CaseTriggerHandler.cls |

#### 4️⃣ Salesforce APIs Architecture

```
Salesforce Platform
        │
        ├── REST API        → HTTP/JSON (most common for integrations)
        ├── SOAP API        → XML/WSDL (older, enterprise integrations)
        ├── Bulk API 2.0    → Large data volumes (CSV)
        ├── Streaming API   → Real-time push notifications (PushTopic, Platform Events)
        ├── Metadata API    → Deploy/retrieve metadata (used by SFDX)
        ├── Tooling API     → IDE-level metadata operations
        ├── Analytics API   → Tableau CRM data
        └── Apex REST       → Custom REST endpoints (@RestResource)
```

#### 5️⃣ Salesforce Order of Execution (Critical for trigger development)

```
Record Save Triggered
       ↓
1.  Original record loaded from database
2.  New field values overwrite old values
3.  System validation rules checked
4.  Apex BEFORE triggers fire
5.  Custom validation rules checked
6.  Duplicate management rules
7.  Record saved to database (not committed)
8.  Apex AFTER triggers fire
9.  Assignment rules
10. Auto-response rules
11. Workflow rules (field updates → re-run triggers!)
12. Escalation rules
13. Process Builder (Processes)
14. Flow: Record-triggered Flows
15. Entitlement rules
16. Roll-up summary fields
17. Criteria-based sharing
18. Commit to database (transaction end)
19. Post-commit logic (async Queueable, Future, etc.)
```

> ⚠️ **Key Interview Point:** Workflow field updates cause triggers to re-fire (step 11 → back to step 4). This is why recursion prevention is critical.

#### 6️⃣ Transaction Boundary

Salesforce processes everything within a **single transaction boundary**:
- All DML, SOQL, and logic in one transaction share the same Governor Limits
- If one part fails → entire transaction rolls back (like ACID in databases)
- Use `Savepoint` and `Database.rollback()` for partial rollbacks

---

### 🏗️ Salesforce DX Architecture (How Your Project is Structured)

```
Salesforce Org (Production)
         ↑ deploy / ↓ retrieve
      SFDX Project (Local Filesystem / Git)
         ├── force-app/
         │   └── main/
         │       └── default/
         │           ├── classes/     ← Apex
         │           ├── triggers/    ← Triggers
         │           ├── lwc/         ← LWC
         │           ├── aura/        ← Aura
         │           ├── objects/     ← Custom Objects
         │           └── ...
         └── sfdx-project.json        ← Project config
```

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. Architecture Pattern Used

Your project follows a strict **5-Layer Enterprise Architecture**:

```
Layer 1: ENTRY POINT (Trigger / LWC / REST API)
              ↓
Layer 2: HANDLER (CaseTriggerHandler, CSRLocalTriggerHandler)
              ↓
Layer 3: SERVICE (CSRService, CSRCopyCaseService, CSRProductService)
              ↓
Layer 4: SELECTOR / REPOSITORY (CaseSelector, CSRProductSelector)
              ↓
Layer 5: ASYNC / INTEGRATION (CSRCreateAsync, BoxService, MedDRAService)
```

### B. SFDX Project Structure

**File:** `c:\Users\u1208635\WorkSpace\namespace_tivpcore\force-app\main\default\`

```
classes/   → 1,230+ Apex Classes  → Business Logic Layer
triggers/  → 100+ Triggers        → Entry Point Layer
lwc/       → 56 Components        → View Layer (Modern)
aura/      → 100+ Components      → View Layer (Legacy)
objects/   → Custom Objects       → Model Layer
permissionsets/ → 26 Permission Sets → Security Layer
```

### C. Namespace Architecture

Your project uses a **managed package namespace: `DIVPBASE`**

This means:
- All custom objects have prefix: `DIVPBASE__CSR__c`
- All Apex classes in the managed package use this namespace
- Local classes call: `SimpleQuery.execute(...)` (no prefix needed within the same package)
- External packages call: `DIVPBASE.SimpleQuery.execute(...)`

This is real **enterprise Salesforce architecture** — a managed package that gets installed across multiple customer orgs.

### D. TriggerHandler Architecture

**File:** `force-app/main/default/classes/TriggerHandler.cls`

```apex
global virtual with sharing class TriggerHandler {
    // 1. Custom Setting bypass
    DIVPBASE__CSR_Automation_Configuration__c triggerSetting = 
        DIVPBASE__CSR_Automation_Configuration__c.getInstance();
    
    // 2. Recursion prevention
    private static Map<String, LoopCount> loopCountMap;
    
    // 3. Context detection
    private TriggerContext context; // enum: BEFORE_INSERT, AFTER_UPDATE, etc.
    
    // 4. Virtual methods for child override
    protected virtual void beforeInsert(){}
    protected virtual void afterInsert(){}
    // ... etc
}
```

This is a perfect example of **Inheritance + Template Method Pattern** in Salesforce architecture.

### E. ServiceFactory Pattern

**File:** `force-app/main/default/classes/ServiceFactory.cls`

Your project uses a **ServiceFactory** to get the right service implementation at runtime — this is the **Factory Pattern** applied to Salesforce architecture.

```apex
ServiceFactory factory = new ServiceFactory();
ServiceInterface service = factory.getService('Case');  // Returns CaseService
List<SObject> records = service.getRecords(query, null);
```

This means:
- All services implement `ServiceInterface` → **Interface Pattern**
- `ServiceFactory` returns the correct implementation → **Factory Pattern**
- Business logic doesn't depend on concrete classes → **Dependency Inversion**

---

## 4️⃣ Real-Time Business Scenario

### Enterprise Pharma Safety App Architecture

**Challenge:** A pharmaceutical company needs Salesforce to:
- Handle case processing across 50+ countries
- Maintain strict data isolation between business units
- Process millions of records efficiently
- Integrate with 5+ external systems
- Support multiple user roles with different access levels

**Architectural Solution:**
1. **Multi-tenant Salesforce org** = single org for all countries
2. **Business Unit sharing model** = `ApexSharingBase` for record-level isolation
3. **Namespace managed package** (`DIVPBASE`) = deployable product to multiple customers
4. **5-layer Apex architecture** = separation of concerns
5. **Queueable chains** = async processing of large case hierarchies
6. **Platform Events** = async inter-system notifications
7. **Named Credentials** = secure external API integrations

---

## 5️⃣ Technical Deep Dive

### Governor Limit Architecture

| Resource | Sync Limit | Async Limit |
|---------|-----------|------------|
| SOQL queries | 100 | 200 |
| DML statements | 150 | 150 |
| CPU time | 10,000 ms | 60,000 ms |
| Heap size | 6 MB | 12 MB |
| Callouts | 100 | 100 |
| Future methods | 50 | 0 |

### Bulkification Architecture (How your project handles bulk)

```apex
// Your project's pattern — collect all Ids first, query once
trigger CSR on Case (after update) {
    new CaseTriggerHandler().run();
}

// In Handler:
protected override void afterUpdate() {
    // Pass ENTIRE Trigger.newMap — never loop inside trigger
    CSRService.handleStatusChange(Trigger.newMap, Trigger.oldMap);
}

// In Service:
public static void handleStatusChange(Map<Id,Case> newMap, Map<Id,Case> oldMap) {
    Set<Id> changedIds = new Set<Id>();
    for (Id caseId : newMap.keySet()) {
        if (newMap.get(caseId).Status != oldMap.get(caseId).Status) {
            changedIds.add(caseId);
        }
    }
    if (!changedIds.isEmpty()) {
        // Single SOQL for all changed records
        List<Case> cases = [SELECT Id, Status FROM Case WHERE Id IN :changedIds];
        // Process all in one go
    }
}
```

---

## 6️⃣ Code Example — Full Architecture Stack

```apex
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// LAYER 1: TRIGGER (Entry Point)
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
trigger AccountTrigger on Account (before insert, after insert, before update, after update) {
    new AccountTriggerHandler().run();
}

// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// LAYER 2: HANDLER (extends TriggerHandler base)
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
public with sharing class AccountTriggerHandler extends TriggerHandler {
    private List<Account> newList = (List<Account>) Trigger.new;
    private Map<Id, Account> newMap = (Map<Id, Account>) Trigger.newMap;
    private Map<Id, Account> oldMap = (Map<Id, Account>) Trigger.oldMap;

    protected override void afterUpdate() {
        AccountService.handleNameChange(newMap, oldMap);
    }
}

// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// LAYER 3: SERVICE (Business logic, bulkified)
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
public with sharing class AccountService {
    public static void handleNameChange(Map<Id,Account> newMap, Map<Id,Account> oldMap) {
        Set<Id> changedIds = new Set<Id>();
        for (Id accId : newMap.keySet()) {
            if (newMap.get(accId).Name != oldMap.get(accId).Name) {
                changedIds.add(accId);
            }
        }
        if (!changedIds.isEmpty()) {
            List<Contact> relatedContacts = AccountSelector.getContactsByAccountIds(changedIds);
            updateContactDescriptions(relatedContacts);
        }
    }

    private static void updateContactDescriptions(List<Contact> contacts) {
        for (Contact c : contacts) {
            c.Description = 'Account name updated on ' + Date.today();
        }
        update contacts;  // Single DML ✅
    }
}

// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// LAYER 4: SELECTOR (All SOQL centralized here)
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
public with sharing class AccountSelector {
    public static List<Contact> getContactsByAccountIds(Set<Id> accountIds) {
        return [SELECT Id, AccountId, Description 
                FROM Contact 
                WHERE AccountId IN :accountIds];  // Bulkified ✅
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **What is multi-tenancy?** | Multiple orgs sharing the same infrastructure with isolated data |
| 2 | **What is metadata in Salesforce?** | Configuration data describing your app — objects, fields, classes, layouts |
| 3 | **What is Order of Execution?** | The 18-step sequence Salesforce follows when saving a record |
| 4 | **Why do workflow rules re-fire triggers?** | Workflow field updates cause Salesforce to re-execute the before-update flow |
| 5 | **What is a transaction in Salesforce?** | A unit of work that either fully completes or fully rolls back |
| 6 | **What APIs does Salesforce have?** | REST, SOAP, Bulk, Streaming, Metadata, Tooling, Apex REST |
| 7 | **What is the Salesforce DX project structure?** | `force-app/main/default/` with subdirectories per metadata type |
| 8 | **What is a namespace?** | A unique prefix (`DIVPBASE__`) that prevents name collisions in managed packages |
| 9 | **What is Apex Enterprise Patterns?** | A framework of patterns: Selector, Domain, Service, Unit of Work |
| 10 | **What is a Savepoint?** | A marker in a transaction from which you can rollback partial DML |
| 11 | **Why use a Service layer?** | Separation of concerns — business logic separated from trigger entry points |
| 12 | **What is the Factory Pattern in Apex?** | A class that creates the correct object/service implementation at runtime |
| 13 | **What is a Selector class?** | A class dedicated to SOQL queries for one object — centralizes all queries |
| 14 | **What is `with sharing` vs `without sharing`?** | `with sharing` = respect user's sharing rules; `without sharing` = system access |
| 15 | **Can you have SOQL in a Selector class?** | Yes — that's the purpose of the Selector layer. All SOQL is centralized there |

---

## 8️⃣ Tricky Questions & Common Mistakes

### ❌ Mistake: "Order of execution ends at triggers"
> Wrong! After triggers, Workflow, Process Builder, and Record-triggered Flows still execute. This is why a Workflow with a field update can cause trigger recursion.

### ❌ Mistake: "All metadata deploys immediately"
> Not quite. Deploying Apex requires running the test classes. You need 75%+ code coverage for production deployment.

### ❌ Tricky: Does a `Database.rollback()` undo Platform Events?
> **No!** Platform Events published with `Publish Immediately` behavior are NOT rolled back. Use `Publish After Commit` behavior if you need them tied to transaction success.

### ❌ Tricky: When do after-trigger DML statements fire?
> After-trigger DML fire WITHIN the same transaction. They share the same Governor Limits as the original trigger.

---

## 9️⃣ Project-Based Interview Explanation

> *"Our project follows a strict enterprise architecture built on Salesforce's multi-tenant platform. The application is a managed package with the namespace `DIVPBASE` — this means it can be installed in multiple customer orgs, and each customer's data is completely isolated.*
>
> *Architecturally, we follow a 5-layer pattern: Triggers are the entry point, they call Handler classes (which extend a base `TriggerHandler`), Handlers call Service classes for business logic, Services use Selector classes for SOQL queries, and async processing is handled by Queueable classes.*
>
> *A great example is the case cloning flow: when a user copies a case, the trigger fires → the handler detects the clone operation → calls CSRCopyCaseService → which enqueues CSRCloneAsync → which creates all the child records asynchronously. This architecture handles all 50+ related objects of a case efficiently without hitting governor limits."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║       SALESFORCE ARCHITECTURE — REVISION NOTES           ║
╚══════════════════════════════════════════════════════════╝

5 ARCHITECTURAL LAYERS
───────────────────────
1. UI Layer: LWC, Aura, Visualforce
2. Business Logic: Apex, Flow, Validation Rules
3. Data Model: Objects, Fields, Relationships
4. Multi-Tenant Kernel: Governor Limits, Isolation
5. Cloud Infrastructure: AWS, Azure

MULTI-TENANCY
─────────────
• Shared infrastructure, isolated data
• OrgId column filters all DB queries
• Governor Limits enforce fair usage

METADATA-DRIVEN
───────────────
• Everything = metadata (objects, fields, Apex, LWC)
• Deploy via Metadata API / SFDX
• No raw database access

ORDER OF EXECUTION (key points)
────────────────────────────────
1. Load record
2-3. System + Custom Validation
4. BEFORE triggers
7. Save to DB (not committed)
8. AFTER triggers
11. Workflow (re-fires triggers!) ⚠️
14. Record-triggered Flows
18. Commit to DB

ENTERPRISE PATTERNS
────────────────────
• Trigger → Handler → Service → Selector
• TriggerHandler base class (Template Method)
• ServiceFactory (Factory Pattern)
• ServiceInterface (Interface Pattern)
• Queueable chains for async (Chain of Responsibility)

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• Namespace: DIVPBASE (managed package)
• Architecture: 5-layer (Trigger→Handler→Service→Selector→Async)
• Entry: CSR.trigger → CaseTriggerHandler
• Service: CSRService.cls (1760 lines)
• Selector: CaseSelector.cls
• Async: CSRCreateAsync, CSRCloneAsync (Queueable)
• Integration: BoxService, MedDRAService, WHODrugService
• Security: ApexSharingBase, SecurityService
```

---

## ✅ 11. Final Checklist

### 🔟 Top 10 Points
1. 5-layer architecture: UI → Business Logic → Data → Multi-Tenant → Infrastructure
2. Multi-tenancy = shared infra + isolated data (OrgId row filter)
3. Metadata-driven = everything is configuration, deployable via API
4. MVC: Objects=M, LWC/Aura=V, Apex/Flow=C
5. Order of Execution has 18 steps — Workflow re-fires triggers!
6. All DML/SOQL in a transaction share the same Governor Limits
7. Transaction = all-or-nothing (like ACID)
8. Platform Events (Publish Immediately) are NOT rolled back
9. Selector layer = centralized SOQL queries per object
10. Factory Pattern = runtime resolution of service implementations

### ❓ 5 Most Likely Questions
1. *"Explain the multi-tenant architecture of Salesforce"*
2. *"What is the Order of Execution when a record is saved?"*
3. *"What is metadata-driven architecture?"*
4. *"What are the different APIs Salesforce provides?"*
5. *"Why do we need a Selector class?"*

---

*📌 Next: [Q4 — What are the different Salesforce editions?](./Q4_Salesforce_Editions.md)*
