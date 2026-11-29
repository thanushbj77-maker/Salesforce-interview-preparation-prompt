# 🎯 Question 33: How Do You Migrate Data into Salesforce?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"Data migration into Salesforce uses different tools depending on volume and complexity. For one-time or manual loads, Salesforce provides Data Loader (up to 5M records) and Data Import Wizard (up to 50K records). For large-scale migrations in CI/CD pipelines, you use the Bulk API (async) or REST/SOAP APIs. In our project, data migration is handled via API — Mulesoft integration pushes case safety report data into Salesforce using the Bulk API and our custom REST endpoints like `CSRVersionCreateAPI`. For initial data loads during deployment, we use Data Loader scripts."*

---

## 2️⃣ Tools Comparison

| Tool | Records | Method | Use Case |
|------|---------|--------|---------|
| **Data Import Wizard** | ≤50,000 | UI-based | Simple objects (Leads, Contacts) |
| **Data Loader** | ≤5M | CSV | Complex objects, large volumes |
| **Bulk API** | Millions | Async API | Programmatic large loads |
| **Bulk API 2.0** | Millions | Simpler async | Preferred over v1 for new work |
| **REST API** | Moderate | Sync HTTP | Real-time integration |
| **SOAP API** | Moderate | Sync SOAP | Legacy integrations |

### Data Loader

```
Operations:
  Insert  — create new records
  Update  — update existing records (requires Id or external Id)
  Upsert  — insert or update based on external Id
  Delete  — delete records
  Export  — query and export to CSV
  
Key settings:
  Batch Size: 200 (default), up to 200 for SOAP, 2000 for Bulk API
  External Id: used for matching in upsert operations
```

---

## 3️⃣ Project Implementation

### REST API Endpoints for Data Migration

```apex
// CSRVersionCreateAPI.cls — Mulesoft creates CSR versions via REST
@RestResource(urlMapping='/v1.0/csr-create-version/*')
global with sharing class CSRVersionCreateAPI {
    
    @HttpPost
    global static void createCSRVersionAPI(
        String intakeNumber,
        String csrNumber,
        String sourceVersion,
        String followupId,
        String notificationRemarks,
        String inputContext
    ) {
        // Validates API headers (auth token, source system)
        // Triggers CSRService to create case version
        // Returns success/failure JSON
    }
}
```

**Other REST Endpoints:**
- `CSRMergeFollowupAPI` — merge followup cases
- `CSRStatusAPI` — update case status
- `OwnershipServiceAPI` — transfer case ownership
- `UserAssignmentAPI` — assign users to cases

### Named Credentials — Never Hardcode!

```
Mulesoft_credentials_demo1  — Demo environment
Mulesoft_credentials_dev1   — Development environment
Mulesoft_credentials_dit0   — DIT0 environment
Mulesoft_credentials_dit1   — DIT1 environment
Mulesoft_credentials_poc1   — POC environment
```

---

## 4️⃣ Data Migration Best Practices

```
1. External ID fields — always set for upsert matching
   External_Id__c on each object for Mulesoft matching

2. Order matters — parent before child records
   Accounts → Contacts → Cases → Case Items

3. Deactivate triggers during load
   CSR_Automation_Configuration__c.Triggers__c = true (bypass)

4. Use Bulk API for large datasets
   REST = synchronous, Bulk = async

5. Test in sandbox first
   Full Copy Sandbox → Partial Copy Sandbox → Production

6. Error handling — partial success in Bulk API
   allOrNone=false → continue even if some records fail

7. Validation rules — temporarily deactivate if needed
   Or use System.runAs() in test mode

8. Rollback plan — export before migration
```

---

## 5️⃣ Revision Notes

```
DATA MIGRATION TOOLS
──────────────────────
Data Import Wizard: ≤50K, UI, standard objects only
Data Loader: ≤5M, CSV, all objects
Bulk API: millions, async, CI/CD compatible
REST API: moderate, sync, real-time

UPSERT PATTERN
──────────────
• Set External_Id__c field on object
• Mark field as External ID in schema
• Data Loader: upsert using external ID column
• Matching: if external ID found → update, else → insert

YOUR PROJECT
────────────
• CSRVersionCreateAPI — POST endpoint for case version creation
• CSRMergeFollowupAPI — POST endpoint for case merging
• CSRStatusAPI — case status updates via API
• Mulesoft integration with 5 Named Credentials
• RestUtility.cls — shared HTTP callout framework
• RestServiceUtility.cls — header validation, error handling
```
