# 🎯 Question 30: What are Custom Settings and Custom Metadata Types?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"Custom Settings are org-level, profile-level, or user-level configuration data stored in key-value pairs. They can be accessed without SOQL using `getInstance()`. Custom Metadata Types are configuration records that are part of metadata — they can be deployed between orgs using change sets or SFDX. The key difference: Custom Settings data is NOT deployable (it stays in the org), while Custom Metadata records ARE deployable. In our project, we use Custom Settings for trigger bypass flags and Custom Metadata Types for CSR status configurations, navigation configurations, and form rules."*

---

## 2️⃣ Concept Explanation

### Custom Settings

```apex
// 3 types: Hierarchy (per-org, per-profile, per-user), List (key-value pairs)

// HIERARCHY Custom Setting: CSR_Automation_Configuration__c
DIVPBASE__CSR_Automation_Configuration__c settings = 
    DIVPBASE__CSR_Automation_Configuration__c.getInstance();
// getInstance() = no SOQL = FREE SOQL query!

Boolean triggerDisabled = settings.DIVPBASE__Triggers__c;

// LIST Custom Setting:
MySettings__c setting = MySettings__c.getInstance('MyKey');
String value = setting.Value__c;
```

**What Custom Settings are:**
- Stored in Salesforce database
- Accessible without SOQL (cached in memory)
- **NOT deployable** via change sets or SFDX
- Good for: runtime flags, user/org-specific configs, switches
- Limit: 10 MB per org for all Custom Settings

### Custom Metadata Types (CMT)

```apex
// CUSTOM METADATA TYPE: DIVPBASE__CSR_Status_Configuration__mdt

// Query Custom Metadata (counts as SOQL but very fast)
List<DIVPBASE__CSR_Status_Configuration__mdt> statusConfigs = [
    SELECT DIVPBASE__Label__c, DIVPBASE__Status__c, DIVPBASE__IsActive__c
    FROM DIVPBASE__CSR_Status_Configuration__mdt
    WHERE DIVPBASE__IsActive__c = true
];

// Also accessible via getInstance/getAll (like Custom Settings)
Map<String, DIVPBASE__CSR_Status_Configuration__mdt> allConfigs = 
    DIVPBASE__CSR_Status_Configuration__mdt.getAll();
```

**What Custom Metadata Types are:**
- Stored as metadata (like objects, fields, classes)
- **DEPLOYABLE** via change sets, SFDX, Metadata API
- Good for: app configuration, business rules, feature flags
- Can be used in Validation Rule formulas
- Can be accessed in SOQL
- Part of managed packages (shipped with installed packages)

### Custom Settings vs Custom Metadata Types

| Feature | Custom Settings | Custom Metadata Types |
|---------|----------------|----------------------|
| **Deployable?** | ❌ No | ✅ Yes |
| **SOQL needed?** | ❌ No (getInstance) | ✅ Yes (but fast) |
| **Per-user/profile?** | ✅ Yes (Hierarchy type) | ❌ No |
| **In Validation Rules?** | ❌ No | ✅ Yes |
| **In Packages?** | ❌ Not records | ✅ Records included |
| **API accessible?** | ✅ Yes | ✅ Yes |
| **Storage limit** | 10 MB total | 10 MB per type |
| **Best for** | Runtime flags, user prefs | App config, business rules |

---

## 3️⃣ Project Implementation

### Custom Settings in Your Project

**`DIVPBASE__CSR_Automation_Configuration__c`** — Trigger Bypass

```apex
// From TriggerHandler.cls
DIVPBASE__CSR_Automation_Configuration__c triggerSetting = 
    DIVPBASE__CSR_Automation_Configuration__c.getInstance();

if (triggerSetting.DIVPBASE__Triggers__c) {
    return;  // Bypass ALL triggers via admin toggle
}
```

**`DIVPBASE__Platform_Events_Factory_Settings__c`** — Platform Event Config

```apex
DIVPBASE__Platform_Events_Factory_Settings__c settings = 
    DIVPBASE__Platform_Events_Factory_Settings__c.getInstance('Default');
String wrapperClass = settings.DIVPBASE__Wrapper_Class__c;
```

### Custom Metadata Types in Your Project

**`DIVPBASE__CSR_Status_Configuration__mdt`** — Status Rules

```apex
// CSRStatusConfigurationMdtService.cls
public static String CSR_STATUS_CONFIGURATION_MDT = 'DIVPBASE__CSR_Status_Configuration__mdt';

// Service retrieves status config to drive workflow transitions
public List<CSRStatusConfigurationMdtDto> getCustomMetadataRecords(QueryContext qc) {
    return (List<CSRStatusConfigurationMdtDto>) JSON.deserialize(
        JSON.serialize(super.getCustomMetadataRecords(CSR_STATUS_CONFIGURATION_MDT, qc)),
        List<CSRStatusConfigurationMdtDto>.class
    );
}
```

**`DIVPBASE__CSR_Navigation_Configuration__mdt`** — Navigation Config

```apex
// CSRNavigationConfigurationMdtService.cls
private static String CSR_NAVIGATION_CONFIGURATION_MDT = 'DIVPBASE__CSR_Navigation_Configuration__mdt';
// Drives which navigation items appear in the UI
```

**`CSR_Form_Rule__mdt`** — Validation Rules as Metadata

```apex
// Form validation rules stored as Custom Metadata
// Rules like: "Show field X only when field Y = 'Value'"
// Allows rules to be deployed and updated without code changes
```

**Custom Metadata records in source:**
- `ActionSecurityConfiguration.Action_Test.md-meta.xml`
- `CSR_Form_Rule.Product_local_Rule_for_Vaccine.md-meta.xml`
- `CSR_Form_Rule.When_Parent_Is_Not_Female.md-meta.xml`

### `CustomMetadataRecordBaseService` — Base Class for CMT Services

```apex
// Base class for all CMT services
public with sharing class CustomMetadataRecordBaseService {
    
    // Create CMT records via Metadata API (asynchronous!)
    public Id createMetadataRecords(Map<String, Object> fieldMap) {
        // Uses Metadata API callout to create CMT records
        // Cannot use DML for CMT — must use Metadata API
        return Metadata.Operations.enqueueDeployment(container, callback);
    }
    
    // Helper to convert DTO to Metadata format
    public Map<String, Object> convertDtoToMap(String metadataType, Object dto) {
        // Serializes DTO to field map for Metadata API
    }
}
```

> **Important:** Custom Metadata records **cannot be created with DML** (`insert`, `update`). They must be created via the **Metadata API** asynchronously. This is why `CustomMetadataRecordBaseService` uses `Metadata.Operations.enqueueDeployment()`.

---

## 4️⃣ Revision Notes

```
CUSTOM SETTINGS
───────────────
• Runtime configuration data
• getInstance() — no SOQL, free query
• Types: Hierarchy (org/profile/user), List (key-value)
• NOT deployable (stays in org)
• Good for: feature flags, user preferences, bypass switches

CUSTOM METADATA TYPES
─────────────────────
• Configuration as metadata
• DEPLOYABLE (change sets, SFDX, packages)
• SOQL queryable: SELECT Id FROM MyMdt__mdt
• Also: MyMdt__mdt.getAll() / getInstance()
• Cannot DML — use Metadata API for create/update
• Used in Validation Rules, Flows, Apex
• Ships with managed packages

KEY DIFFERENCE
──────────────
Custom Settings records → NOT deployed (stays in org)
Custom Metadata records → DEPLOYED (moves with metadata)

YOUR PROJECT
────────────
Custom Settings:
  DIVPBASE__CSR_Automation_Configuration__c — trigger bypass
  DIVPBASE__Platform_Events_Factory_Settings__c — PE config

Custom Metadata Types:
  DIVPBASE__CSR_Status_Configuration__mdt — workflow status rules
  DIVPBASE__CSR_Navigation_Configuration__mdt — navigation config
  CSR_Form_Rule__mdt — form validation rules
  ActionSecurityConfiguration__mdt — action security
  
Services:
  CSRStatusConfigurationMdtService.cls
  CSRNavigationConfigurationMdtService.cls
  CustomMetadataRecordBaseService.cls — base for all CMT services
  CustomMetadataRecordFactory.cls — factory pattern
```
