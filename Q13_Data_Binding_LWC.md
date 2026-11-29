# 🎯 Question 13: How Does Data Binding Work in LWC?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"Data binding in LWC works in one direction by default — from JavaScript to the template. When a property changes in JS, the template re-renders automatically. For input → component communication, you use event handlers like `onchange`. For public properties shared with parent components, you use `@api`. For reactive private properties with deep object/array mutations, you use `@track`. In our `casePollingManager`, the `@wire` decorator is used for reactive data binding to Apex — whenever `recordId` changes, the wire adapter re-fetches automatically."*

### 🔊 Detailed Answer (1–2 minutes)
> *"LWC uses one-way data binding unlike Aura which had two-way binding. This means data flows from JavaScript properties to the HTML template automatically — if you change a property in JS, the template re-renders. But the template doesn't push changes back to JS automatically.*
>
> *For reactive properties, any primitive property (string, number, boolean) is automatically reactive without any decorator — just declare it as a class property. For objects and arrays, in modern LWC (API 55+), they're also automatically reactive for property replacement. The `@track` decorator is only needed for deep mutation of nested object properties.*
>
> *`@api` is for public properties — parent components pass data down to child components via `@api`.*
>
> *`@wire` is a special decorator for declarative data binding to Apex methods or Wire Adapters. It automatically re-runs when input parameters marked with `$` change.*
>
> *In our `casePollingManager`, `@wire(getSobjectRecord, { recordId: '$recordId' })` automatically re-calls the Apex method whenever `recordId` changes — no manual refresh needed."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 One-Way vs Two-Way Binding

```
ONE-WAY (LWC default):
  JavaScript → Template (automatic re-render)
  Template → JavaScript (via events only)

TWO-WAY (Aura):
  JavaScript ⟺ Template (auto-sync both ways)
```

**Why LWC chose one-way:**
- More predictable data flow
- Easier to debug (data only moves one direction)
- Better performance (less automatic watching)
- Aligns with React/Angular unidirectional data flow pattern

---

### 📌 LWC Reactivity — The Three Decorators

#### `@api` — Public Property

```javascript
export default class MyChild extends LightningElement {
    @api caseId;  // Parent passes this value
    @api label = 'Default Label';  // Can have default
    
    // Parent usage:
    // <c-my-child case-id={parentCaseId}></c-my-child>
}
```

- Automatically reactive — when parent changes the value, component re-renders
- Makes a property publicly accessible
- Can be a property or a method (callable from parent)
- Primitive values only — objects/arrays are mutable references (careful!)

#### `@track` — Deep Reactive Private

```javascript
// In modern LWC (API 55+), @track is rarely needed
export default class MyComponent extends LightningElement {
    // Simple primitives — automatically reactive (no decorator needed)
    name = '';
    isLoading = false;
    count = 0;

    // Object — property REPLACEMENT is reactive (no @track needed)
    caseData = {};  // If you do: this.caseData = { ...newData } → reactive
    
    // But MUTATION inside object needs @track in older API versions
    @track nestedData = { level1: { level2: 'value' } };
    // this.nestedData.level1.level2 = 'new' → reactive with @track
    // Without @track, mutation may not trigger re-render in old API
}
```

> **Rule of thumb:** In API 55+, use `@track` only when mutating properties of a nested object. For everything else, just reassign the whole object: `this.data = { ...this.data, changed: 'value' }`.

#### `@wire` — Declarative Data Binding

```javascript
import { getRecord } from 'lightning/uiRecordApi';
import getCaseHistory from '@salesforce/apex/CaseService.getCaseHistory';

export default class MyComponent extends LightningElement {
    @api recordId;

    // Wire to Wire Adapter (Lightning Data Service)
    @wire(getRecord, { recordId: '$recordId', fields: ['Case.Status'] })
    caseRecord;  // Auto-populates with { data, error }

    // Wire to Apex method (must be cacheable=true)
    @wire(getCaseHistory, { caseId: '$recordId' })
    caseHistory;  // Auto-populates with { data, error }

    // Wire with function handler (more control)
    @wire(getCaseHistory, { caseId: '$recordId' })
    wiredHistory(result) {
        this.wiredResult = result;  // Store for refreshApex
        const { data, error } = result;
        if (data) { this.historyList = data; }
        if (error) { this.showError(error); }
    }
}
```

**`$` prefix in `@wire` params:**
- `'$recordId'` = reactive — when `recordId` changes, wire re-runs
- `'recordId'` = static — initial value only, doesn't re-run on change

---

### 📌 Template Expressions

```html
<template>
    <!-- Simple property binding -->
    <p>{name}</p>
    
    <!-- Computed getter -->
    <p>{fullName}</p>
    
    <!-- Boolean binding -->
    <template lwc:if={isLoading}>
        <lightning-spinner></lightning-spinner>
    </template>
    
    <!-- List binding -->
    <template for:each={items} for:item="item">
        <p key={item.id}>{item.name}</p>  <!-- key is REQUIRED in loops -->
    </template>
    
    <!-- Input with event handler (not two-way!) -->
    <lightning-input value={name} onchange={handleNameChange}></lightning-input>
</template>
```

```javascript
// JS side
name = 'John';

get fullName() {    // Getter — recalculates on every render
    return `${this.firstName} ${this.lastName}`;
}

handleNameChange(event) {
    this.name = event.detail.value;  // Explicit update back to JS
}
```

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. `casePollingManager` — `@wire` with Function Handler

**File:** `force-app/main/default/lwc/casePollingManager/casePollingManager.js`

```javascript
// @wire with function form — stores result for refreshApex later
@wire(getSobjectRecord, { recordId: '$recordId' })  // '$recordId' = reactive
wiredCaseRecord(result) {
    this.wiredCaseRecordResult = result;  // Store for manual refreshApex
    const { data, error } = result;
    
    if (data?.isDataRetrieved) {
        this.csrData = data;
        // Check if record was modified
        if (this.isRecordModified(data.lastModifiedDate)) {
            this.dispatchEvent(new RefreshEvent());
        }
    }
}
```

**What this demonstrates:**
1. `'$recordId'` prefix → reactive parameter, wire re-runs when `recordId` changes
2. Function-form wire → stores result in `wiredCaseRecordResult` for `refreshApex()`
3. Property-form wire vs function-form wire: function gives more control

### B. `medicalReview` — Multiple `@wire` and Reactive Properties

**File:** `force-app/main/default/lwc/medicalReview/medicalReview.js`

```javascript
import { LightningElement, track, wire } from 'lwc';
import { CurrentPageReference } from 'lightning/navigation';
import { getRecord } from 'lightning/uiRecordApi';
import userId from '@salesforce/user/Id';
import USER_NAME from '@salesforce/schema/User.Name';

export default class MedicalReview extends LightningElement {
    // @wire to get current page context
    @wire(CurrentPageReference)
    currentPageReference;

    // @wire to Lightning Data Service — no Apex needed
    @wire(getRecord, { recordId: '$userId', fields: [USER_NAME] })
    userRecord;

    // @track for nested reactive data  
    @track filterData = {
        caseNumber: null,
        dateFrom: null,
        dateTo: null
    };
}
```

**What this shows:**
- `@wire(CurrentPageReference)` — reacts to URL/navigation changes
- `@wire(getRecord)` — LDS adapter, no custom Apex needed for user data
- `@track filterData` — deep tracking for nested object mutations

---

## 4️⃣ Real-Time Business Scenario

### Real-Time Case Data in Medical Review

**Requirement:**
The medical review dashboard must show fresh case data whenever the reviewer navigates to a different case record or the case status changes.

**Data Binding Solution:**

```javascript
// 1. @api recordId — reacts to record page context
@api recordId;

// 2. @wire with $ prefix — auto-refreshes when recordId changes
@wire(getMedicalReviewData, { caseId: '$recordId' })
medicalReviewData;

// 3. Manual refresh for user action (not auto-triggered)
async handleRefreshClick() {
    await refreshApex(this.wiredResult);
}

// 4. @track for filter state (mutated internally)
@track filters = { status: null, dateFrom: null };

handleFilterChange(event) {
    // Mutating nested property — @track detects this
    this.filters.status = event.detail.value;
}
```

---

## 5️⃣ Technical Deep Dive

### `refreshApex` — Manual Wire Cache Refresh

```javascript
import { refreshApex } from '@salesforce/apex';

// Store the wire result reference
@wire(getCaseData, { caseId: '$recordId' })
wiredCaseData(result) {
    this.wiredResult = result;  // Must store this!
}

// After DML, manually refresh
async handleSave() {
    await saveCase({ caseId: this.recordId });
    await refreshApex(this.wiredResult);  // Clears cache, re-fetches
}
```

### Computed Getters — Derived Reactive Data

```javascript
// Getters recompute on every render
get displayStatus() {
    return this.status?.toLowerCase() === 'open' ? 'Active' : 'Inactive';
}

get hasData() {
    return this.caseData?.data != null && !this.caseData?.error;
}

// In template:
// <template lwc:if={hasData}> ... </template>
```

---

## 6️⃣ Code Example

```javascript
import { LightningElement, api, track, wire } from 'lwc';
import { refreshApex } from '@salesforce/apex';
import getCaseData from '@salesforce/apex/CaseService.getCaseData';

export default class DataBindingDemo extends LightningElement {
    // 1. @api — public, parent sets this
    @api recordId;

    // 2. Simple property — automatically reactive
    caseStatus = '';
    isLoading = false;

    // 3. @track — needed for nested mutations
    @track filters = { status: '', priority: '' };

    // 4. Wire stored result — for refreshApex
    wiredResult;

    // 5. @wire — reactive to recordId changes ($ prefix)
    @wire(getCaseData, { caseId: '$recordId' })
    wiredCase(result) {
        this.wiredResult = result;
        if (result.data) { this.caseStatus = result.data.Status; }
    }

    // 6. Computed getter — derived reactive data
    get statusLabel() {
        return this.caseStatus === 'Closed' ? '✅ Closed' : '⏳ Open';
    }

    // 7. Event handler — template → JS (not two-way!)
    handleFilterChange(event) {
        this.filters.status = event.detail.value;  // @track detects mutation
    }

    // 8. Manual refresh after DML
    async handleSave() {
        // ... save logic ...
        await refreshApex(this.wiredResult);  // Clear cache, re-fetch
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **Is LWC one-way or two-way binding?** | One-way by default — JS→template automatically; template→JS via events |
| 2 | **When do you need `@track`?** | Only when mutating nested object properties — not needed for primitives or object reassignment |
| 3 | **What does `$` prefix in `@wire` mean?** | Reactive parameter — wire re-runs automatically when this property changes |
| 4 | **What is `refreshApex`?** | Utility to clear wire cache and re-fetch data after DML |
| 5 | **Can you use `@wire` with non-cacheable Apex?** | No — `@wire` only works with `@AuraEnabled(cacheable=true)` |
| 6 | **What is a computed getter?** | A JS `get` function whose result is used in template — recomputes on every render |
| 7 | **What is the `key` attribute in `for:each`?** | Required unique identifier for each list item — helps LWC optimize DOM updates |
| 8 | **What is the difference between wire property and wire function?** | Property form = `{ data, error }` auto-populated; Function form = called on each update with full control |
| 9 | **Can `@api` be a method?** | Yes — `@api` can decorate methods, making them callable from parent |
| 10 | **What is `{!v.attribute}` in Aura vs `{property}` in LWC?** | Aura uses `{!v.}` for two-way binding; LWC uses `{}` for one-way binding |

---

## 9️⃣ Project-Based Interview Explanation

> *"In our `casePollingManager` LWC, data binding is at the core of how the component works. The `@api recordId` receives the record ID from the page context. The `@wire(getSobjectRecord, { recordId: '$recordId' })` decorator uses the `$` prefix to make it reactive — whenever the user navigates to a different case record, the wire automatically re-fetches and the component checks if polling should restart.*
>
> *In `medicalReview`, we use `@track` for the filter object because we mutate its properties directly (like `this.filters.caseNumber = value`). We also use computed getters extensively to derive display values from raw data — things like whether certain timeline sections are visible based on case type."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║          DATA BINDING IN LWC — REVISION NOTES            ║
╚══════════════════════════════════════════════════════════╝

ONE-WAY BINDING
────────────────
JS → Template: automatic when property changes
Template → JS: via event handlers (onchange, onclick, etc.)

THREE DECORATORS
────────────────
@api    = public, parent-set, reactive
@track  = deep reactive (nested mutations)
@wire   = declarative Apex/adapter binding (cacheable=true only)

REACTIVE BY DEFAULT (API 55+)
──────────────────────────────
All class properties are reactive for primitive changes
and for OBJECT REPLACEMENT (this.obj = newObj)
Only deep MUTATIONS need @track

$ PREFIX IN @WIRE
─────────────────
'$recordId' → reactive; wire re-runs when recordId changes
'recordId'  → static; wire only runs once with initial value

REFRESH WIRE
─────────────
refreshApex(this.wiredResult) — clears cache, re-fetches
Must store wire result first: wiredCase(result) { this.wiredResult = result }

GETTERS
───────
get statusLabel() { return ...; }
Recomputes on every render; use for derived display values

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• casePollingManager: @wire(getSobjectRecord, { recordId: '$recordId' })
• medicalReview: @wire(CurrentPageReference), @wire(getRecord)
• medicalReview: @track filterData for nested filter mutations
• Pattern: store wiredResult → use refreshApex after data changes
```

---

*📌 Next: [Q14 — What is Apex? Why is it used?](./Q14_What_is_Apex.md)*
