# 🎯 Question 32: What are Managed Packages?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"A Managed Package is a container of Salesforce components (Apex, objects, fields, LWC, etc.) that is distributed through AppExchange or directly to customers. It has a namespace prefix that prevents naming conflicts with the installing org's components. The package code is protected — customers can't see or modify Apex source code. In our project, we work with the `DIVPBASE` managed package — it provides the core pharmacovigilance framework including base objects, classes, and configurations. Our package is `namespace_tivpcore` with custom components that extend `DIVPBASE`."*

---

## 2️⃣ Concept Explanation

### Managed vs Unmanaged Package

| Feature | Managed | Unmanaged |
|---------|---------|-----------|
| Namespace | ✅ Required | ❌ No namespace |
| Code visible | ❌ No (protected) | ✅ Yes |
| Upgradeable | ✅ Yes | ❌ No |
| AppExchange | ✅ Yes | Limited |
| IP protection | ✅ Yes | ❌ No |
| Subscriber can modify | ❌ No | ✅ Yes |
| Deprecate components | ✅ Yes | ❌ |

### Namespace Prefix

```apex
// When DIVPBASE package is installed in your org, all its components get
// the DIVPBASE__ prefix:
DIVPBASE__CSR_Status_Configuration__mdt  // Custom Metadata Type
DIVPBASE__CSR_Automation_Configuration__c // Custom Setting
DIVPBASE__Job_Log__c                      // Custom Object
DIVPBASE__Patient_Name__c                // Custom Field

// Your package uses namespace_tivpcore
// But in source code, local components don't need the prefix
// Only cross-package references need it
```

### Package Versioning

```
1.0 → Initial release
1.1 → Minor update (new fields, new classes)
2.0 → Major update (structural changes)

// Subscriber org: package updates don't break existing customizations
// (if package follows upgrade rules)
```

### Key Rules for Managed Packages

1. **Cannot delete components** in a released managed package — only deprecate
2. **Can add new components** — backward compatible
3. **Can add new fields** to existing objects
4. **Cannot remove required fields**
5. **Global classes** are accessible to subscribers; `public` classes are not
6. **`global` scope** is permanent in managed packages — cannot change to `public`

---

## 3️⃣ Project Implementation

### Your Project — Extending `DIVPBASE`

```
Architecture:
  DIVPBASE (Managed Package) → Base framework
       ↓
  namespace_tivpcore → Extends/customizes DIVPBASE
  
DIVPBASE provides:
  - Core object model (Case Safety Reports)
  - Base Apex framework (TriggerHandler, SimpleQuery)
  - Custom Metadata Types for configuration
  - Platform Events for async processing
  - Permission Sets and Profiles
  
namespace_tivpcore adds:
  - Custom workflow extensions
  - Additional validators
  - Local hierarchy processing
  - Customer-specific customizations
```

### `@NamespaceAccessible` — Key Annotation

```apex
// From RestUtility.cls — in your project
@NamespaceAccessible
public inherited sharing class RestUtility {
    
    @NamespaceAccessible
    public static Boolean skipLogCapture = false;
    
    @NamespaceAccessible
    public RestUtility(String namedCredential, String endpointPath) { ... }
}
```

**What `@NamespaceAccessible` means:**
- Allows classes/methods from OTHER namespaces (packages) to access these members
- Without it, the member is accessible only within the same namespace
- Critical for managed package extensibility

### `global` Classes

```apex
// From TriggerHandler.cls
global virtual with sharing class TriggerHandler {
    // 'global' means accessible from any namespace/org
    // This is part of the managed package framework
    // Subscribers can extend this class
}

// From SimpleQuery.cls
global class SimpleQuery {
    // Any subscriber org can call SimpleQuery.execute()
}

// From ApexSharingBase.cls
global virtual with sharing class ApexSharingBase {
    // Can be extended by subscriber code
}
```

---

## 4️⃣ Second Generation Packaging (2GP)

```
1GP (Legacy): Dev Hub not required, namespace in partner org
2GP (Modern): Dev Hub required, namespace in Dev Hub org

2GP advantages:
- Multiple packages per namespace
- Branch-based development
- CI/CD friendly
- sfdx force:package:create
- Dependencies declared in sfdx-project.json
```

---

## 5️⃣ Revision Notes

```
MANAGED PACKAGES
─────────────────
• Container of Salesforce components
• Namespace prefix: DIVPBASE__, MyPkg__, etc.
• Code protected (subscribers can't see Apex)
• Upgradeable via AppExchange / install URL
• Cannot delete components — only deprecate

ACCESS MODIFIERS IN PACKAGES
──────────────────────────────
global → accessible everywhere (subscriber orgs)
public → accessible within same namespace
@NamespaceAccessible → public but accessible across namespaces

RULES
─────
• Once global, always global (can't downgrade)
• Cannot delete fields/objects from released managed package
• Can add new fields/classes (backward compatible)
• Global class changes require full API version consideration

YOUR PROJECT
────────────
• DIVPBASE namespace — base pharmacovigilance framework
• namespace_tivpcore — extends DIVPBASE
• TriggerHandler.cls — global virtual (extensible by subscribers)
• SimpleQuery.cls — global (callable from any namespace)
• ApexSharingBase.cls — global virtual (extensible)
• RestUtility.cls — @NamespaceAccessible
• Named Credentials: Mulesoft_credentials_(demo1/dev1/dit0/dit1/poc1)
```
