# 🎯 Question 16: What is the Difference Between @AuraEnabled(cacheable=true) and Non-Cacheable?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"`@AuraEnabled(cacheable=true)` marks an Apex method as read-only and cacheable. The result is stored in Salesforce's client-side cache, reducing server round-trips on repeated calls. It can be used with the `@wire` decorator in LWC for reactive data binding. The critical restriction is: NO DML operations allowed inside a cacheable method. `@AuraEnabled` without cacheable (the default is false) can perform DML and must be called imperatively — not with `@wire`. In our project, `BasePollingManager.getSobjectRecord` uses cacheable=true for `@wire` polling, while form save methods use cacheable=false since they insert/update records."*

### 🔊 Detailed Answer (1–2 minutes)
> *"The `cacheable=true` parameter tells Salesforce two things: first, this method is safe to cache (meaning it doesn't change data), and second, it can be used with LWC's `@wire` decorator for reactive data fetching.*
>
> *When `cacheable=true` is set, Salesforce caches the response on the client side. If the same method is called with the same parameters, it returns the cached result instead of making a server call. This improves performance significantly for read-heavy operations.*
>
> *`cacheable=false` is the default. These methods can perform any operations including DML, but must be called imperatively using JavaScript promises — `.then().catch()` pattern. They cannot be used with `@wire`.*
>
> *A key point: if you need to refresh `@wire` data after a DML operation (like after saving a form), you use `refreshApex()` to clear the cache and re-fetch.*
>
> *In our project, `BasePollingManager.getSobjectRecord` is `cacheable=true` — perfect for `@wire` in `casePollingManager` LWC. But our form save operations in `FormController` are `cacheable=false` because they perform DML to save case data."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 `@AuraEnabled` — The Bridge Between Apex and UI

`@AuraEnabled` annotation exposes an Apex method to:
- Lightning Web Components (via `@wire` or imperative)
- Aura Components (via `component.get('c.methodName')`)

```apex
@AuraEnabled(cacheable=true)
public static List<Case> getCases() { ... }  // For @wire

@AuraEnabled  // cacheable defaults to false
public static Result saveCase(String data) { ... }  // For imperative
```

---

### 📌 `cacheable=true` vs `cacheable=false`

| Feature | `cacheable=true` | `cacheable=false` (default) |
|---------|-----------------|---------------------------|
| **DML allowed?** | ❌ No | ✅ Yes |
| **Works with `@wire`?** | ✅ Yes | ❌ No |
| **Response cached?** | ✅ Yes (client-side) | ❌ No |
| **Call pattern** | `@wire` or imperative | Imperative only |
| **Performance** | Better (reduces server calls) | Standard |
| **Use for** | Read-only data fetching | CRUD operations |
| **If DML added** | Runtime exception at save | No issue |

---

### 📌 `@wire` Pattern (cacheable=true only)

```javascript
import getCaseData from '@salesforce/apex/CaseService.getCaseData';

@wire(getCaseData, { caseId: '$recordId' })
caseData;  // Automatically { data: ..., error: ... }
```

- **Declarative** — framework calls it automatically
- **Reactive** — re-runs when `'$recordId'` changes
- **Cached** — same params = same cached result (until `refreshApex`)

---

### 📌 Imperative Pattern (both cacheable values)

```javascript
import getCaseData from '@salesforce/apex/CaseService.getCaseData';
import saveCase from '@salesforce/apex/CaseService.saveCase';

// Imperative call for cacheable=false (DML)
async handleSave() {
    try {
        const result = await saveCase({ caseData: JSON.stringify(this.formData) });
        // Handle result
    } catch (error) {
        // Handle error
    }
}

// Imperative call for cacheable=true (also works)
async loadData() {
    try {
        this.data = await getCaseData({ caseId: this.recordId });
    } catch (error) {
        this.error = error;
    }
}
```

---

### 📌 Cache Invalidation with `refreshApex`

```javascript
import { refreshApex } from '@salesforce/apex';

// Store the wire result
@wire(getCaseData, { caseId: '$recordId' })
wiredCase(result) {
    this.wiredResult = result;
}

// After DML, manually clear cache and re-fetch
async handleSave() {
    await saveCase({ data: this.caseData });   // DML via imperative
    await refreshApex(this.wiredResult);       // Clears cache, re-fetches
}
```

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. `cacheable=true` — Read Methods

**File:** `force-app/main/default/classes/BasePollingManager.cls`

```apex
@AuraEnabled(cacheable=true)
public static Map<String, Object> getSobjectRecord(Id recordId) {
    // Returns Case or CSR_Local record with key fields
    // READ ONLY — no DML
    // Used with @wire in casePollingManager LWC
}

@AuraEnabled(cacheable=true)
public static Map<String, Object> fetchPollingConfigurations() {
    // Returns polling interval from Custom Settings
    // Cached — settings don't change frequently
}
```

**Used in LWC as:**
```javascript
@wire(getSobjectRecord, { recordId: '$recordId' })
wiredCaseRecord(result) { ... }
```

**File:** `force-app/main/default/classes/CaseBackwardsRoutingController.cls`

```apex
@AuraEnabled(Cacheable=true)  // Note: Salesforce is case-insensitive for 'Cacheable'
public static BackwardsRoutingData getCaseRoutingData(Id caseId) { ... }
```

**File:** `force-app/main/default/classes/CaseErrorAndWarningController.cls`

```apex
@AuraEnabled(cacheable=true)
public static List<ErrorDto> getCaseErrors(Id caseId) { ... }
```

**File:** `force-app/main/default/classes/CSR_GridController.cls`

```apex
@AuraEnabled(cacheable=true)
public static GridData getGridData(String objectName, String filters) { ... }
```

### B. `cacheable=false` — Write Methods

**File:** `force-app/main/default/classes/FormController.cls`

```apex
@AuraEnabled(Cacheable=true)   // Line 44 — for read-only form config
public static FormConfig getFormConfiguration(String formType) { ... }

@AuraEnabled(Cacheable=false)  // Line 3057 — for form save with DML
public static Result saveFormData(String formData) { ... }
```

**File:** `force-app/main/default/classes/CaseGatewayService.cls`

```apex
@AuraEnabled(cacheable = true)  // Note: space around = is fine
public static CaseData getCaseHierarchy(Id caseId) { ... }
```

---

## 4️⃣ Real-Time Business Scenario

### Medical Review Form Pattern

**Case Safety Report Form needs:**
1. Load form configuration (field definitions, section structure) → `cacheable=true`
2. Load current case data → `cacheable=true` with `@wire`
3. Load validation errors → `cacheable=true`
4. Save form data with DML → `cacheable=false` with imperative call
5. After save, refresh the cached case data → `refreshApex()`

```javascript
// Load form config — cached, doesn't change often
@wire(getFormConfiguration, { formType: 'DRUG_CASE' })
formConfig;

// Load case data — reactive to recordId
@wire(getCaseData, { caseId: '$recordId' })
wiredCaseData(result) {
    this.wiredResult = result;
}

// Save — imperative, DML inside
async handleSave(event) {
    try {
        await saveFormData({ caseId: this.recordId, data: this.formValues });
        // Refresh wired data to show updated values
        await refreshApex(this.wiredResult);
        this.showToast('Success', 'Case saved', 'success');
    } catch (error) {
        this.showToast('Error', error.body.message, 'error');
    }
}
```

---

## 5️⃣ Technical Deep Dive

### What Happens When You Add DML to cacheable=true?

```apex
// ❌ THIS WILL THROW A RUNTIME ERROR
@AuraEnabled(cacheable=true)
public static List<Case> getCasesAndUpdate() {
    List<Case> cases = [SELECT Id, Status FROM Case LIMIT 10];
    for (Case c : cases) { c.Status = 'Open'; }
    update cases;  // ← Throws: System.AuraHandledException
    return cases;
}
```

Salesforce throws: `System.AuraHandledException: Read-only database transaction`

### How Client-Side Cache Works

```
First call: getCaseData({caseId: '001...'})
  ↓ 
Server call → result cached by LWC framework
  ↓
Second call with same params: getCaseData({caseId: '001...'})
  ↓
Returns from CACHE — no server call
  ↓
refreshApex() → clears cache → next call goes to server
```

---

## 6️⃣ Code Example

```apex
// ═══════════════════════════════════════════════════════
// APEX — Both cacheable and non-cacheable in one class
// ═══════════════════════════════════════════════════════
public with sharing class CaseDemoController {

    // READ ONLY — cacheable=true for @wire usage
    @AuraEnabled(cacheable=true)
    public static Case getCaseDetails(Id caseId) {
        List<Case> cases = [
            SELECT Id, CaseNumber, Status, Priority, Subject
            FROM Case
            WHERE Id = :caseId
            LIMIT 1
        ];
        return cases.isEmpty() ? null : cases[0];
    }

    // WRITE — cacheable=false (default) for DML
    @AuraEnabled
    public static String updateCaseStatus(Id caseId, String newStatus) {
        try {
            Case c = new Case(Id = caseId, Status = newStatus);
            update c;  // DML allowed when cacheable is false
            return 'SUCCESS';
        } catch (DmlException e) {
            throw new AuraHandledException(e.getMessage());
        }
    }
}
```

```javascript
// LWC usage
import getCaseDetails from '@salesforce/apex/CaseDemoController.getCaseDetails';
import updateCaseStatus from '@salesforce/apex/CaseDemoController.updateCaseStatus';
import { refreshApex } from '@salesforce/apex';

export default class CaseDemo extends LightningElement {
    @api recordId;
    wiredResult;

    // @wire only works because cacheable=true
    @wire(getCaseDetails, { caseId: '$recordId' })
    wiredCase(result) {
        this.wiredResult = result;
    }

    async handleClose() {
        // Imperative — DML method
        await updateCaseStatus({ caseId: this.recordId, newStatus: 'Closed' });
        // Refresh the @wire cache
        await refreshApex(this.wiredResult);
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **Can you use `@wire` with `cacheable=false`?** | No — `@wire` requires `cacheable=true` |
| 2 | **What happens if DML is in a `cacheable=true` method?** | Runtime exception: `System.AuraHandledException: Read-only database transaction` |
| 3 | **What is `refreshApex`?** | LWC utility that clears the wire cache and re-fetches data from the server |
| 4 | **How do you call a non-cacheable method from LWC?** | Imperatively using JS promise: `methodName({params}).then().catch()` |
| 5 | **Can `cacheable=true` methods query data?** | Yes — SOQL is allowed; only DML is prohibited |
| 6 | **Is cacheable the same as client-side caching?** | Yes — the response is stored in the LWC client-side cache until refreshed |
| 7 | **What is `AuraHandledException`?** | A special Apex exception whose `getMessage()` is shown to the UI user |
| 8 | **What is imperative Apex in LWC?** | Calling Apex methods directly in JS using promises/async-await |
| 9 | **Can you call `cacheable=true` imperatively?** | Yes — but `@wire` is preferred for reactivity |
| 10 | **What is the default of `cacheable` in `@AuraEnabled`?** | `false` — you must explicitly write `cacheable=true` to enable it |

---

## 8️⃣ Tricky Questions & Common Mistakes

### ❌ Mistake: "cacheable=true makes the data never refresh"
> Wrong. `refreshApex()` clears the cache and forces a fresh server call. Also, if the `@wire` reactive parameters change (like `recordId`), the wire re-runs automatically.

### ❌ Tricky: "Can you use SOQL in cacheable=true?"
> Yes! SOQL for READ is completely fine. Only DML (insert, update, delete, upsert, merge) is prohibited.

### ❌ Tricky: "Does cacheable=true improve performance for all calls?"
> Only for repeated calls with the same parameters. The first call always goes to the server. Subsequent calls with identical parameters hit the cache.

---

## 9️⃣ Project-Based Interview Explanation

> *"Our project clearly separates read and write Apex methods. `BasePollingManager.getSobjectRecord` is `cacheable=true` — it's used with `@wire` in `casePollingManager` to reactively check if the Case record has been modified. The polling mechanism calls `refreshApex()` on a timer to periodically clear the cache and re-fetch, then checks the `LastModifiedDate` to detect changes.*
>
> *Form save operations in `FormController` are `cacheable=false` because they perform DML to save patient data, drug information, and reaction data. After save, the LWC calls `refreshApex()` on the wired data to show the user the latest saved state.*
>
> *This separation is critical — mixing DML into a `cacheable=true` method would cause a runtime exception and break the form submission flow."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║       @AuraEnabled CACHEABLE — REVISION NOTES            ║
╚══════════════════════════════════════════════════════════╝

cacheable=true
───────────────
• READ ONLY — no DML allowed
• Works with @wire decorator in LWC
• Response cached client-side
• Use for: data fetching, lookups, config reads

cacheable=false (default)
─────────────────────────
• DML allowed (insert, update, delete, upsert)
• Imperative calls only (.then().catch() / async-await)
• Cannot use with @wire
• Use for: saves, updates, deletes

REFRESHAPEX
───────────
• Clears @wire cache and re-fetches
• Must store wire result first: wiredCase(result) { this.wiredResult = result; }
• Call after DML: await refreshApex(this.wiredResult)

CALL PATTERNS
─────────────
@wire(getMethod, {param: '$prop'})  → cacheable=true only
wiredResult({ data, error }) { ... }

await methodName({ param: value })  → both cacheable values
  .then(result => { ... })
  .catch(error => { ... })

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
cacheable=true:
  BasePollingManager.getSobjectRecord → @wire in casePollingManager
  BasePollingManager.fetchPollingConfigurations
  CaseBackwardsRoutingController.getCaseRoutingData
  CaseErrorAndWarningController.getCaseErrors
  CSR_GridController.getGridData

cacheable=false:
  FormController.saveFormData → DML for case data save
  CaseDemoController.updateCaseStatus → DML
```

---

*📌 Next: [Q17 — What are SOQL and SOSL? How are they different?](./Q17_SOQL_vs_SOSL.md)*
