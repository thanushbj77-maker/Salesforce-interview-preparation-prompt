# 🎯 Question 1: What is Salesforce and What are its Key Features?

> **Experience Level:** 4.4–4.7 Years Salesforce Developer
> **Domain:** Pharmacovigilance / Drug Safety Reporting (Life Sciences)
> **Project:** `namespace_tivpcore` — Case Safety Report (CSR) Application

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)

> *"Salesforce is a cloud-based CRM platform built on a multi-tenant architecture. At its core, it provides a complete ecosystem for building enterprise applications — including a database layer with custom objects, a server-side programming language called Apex, declarative automation tools like Flow, and a UI framework with Lightning Web Components. What makes Salesforce powerful is that it handles all the infrastructure — servers, security patches, scaling — while developers focus entirely on building business solutions. In my experience, it's not just a CRM; it's a complete application platform."*

---

### 🔊 Detailed Answer (1–2 minutes)

> *"Salesforce is a cloud-based platform-as-a-service, or PaaS, built on a multi-tenant architecture where all customers share the same underlying infrastructure but have completely separate and secure data. It was originally a CRM — Customer Relationship Management — system, but it has evolved into a full application development platform.*
>
> *The key features that make Salesforce enterprise-grade are:*
> - *First, the metadata-driven architecture — almost everything in Salesforce, from objects to layouts to automation, is stored as metadata.*
> - *Second, it has a rich data model with standard and custom objects.*
> - *Third, it has server-side Apex code that runs on Salesforce's servers.*
> - *Fourth, it has declarative automation through Flows, Validation Rules, and Approval Processes.*
> - *Fifth, it has a modern UI with Lightning Experience and Lightning Web Components.*
> - *Sixth, it has powerful security features — Profiles, Permission Sets, Sharing Rules, Field-Level Security — built right into the platform.*
>
> *In my current project, which is a pharmaceutical safety reporting application, we leverage virtually every major Salesforce feature — Apex triggers and handlers, complex sharing rules, Aura and LWC components, Batch Apex for large-volume processing, Platform Events for async communication, and REST integrations with external systems like Box, MedDRA, and WHO Drug databases."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 What is Salesforce?

Salesforce is a **cloud-based enterprise platform** that combines:
- A **CRM** (Customer Relationship Management) system
- A **PaaS** (Platform as a Service) for custom app development
- A **SaaS** (Software as a Service) for ready-made business apps

> Think of it like this: **Instead of building your own servers, database, security layer, and UI framework — Salesforce gives you all of that ready-made, and you just build your business logic on top.**

---

### 🏗️ Salesforce Architecture — The 3 Key Concepts

#### 1. Multi-Tenant Architecture
```
All customers → Same Salesforce servers
                Same Salesforce code
                BUT separate and isolated data
```
- Like apartments in a building — everyone shares the same building structure, but each apartment is private.
- **Why this matters:** Salesforce handles all upgrades, security patches, and scaling. You just focus on your app.

#### 2. Metadata-Driven Architecture
Everything in Salesforce — objects, fields, layouts, workflows — is **metadata** (configuration data, not code).
- When you create a custom field, Salesforce doesn't modify database tables. It stores that definition as metadata and renders it dynamically.
- **Why this matters:** You can migrate configurations between environments (Dev → UAT → Production) without touching raw databases.

#### 3. MVC Pattern
Salesforce follows a loose Model-View-Controller pattern:

| Layer | Salesforce Component |
|-------|---------------------|
| **Model** | Objects (Standard + Custom), Fields, Relationships |
| **View** | Lightning Pages, LWC, Aura, Visualforce |
| **Controller** | Apex Classes, Flow, Process Builder |

---

### 🌟 Key Features of Salesforce

| Feature | What It Is | Simple Explanation |
|---------|-----------|-------------------|
| **Standard Objects** | Account, Contact, Case, Opportunity | Pre-built database tables |
| **Custom Objects** | Your own business objects | Tables you create for your domain |
| **Apex** | Java-like server-side language | Server-side code that runs on Salesforce |
| **SOQL** | Salesforce Object Query Language | SQL for Salesforce data |
| **SOSL** | Salesforce Object Search Language | Full-text search across objects |
| **LWC** | Lightning Web Components | Modern JavaScript UI components |
| **Aura** | Older component framework | Pre-LWC UI framework (still used) |
| **Flow** | Declarative automation | No-code/low-code automation tool |
| **Triggers** | Event-driven Apex code | Code that runs before/after DML |
| **Batch Apex** | Async bulk processing | Process millions of records safely |
| **Governor Limits** | Per-transaction resource limits | Prevents one tenant from hogging resources |
| **Profiles & Permissions** | Access control | Who can see/do what |
| **Sharing Rules** | Data visibility rules | Which records users can access |
| **Platform Events** | Event-driven messaging | Publish/subscribe async communication |
| **Named Credentials** | Secure external endpoints | Store API credentials safely |
| **Custom Metadata Types** | App configuration | Deployable configuration records |
| **Custom Settings** | Org-level settings | Configurable values per org/user |

---

### 🏛️ Salesforce Cloud Products

| Cloud | Purpose |
|-------|---------|
| **Sales Cloud** | Leads, Opportunities, Account management |
| **Service Cloud** | Cases, Knowledge, Call Center |
| **Health Cloud** | Healthcare patient management |
| **Experience Cloud** | Customer/partner portals |
| **Marketing Cloud** | Email, journey marketing |
| **Analytics Cloud (Tableau CRM)** | Business Intelligence |
| **Heroku** | Custom app hosting |

---

### ⚙️ Governor Limits — The Key Constraint

Because Salesforce is multi-tenant, it enforces **Governor Limits** — resource caps per transaction:

| Limit | Value |
|-------|-------|
| SOQL queries per transaction | 100 |
| DML statements per transaction | 150 |
| Records per DML | 10,000 |
| CPU time | 10,000 ms (synchronous) |
| Heap size | 6 MB (synchronous) |
| Future methods per transaction | 50 |
| Callouts per transaction | 100 |

> ⚠️ **Breaking Governor Limits = Runtime exception — your code fails. No warnings.**

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. Project Overview

**Domain:** Pharmacovigilance (Drug Safety Reporting)
**Type:** Life Sciences Enterprise Application
**CSR** = **Case Safety Report** — the core business entity

```
Adverse Event Occurs
        ↓
Case Safety Report (CSR) Created
        ↓
Patient / Reporter / Drug / Reaction Data Entered
        ↓
Medical Coding (MedDRA + WHO Drug)
        ↓
Assessment & Validation
        ↓
Local Processing (country-specific)
        ↓
Draft Report Generation
        ↓
Submission to Regulatory Authority
```

### B. Project Scale

```
namespace_tivpcore/force-app/main/default/
├── classes/     → 1,230+ Apex Classes
├── triggers/    → 100+ Apex Triggers
├── aura/        → 100+ Aura Components
├── lwc/         → 56 LWC Components
└── objects/     → Custom Objects
```

### C. Salesforce Features Used in This Project

| Salesforce Feature | Project Implementation |
|-------------------|------------------------|
| **Standard Objects** | `Case` object = Case Safety Report |
| **Custom Objects** | CSRPatient, CSRReaction, CSRProduct, CSRReporter, etc. |
| **Apex Classes** | 1,230+ — Services, Handlers, Selectors, Validators, DTOs |
| **Apex Triggers** | 100+ — 1 per object (CSR, CSRPatient, CSRReaction, etc.) |
| **Aura Components** | 100+ — CSR_Summary, CSRForm, CSR_Grid, CSR_Navigation |
| **LWC Components** | 56 — casePollingManager, medicalReview, taskContainerWidget |
| **Batch Apex** | CSRCaseCopyBatch, DraftReportRequestBatch |
| **Queueable Apex** | CSRCloneAsync, CSRCreateAsync, CSRLocalHierarchyQueueable |
| **Future Methods** | MedicalReviewExportPdfFuture |
| **Platform Events** | CSRAsyncEventTrigger, JobEventTriggerHandler |
| **Schedulable Apex** | CSRPurgeVersionSchedulable, CDCBypassNotificationScheduler |
| **Custom Metadata** | CSRStatusConfigurationMdtService, CSRNavigationConfigurationMdtService |
| **Sharing Rules** | ApexSharingBase, SharingService, BusinessUnitSharingServiceAsync |
| **Security (FLS/CRUD)** | SecurityService, SecurityOrchestration, CSRProductSecurityService |
| **REST Integration** | Box (file storage), MedDRA, WHO Drug, External Analytics |
| **Named Credentials** | IntegrationAppNameCredInstallHandler |

### D. Architecture Pattern

```
Trigger
   ↓
TriggerHandler (e.g., CaseTriggerHandler)
   ↓
Service Layer (e.g., CSRService.cls)
   ↓
Selector Layer (e.g., CaseSelector.cls)
   ↓
Domain/Validator Layer (e.g., CSRValidator.cls)
   ↓
Async Layer (e.g., CSRCreateAsync.cls — Queueable)
   ↓
Integration Layer (e.g., BoxService.cls, MedDRAService.cls)
```

### E. Key Code — `CSR.trigger`

**File:** `force-app/main/default/triggers/CSR.trigger`

```apex
/**
* @author Sapient
* @date 09/08/2019
* @description Trigger on CSR Case
*/
trigger CSR on Case (before insert, before update, after update, after insert) {
    new CaseTriggerHandler().run();
}
```

**Key Points:**
- ✅ Uses Salesforce **Standard Object** `Case`
- ✅ **1 trigger per object** — no logic in the trigger file itself
- ✅ Delegates entirely to `CaseTriggerHandler` → `TriggerHandler` base class

---

### F. Key Code — `TriggerHandler.cls` (Base Framework)

**File:** `force-app/main/default/classes/TriggerHandler.cls`

```apex
global virtual with sharing class TriggerHandler {

  global static Boolean DISABLE_ALL_TRIGGERS = false;
  private static Map<String, LoopCount> loopCountMap;
  private static Set<String> bypassedHandlers;

  public void run() {
    // Trigger bypass via Custom Setting
    DIVPBASE__CSR_Automation_Configuration__c triggerSetting = 
        DIVPBASE__CSR_Automation_Configuration__c.getInstance();
    
    if (triggerSetting.DIVPBASE__Triggers__c || DISABLE_ALL_TRIGGERS || !validateRun()) {
      return;  // Skip trigger execution
    }

    addToLoopCount();  // Recursion prevention

    switch on this.context {
      when BEFORE_INSERT  { this.beforeInsert(); }
      when BEFORE_UPDATE  { this.beforeUpdate(); }
      when BEFORE_DELETE  { this.beforeDelete(); }
      when AFTER_INSERT   { this.afterInsert(); }
      when AFTER_UPDATE   { this.afterUpdate(); }
      when AFTER_DELETE   { this.afterDelete(); }
      when AFTER_UNDELETE { this.afterUndelete(); }
    }
  }

  // Inner class for recursion loop prevention (max = 5)
  private class LoopCount {
    private Integer max;
    private Integer count;

    public LoopCount() {
      this.max = 5;
      this.count = 0;
    }

    public Boolean increment() {
      this.count++;
      return this.exceeded();
    }

    public Boolean exceeded() {
      return this.max >= 0 && this.count > this.max;
    }
  }

  // Virtual methods — overridden by child handler classes
  protected virtual void beforeInsert(){}
  protected virtual void beforeUpdate(){}
  protected virtual void beforeDelete(){}
  protected virtual void afterInsert(){}
  protected virtual void afterUpdate(){}
  protected virtual void afterDelete(){}
  protected virtual void afterUndelete(){}
}
```

**Key Design Decisions:**
1. **`global virtual`** — allows this managed package class to be extended by child handlers
2. **Custom Setting bypass** — `CSR_Automation_Configuration__c` can disable triggers without code changes
3. **`DISABLE_ALL_TRIGGERS`** static flag — programmatic bypass for data loads/migrations
4. **`LoopCount` inner class** — prevents infinite trigger recursion (max 5 loops)
5. **`switch on context`** — clean routing to correct handler method
6. **`@TestVisible`** — private members accessible in tests without being public

---

## 4️⃣ Real-Time Business Scenario

### Pharmaceutical Drug Safety Reporting System

**Business Requirement:**
A global pharmaceutical company needs to track, process, and submit adverse drug reaction reports (called ICSRs — Individual Case Safety Reports) to regulatory authorities worldwide. Reports come from doctors, patients, and clinical studies across 50+ countries, each with its own regulatory requirements.

**Technical Challenge:**
- Millions of records to process
- Complex business rules per country
- Multiple external systems (MedDRA coding, WHO Drug database, Box for documents)
- Strict audit trails and version control
- Complex security — different users across different countries can only see their own data
- Tight regulatory deadlines (FDA requires reports within 7–15 days)

**Salesforce Solution:**
- **Custom Objects** for pharmacovigilance data model (Case, Patient, Reaction, Product, Reporter)
- **Apex Trigger-Handler pattern** to enforce business rules on every data change
- **Batch Apex** for bulk processing of large case sets
- **Queueable Apex** for async case cloning and hierarchy building
- **Platform Events** for async notifications
- **REST integrations** with MedDRA, WHO Drug, and Box
- **Apex Sharing** for business-unit-based data visibility
- **Custom Metadata Types** for configurable workflow rules

---

## 5️⃣ Technical Deep Dive

### Governor Limits in Practice

```apex
// ❌ BAD — SOQL in loop (governor limit violation)
for (Case c : cases) {
    List<Contact> contacts = [SELECT Id FROM Contact WHERE AccountId = :c.AccountId];
}

// ✅ GOOD — Bulkified, single query outside loop
Set<Id> accountIds = new Set<Id>();
for (Case c : cases) {
    accountIds.add(c.AccountId);
}
Map<Id, Contact> contactsByAccountId = new Map<Id, Contact>(
    [SELECT Id, AccountId FROM Contact WHERE AccountId IN :accountIds]
);
```

### Sharing Keywords

| Keyword | Behavior |
|---------|----------|
| `with sharing` | Respects the running user's sharing rules |
| `without sharing` | System context — ignores sharing rules |
| `inherited sharing` | Inherits the calling class's context |
| *(no keyword)* | Defaults to `without sharing` |

---

## 6️⃣ Code Example — Production-Quality Trigger Pattern

```apex
// =========================================================
// STEP 1: Trigger — 1 line, delegates to handler
// =========================================================
trigger AccountTrigger on Account (before insert, before update, after insert, after update) {
    new AccountTriggerHandler().run();
}

// =========================================================
// STEP 2: Handler — extends TriggerHandler base class
// =========================================================
public with sharing class AccountTriggerHandler extends TriggerHandler {

    private List<Account> newList;
    private List<Account> oldList;
    private Map<Id, Account> newMap;
    private Map<Id, Account> oldMap;

    public AccountTriggerHandler() {
        this.newList = (List<Account>) Trigger.new;
        this.oldList = (List<Account>) Trigger.old;
        this.newMap  = (Map<Id, Account>) Trigger.newMap;
        this.oldMap  = (Map<Id, Account>) Trigger.oldMap;
    }

    protected override void beforeInsert() {
        AccountService.setDefaultValues(this.newList);
    }

    protected override void afterInsert() {
        AccountService.createRelatedRecords(this.newMap);
    }

    protected override void afterUpdate() {
        AccountService.handleFieldChanges(this.newMap, this.oldMap);
    }
}

// =========================================================
// STEP 3: Service — business logic, bulkified
// =========================================================
public with sharing class AccountService {

    public static void setDefaultValues(List<Account> accounts) {
        for (Account acc : accounts) {
            if (String.isBlank(acc.Industry)) {
                acc.Industry = 'Technology';
            }
        }
    }

    public static void createRelatedRecords(Map<Id, Account> newMap) {
        List<Contact> contactsToInsert = new List<Contact>();
        for (Account acc : newMap.values()) {
            contactsToInsert.add(new Contact(
                LastName = 'Primary',
                AccountId = acc.Id
            ));
        }
        if (!contactsToInsert.isEmpty()) {
            insert contactsToInsert;  // Single DML — bulkified ✅
        }
    }
}
```

---

## 7️⃣ Interview Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **What is multi-tenancy?** | Multiple customers on the same Salesforce infrastructure with isolated data |
| 2 | **Why are Governor Limits needed?** | To prevent one tenant's code from consuming all shared resources |
| 3 | **What happens if you exceed Governor Limits?** | Salesforce throws a `LimitException` — transaction fails and rolls back |
| 4 | **What is PaaS vs SaaS?** | SaaS = ready-to-use software; PaaS = platform to build your own apps |
| 5 | **What is metadata in Salesforce?** | Configuration that describes your app — objects, fields, layouts, classes |
| 6 | **What is Order of Execution in Salesforce?** | Validation Rules → Before Triggers → System Logic → After Triggers → Workflow → Flow → Commits |
| 7 | **What is Apex?** | Strongly-typed, Java-like programming language that runs on Salesforce servers |
| 8 | **What is SOQL?** | Salesforce Object Query Language — queries records from Salesforce objects |
| 9 | **Difference between SOQL and SQL?** | SOQL only reads data (no INSERT/UPDATE); uses relationship traversal instead of JOINs |
| 10 | **Why use `with sharing`?** | Enforces the running user's sharing rules — data visibility security |
| 11 | **What is Trigger Handler Pattern?** | Design pattern that moves trigger logic from trigger file into a separate handler class |
| 12 | **Difference between before and after trigger?** | Before = record not saved yet; After = record saved and has Id |
| 13 | **What is `@TestVisible`?** | Makes private methods/variables accessible in test classes without being public |
| 14 | **Custom Settings vs Custom Metadata?** | Custom Settings = per-user/org runtime values; Custom Metadata = deployable config |
| 15 | **What is a managed package?** | A packaged Salesforce app with a namespace, deployed and upgraded via AppExchange |

---

## 8️⃣ Tricky Questions & Common Mistakes

### ❌ Mistake 1: "Salesforce is just a CRM"
> **Wrong:** Salesforce is only for Sales teams.
> **Right:** Salesforce is a full PaaS. CRM is the starting point. With Apex, LWC, Flow, and APIs, you can build any enterprise application — like a pharma safety reporting system that has nothing to do with CRM.

### ❌ Mistake 2: "Governor Limits only apply to Apex"
> **Wrong:** Limits are only for Apex code.
> **Right:** Governor Limits apply to the entire **transaction** — including Apex triggered by Flows, Platform Events, and anonymous executions. The limit is per transaction, not per class or method.

### ❌ Mistake 3: "Multi-tenancy means shared data"
> **Wrong:** In multi-tenancy, all customers share data.
> **Right:** They share infrastructure but NOT data. Each org is completely isolated.

### ❌ Tricky: Default sharing keyword behavior
> If NO keyword is specified on a class → it defaults to **`without sharing`** (NOT `inherited sharing`).
> This is a very common trap in interviews.

### ❌ Tricky: Can you do DML inside SOQL loop?
> **Never.** Even if it compiles, you'll hit the 150 DML limit instantly at scale. Always collect records in a List and do DML once outside the loop.

---

## 9️⃣ Project-Based Interview Explanation (First-Person)

> *"Yes, I've worked on a large-scale Salesforce application called a Pharmacovigilance Case Safety Reporting system. It's not a typical CRM — it's a life sciences application that manages drug adverse event reports end-to-end.*
>
> *The system is built on Service Cloud using the Case object as the foundation for safety cases. We have over 1,200 Apex classes, 100+ triggers, 56 LWC components, and 100+ Aura components.*
>
> *Every major Salesforce feature is in use: we use the Trigger Handler pattern where a base `TriggerHandler` class handles recursion prevention and trigger bypassing through a Custom Setting called `CSR_Automation_Configuration__c`. We use Batch Apex for large-volume case processing, Queueable Apex for async case cloning, Platform Events for async communications, and REST API integrations with external systems like Box (file storage), MedDRA (medical coding), and WHO Drug (drug coding).*
>
> *What I particularly find valuable about Salesforce in this context is the declarative security layer — Profiles, Permission Sets, and Apex Sharing rules — which we've customized extensively for business-unit-based data visibility across different countries."*

---

## 📝 10. Complete Revision Notes

```
╔════════════════════════════════════════════════════════╗
║          SALESFORCE — COMPLETE REVISION NOTES          ║
╚════════════════════════════════════════════════════════╝

DEFINITION
──────────
• Salesforce = Cloud-based CRM + PaaS + SaaS
• Multi-tenant: shared infrastructure, isolated data
• Metadata-driven: everything stored as configuration

ARCHITECTURE
────────────
• Multi-Tenant Architecture
• Metadata-Driven Architecture
• MVC Pattern
  - Model   = Objects (Standard + Custom)
  - View    = LWC / Aura / Visualforce
  - Controller = Apex / Flow / Process Builder

KEY FEATURES
────────────
• Objects: Standard (Case, Account) + Custom (CSR__c)
• Apex: Server-side Java-like language
• SOQL: SELECT queries on Salesforce data
• SOSL: Full-text search across multiple objects
• Triggers: Before/After Insert/Update/Delete/Undelete
• LWC: Modern JavaScript components
• Aura: Older component framework
• Flow: Declarative automation
• Batch Apex: Async bulk processing (up to 50M records)
• Queueable Apex: Async chaining
• Future Methods: One-time async callouts
• Platform Events: Pub/Sub messaging
• Custom Metadata: Deployable configuration
• Custom Settings: Runtime org/user/profile settings
• Profiles: Base access control
• Permission Sets: Additive permissions
• Sharing Rules: Record-level visibility

GOVERNOR LIMITS (KEY ONES)
──────────────────────────
• SOQL queries:      100 per transaction
• DML statements:    150 per transaction
• Records per DML:   10,000
• CPU time:          10,000 ms (sync)
• Callouts:          100 per transaction
• Future methods:    50 per transaction
• Heap size:         6 MB (sync)

SECURITY KEYWORDS
──────────────────
• with sharing      = Enforce user's sharing rules
• without sharing   = System context (see all records)
• inherited sharing = Take parent class's context
• Default (no keyword) = without sharing ⚠️

BEST PRACTICES
──────────────
• 1 trigger per object
• No SOQL/DML in loops
• Use collections (Map/Set/List) efficiently
• Bulkify all code
• Use Custom Metadata for config (not hardcoded)
• Use with sharing by default
• Handle exceptions explicitly

YOUR PROJECT REFERENCE (namespace_tivpcore)
────────────────────────────────────────────
• Domain: Pharmacovigilance (Drug Safety Reporting)
• Base Trigger: CSR.trigger → CaseTriggerHandler
• Base Handler: TriggerHandler.cls (global virtual)
• Trigger Bypass: CSR_Automation_Configuration__c (Custom Setting)
• Recursion Prevention: LoopCount inner class (max = 5)
• Security: SecurityService.cls, SecurityOrchestration.cls
• Sharing: ApexSharingBase.cls, SharingService.cls
• Async: CSRCloneAsync.cls, CSRCreateAsync.cls (Queueable)
• Batch: CSRCaseCopyBatch.cls, DraftReportRequestBatch.cls
• Integration: BoxService.cls, MedDRAService.cls, WHODrugService.cls
• Config: CSRStatusConfigurationMdtService.cls (Custom Metadata)
```

---

## ✅ 11. Final Interview Preparation Checklist

### 🔟 Top 10 Points to Remember
1. Salesforce = Cloud CRM + PaaS — not just CRM
2. Multi-tenant = shared infrastructure, isolated data
3. Metadata-driven = everything is configuration
4. Governor Limits exist because of multi-tenancy
5. 100 SOQL, 150 DML per transaction — memorize these numbers
6. `with sharing` enforces record-level security — always default to it
7. 1 trigger per object, no logic in trigger file
8. Apex runs on Salesforce servers; LWC runs in browser
9. Custom Metadata is deployable; Custom Settings is NOT (by default)
10. SOQL is for querying; SOSL is for full-text search across multiple objects

### ❓ 5 Most Likely Interview Questions
1. *"What is Salesforce and why is it used over traditional CRMs?"*
2. *"What is a Governor Limit and why does it exist?"*
3. *"What is the difference between Custom Metadata Types and Custom Settings?"*
4. *"What is the difference between `with sharing` and `without sharing`?"*
5. *"Can you explain the architecture of Salesforce?"*

### 🚀 3 Advanced Concepts to Be Ready For
1. **Multi-tenancy and how Salesforce enforces isolation** — virtual tables, namespace isolation
2. **Metadata API vs Tooling API vs Data API** — how different APIs serve different purposes
3. **Order of Execution** — the full 20-step Salesforce transaction order

### 📂 Files to Review in Your Project (`namespace_tivpcore`)
| File | Why Review |
|------|-----------|
| `force-app/main/default/triggers/CSR.trigger` | Shows clean 1-trigger pattern |
| `force-app/main/default/classes/TriggerHandler.cls` | Core framework — recursion, bypass, context routing |
| `force-app/main/default/classes/CSRService.cls` | Main service layer (1760 lines) |
| `force-app/main/default/classes/SecurityService.cls` | Security enforcement pattern |
| `force-app/main/default/classes/SimpleQuery.cls` | Custom SOQL abstraction layer |

### 📊 Confidence Assessment
| Area | Confidence | Notes |
|------|-----------|-------|
| Salesforce Definition & Features | ⭐⭐⭐⭐⭐ | Strong — real project experience |
| Architecture (Multi-tenancy, Metadata) | ⭐⭐⭐⭐ | Be ready to explain virtual table concept |
| Governor Limits | ⭐⭐⭐⭐⭐ | Know exact numbers by heart |
| Trigger Handler Pattern | ⭐⭐⭐⭐⭐ | Real code available to reference |
| Sharing & Security | ⭐⭐⭐⭐ | Covered deeper in later questions |
| Integration & Async | ⭐⭐⭐⭐ | Covered in later questions |

---

*📌 Next: [Q2 — What is the difference between Salesforce Classic and Lightning Experience?](./Q2_Salesforce_Classic_vs_Lightning_Experience.md)*
