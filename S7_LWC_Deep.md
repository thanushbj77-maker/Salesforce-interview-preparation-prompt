# 📘 Section 7: Lightning Web Components (LWC) — Deep Dive

> **Experience Level:** 4.4–5 Years | **Skips:** Basic LWC intro already in Q10–Q13

---

## Q1: LWC Architecture vs Aura Architecture

```
AURA ARCHITECTURE (Legacy):
  Component = .cmp + Controller.js + Helper.js + Style.css + Design.xml
  Built on Aura framework ($A.enqueueAction, component.get/set)
  Two-way data binding: {!v.attribute}
  Event system: Aura events (Application, Component)
  Performance: Framework overhead per component
  Shadow DOM: Partial (Locker Service)

LWC ARCHITECTURE (Modern):
  Component = .html + .js + .css + .js-meta.xml
  Built on Web Standards (Custom Elements, Shadow DOM, ES6 Modules)
  Reactive properties: @api, @track, @wire
  Event system: Native CustomEvent, Lightning Message Service
  Performance: Leaner, compile-time optimizations
  Shadow DOM: Full native Shadow DOM
  Test: Jest (industry-standard)

WHY LWC IS PREFERRED:
  Faster rendering (native Shadow DOM vs polyfill)
  Standard JavaScript (no $A.xxx)
  Jest testing (not custom Aura test framework)
  Better performance for complex UIs
  Salesforce standard components built on LWC
```

---

## Q2: `@api`, `@track`, `@wire` — Reactivity Explained

```javascript
// @api — PUBLIC property (parent-to-child data binding, component contract)
// Reactive: child re-renders when parent updates this value
import { LightningElement, api } from 'lwc';

export default class MyChild extends LightningElement {
    @api recordId;    // Set by parent: <c-my-child record-id={caseId}></c-my-child>
    @api status;      // Can also be set via URL property or App Builder
    
    // @api methods can be called by parent:
    @api refresh() {
        this.loadData();
    }
}

// @track — PRIVATE reactive (force re-render on DEEP object changes)
// In modern LWC: @track mostly not needed — assignments are reactive by default
// ONLY needed for: deep mutations of object properties or array items

import { LightningElement, track } from 'lwc';
export default class MyComp extends LightningElement {
    // ❌ NOT reactive (deep mutation):
    myObject = { name: 'John' };   // this.myObject.name = 'Jane' won't re-render
    
    // ✅ WITH @track: deep mutation IS reactive:
    @track filterData = { status: 'Open', country: 'US' };
    // this.filterData.status = 'Closed' → triggers re-render ✅
    
    // ✅ WITHOUT @track: reassignment IS reactive:
    myList = [];
    addItem(item) {
        this.myList = [...this.myList, item];  // Reassignment → re-renders ✅
        // this.myList.push(item);             // Mutation → NO re-render ❌
    }
}

// @wire — DECLARATIVE data fetching (connects to Apex or UI API)
// Reactive: re-fetches when reactive properties change
import { LightningElement, wire, api } from 'lwc';
import getSobjectRecord from '@salesforce/apex/BasePollingManager.getSobjectRecord';

export default class CasePolling extends LightningElement {
    @api recordId;  // $ prefix makes it reactive
    
    @wire(getSobjectRecord, { recordId: '$recordId' })  // $ = reactive
    wiredCase({ data, error }) {
        if (data) this.caseData = data;
        if (error) this.error = error;
    }
    
    // When recordId changes → wire automatically re-fetches ✅
}
```

---

## Q3: LWC Lifecycle Hooks — Order and When Called

```javascript
// COMPLETE LIFECYCLE ORDER:
// 1. constructor()      — DOM not ready, can't access template
// 2. connectedCallback() — component added to DOM, can call Apex
// 3. render()          — returns template (rarely overridden)
// 4. renderedCallback() — DOM rendered, can access template elements
// 5. disconnectedCallback() — component removed from DOM, cleanup
// 6. errorCallback(error, stack) — catches errors from child components

export default class CasePollingManager extends LightningElement {
    pollingTimer;
    
    constructor() {
        super();
        // ❌ Cannot access this.template here
        // ✅ Initialize primitive properties
        this.pollingInterval = 5000;
    }
    
    connectedCallback() {
        // ✅ Component is in DOM
        // ✅ Call Apex, wire, subscribe to events, start timers
        this.startPolling();         // Start polling when added to DOM
        this.subscribeLMS();         // Subscribe to Lightning Message Service
    }
    
    renderedCallback() {
        // ✅ DOM is rendered — can access this.template.querySelector()
        // ⚠️ Called EVERY render — use a flag to run once
        if (!this.isRendered) {
            this.isRendered = true;
            const chart = this.template.querySelector('.chart-container');
            // Initialize third-party chart library
        }
    }
    
    disconnectedCallback() {
        // ✅ Cleanup: clear timers, unsubscribe from events
        clearTimeout(this.pollingTimer);   // ✅ From your project
        this.unsubscribeLMS();
    }
    
    errorCallback(error, stack) {
        // Catches errors from CHILD components
        console.error('Child error:', error, stack);
    }
}
```

---

## Q4: `connectedCallback()` vs `renderedCallback()`

| Feature | `connectedCallback()` | `renderedCallback()` |
|---------|----------------------|----------------------|
| When called | Once, when added to DOM | After every render |
| Template ready | ❌ No | ✅ Yes |
| Use for | Init, Apex calls, event subscriptions | Access template, initialize JS libs |
| Call frequency | Once | Multiple times |
| Use flag? | Not needed | ✅ Yes (prevent repeated init) |

---

## Q5: Wire Service — When to Use vs Imperative Apex

```javascript
// WIRE — Declarative, automatic, cached, re-fetches on reactive prop change
// Requires: @AuraEnabled(cacheable=true)
// Use when: data needed on page load, re-fetch when ID changes
import { wire } from 'lwc';
import getSobjectRecord from '@salesforce/apex/BasePollingManager.getSobjectRecord';

@wire(getSobjectRecord, { recordId: '$recordId' })
wiredRecord;    // Shorthand: accesses wiredRecord.data / wiredRecord.error

// IMPERATIVE — Manual call, full control, can call DML methods
// Requires: any @AuraEnabled method (cacheable or not)
// Use when: on button click, with user-provided params, need to handle loading state
import getSobjectRecord from '@salesforce/apex/BasePollingManager.getSobjectRecord';

handleSearch() {
    this.isLoading = true;
    getSobjectRecord({ recordId: this.recordId })
        .then(data => {
            this.caseData = data;
            this.isLoading = false;
        })
        .catch(error => {
            this.error = error.body.message;
            this.isLoading = false;
        });
}

// RULE:
// @wire: read-only data, page load, reactive (changes with @api props)
// Imperative: user action, DML, need loading state, complex params
```

---

## Q6: Why Must @wire Apex Be `cacheable=true`?

```
Wire service needs cacheable=true because:
1. Wire responses are CACHED in browser and Salesforce CDN
2. Wire re-uses cached response before making new server call
3. cacheable=false methods can't be cached (they may have side effects)
4. If you try @wire with cacheable=false → Salesforce throws error

cacheable=true means:
  - No DML, no state changes
  - Safe to cache (same input = same output)
  - Browser can serve from cache without server call
  - 15-minute cache TTL

@AuraEnabled(cacheable=true)  // ← Required for @wire ✅
public static Case getCase(Id caseId) { ... }

@AuraEnabled  // cacheable=false (default)
public static void saveCase(Case c) { ... }  // Cannot use with @wire ❌
```

---

## Q7: `refreshApex()` — When and How

```javascript
import { LightningElement, wire } from 'lwc';
import { refreshApex } from '@salesforce/apex';
import getSobjectRecord from '@salesforce/apex/BasePollingManager.getSobjectRecord';

export default class CasePolling extends LightningElement {
    wiredCaseResult;  // Store the wire result for refreshApex
    
    @wire(getSobjectRecord, { recordId: '$recordId' })
    wiredCase(result) {
        this.wiredCaseResult = result;  // ✅ Store the whole result object
        if (result.data) this.caseData = result.data;
        if (result.error) this.error = result.error;
    }
    
    handleRefresh() {
        refreshApex(this.wiredCaseResult);  // ✅ Clears cache, re-fetches
    }
}

// In your project: casePollingManager.js uses refreshApex after detecting
// case changes via Platform Event subscription to force UI refresh

// WHEN TO USE refreshApex():
// After saving data that affects the wire query result
// After Platform Event indicates record has changed
// When user explicitly clicks "Refresh"
```

---

## Q8: Parent-Child Communication in LWC

```javascript
// PARENT TO CHILD: via @api property or @api method
// Parent sets property → child @api property receives it

// parent.html
<template>
    <c-child-comp 
        record-id={caseId}          // Property passing
        status-filter="Open">       // Literal value
    </c-child-comp>
</template>

// parent.js — call child method via template ref
handleParentAction() {
    this.template.querySelector('c-child-comp').refreshData();  // ← @api method
}

// CHILD TO PARENT: via CustomEvent (bubbles up)
// child.js
handleSave() {
    const event = new CustomEvent('save', {
        detail: { caseId: this.caseId, status: 'Closed' },
        bubbles: false,     // Does not bubble past parent
        composed: false     // Does not cross shadow DOM boundary
    });
    this.dispatchEvent(event);
}

// parent.html
<c-child-comp onsave={handleChildSave}></c-child-comp>

// parent.js
handleChildSave(event) {
    console.log('Case ID:', event.detail.caseId);
    console.log('Status:', event.detail.status);
}
```

---

## Q9: Unrelated Components — Lightning Message Service (LMS)

```javascript
// Step 1: Create Message Channel (messageChannels/*.messageChannel-meta.xml)
// In your project: IVP_ChangeNotifierLightningService__c.messageChannel-meta.xml

// PUBLISHER component
import { publish, MessageContext } from 'lightning/messageService';
import IVP_CHANGE_NOTIFIER from '@salesforce/messageChannel/IVP_ChangeNotifierLightningService__c';
import { wire } from 'lwc';

export default class Publisher extends LightningElement {
    @wire(MessageContext) messageContext;
    
    notifyCaseChange(caseId) {
        const payload = { caseId: caseId, action: 'REFRESH' };
        publish(this.messageContext, IVP_CHANGE_NOTIFIER, payload);
    }
}

// SUBSCRIBER component (casePollingManager.js — your project)
import { subscribe, APPLICATION_SCOPE, MessageContext } from 'lightning/messageService';
import IVP_CHANGE_NOTIFIER from '@salesforce/messageChannel/IVP_ChangeNotifierLightningService__c';

export default class Subscriber extends LightningElement {
    @wire(MessageContext) messageContext;
    subscription;
    
    connectedCallback() {
        this.subscription = subscribe(
            this.messageContext,
            IVP_CHANGE_NOTIFIER,
            (message) => this.handleMessage(message),
            { scope: APPLICATION_SCOPE }  // ← All components in app, any page region
        );
    }
    
    disconnectedCallback() {
        unsubscribe(this.subscription);  // Cleanup ✅
    }
    
    handleMessage(message) {
        if (message.action === 'REFRESH') {
            refreshApex(this.wiredResult);
        }
    }
}
```

---

## Q10: Custom Events — Bubbling, Composed, Propagation

```javascript
// bubbles: false (default) — event stays in component, parent only catches via listener
// bubbles: true — event bubbles up the DOM tree (like native events)

// composed: false (default) — event stops at shadow DOM boundary
// composed: true — event crosses shadow DOM boundaries

// TYPICAL PATTERNS:
// Parent-child: bubbles=false, composed=false (direct dispatch)
const event = new CustomEvent('select', { detail: { id: this.recordId } });

// Cross-component (sibling trees): bubbles=true, composed=true
const event = new CustomEvent('globalaction', { 
    bubbles: true, composed: true, 
    detail: { action: 'refresh' }
});

// Best practice: use LMS for cross-component that isn't parent-child
// Use CustomEvent for parent-child or simple ancestor-descendant
```

---

## Q11: Conditional Rendering — `lwc:if` vs `if:true`

```html
<!-- OLD (deprecated): if:true / if:false -->
<template if:true={isVisible}>
    <p>Old syntax</p>
</template>

<!-- NEW (current): lwc:if / lwc:elseif / lwc:else -->
<template lwc:if={isLoading}>
    <lightning-spinner></lightning-spinner>
</template>
<template lwc:elseif={hasError}>
    <p class="error">{errorMessage}</p>
</template>
<template lwc:else>
    <c-case-detail record-id={recordId}></c-case-detail>
</template>

<!-- BOTH remove the element from DOM entirely (not just hide) -->
<!-- Use CSS display:none if you need the element to stay in DOM -->
```

---

## Q12: Handle Errors from Apex in LWC

```javascript
// Error structure from Apex:
// error.body.message — the main error message
// error.body.stackTrace — stack trace (developer mode)
// error.body.output.errors — array of field-level errors (DML)

// handleError in LWC:
import { ShowToastEvent } from 'lightning/platformShowToastEvent';

handleError(error) {
    let message = 'Unknown error';
    if (error && error.body) {
        if (typeof error.body.message === 'string') {
            message = error.body.message;
        } else if (Array.isArray(error.body)) {
            message = error.body.map(e => e.message).join(', ');
        }
    }
    this.dispatchEvent(new ShowToastEvent({
        title: 'Error',
        message: message,
        variant: 'error'
    }));
}

// In medicalReview.js: errors dispatched via ShowToastEvent
// Error logging published to IVPLog__e Platform Event for server-side tracking
```

---

## Q13: LWC Performance for Large Datasets

```javascript
// 1. KEY in template iteration — prevent full re-render
// Without key: LWC re-renders ALL items on any change
// With key: LWC only re-renders changed items

<template for:each={records} for:item="record">
    <c-row-component key={record.Id} record={record}></c-row-component>
</template>

// 2. VIRTUAL SCROLLING for large lists
// Don't render 10,000 rows — only render visible rows
// Use: lightning-datatable with enableInfiniteLoading

// 3. LAZY LOADING — load data as needed
connectedCallback() {
    this.loadFirstPage();  // Load page 1 immediately
}

handleScrollEnd() {
    this.loadNextPage();  // Load next page when user scrolls to bottom
}

// 4. DEBOUNCE user input
import { debounce } from 'c/utils';

handleSearch = debounce((event) => {
    this.searchTerm = event.target.value;
    this.fetchResults();
}, 300);  // Wait 300ms after user stops typing

// 5. MEMOIZE expensive computations
get processedData() {
    if (!this._processedData) {
        this._processedData = this.rawData.map(item => expensiveTransform(item));
    }
    return this._processedData;
}
```

---

## Q14: Lightning Data Service — UI Record API

```javascript
// LDS: Salesforce's client-side caching layer for record data
// Benefits: shared cache, automatic refresh, FLS enforced, no Apex needed

// METHOD 1: lightning-record-form (simplest)
<lightning-record-form 
    record-id={recordId}
    object-api-name="Case"
    fields={fieldApiNames}
    mode="view">
</lightning-record-form>

// METHOD 2: lightning-record-view-form / edit-form (more control)

// METHOD 3: Wire adapter (most flexible)
import { getRecord, updateRecord, createRecord } from 'lightning/uiRecordApi';
import STATUS_FIELD from '@salesforce/schema/Case.Status';
import SUBJECT_FIELD from '@salesforce/schema/Case.Subject';

@wire(getRecord, { recordId: '$recordId', fields: [STATUS_FIELD, SUBJECT_FIELD] })
wiredCase({ data, error }) {
    if (data) {
        this.status = data.fields.Status.value;
    }
}

// Save with LDS (respects FLS automatically):
async handleSave() {
    const fields = { Id: this.recordId, Status: 'Closed' };
    await updateRecord({ fields });
    // LDS cache auto-refreshes — no refreshApex needed
}

// When to use LDS vs Apex:
// LDS: standard CRUD, respects FLS, shared cache, no Apex needed
// Apex: complex business logic, multi-object, calculations, system ops
```

---

## Revision Notes

```
LWC DEEP KEY POINTS
─────────────────────
@api: public, parent sets it, reactive on change
@track: private, reactive on DEEP mutation (mostly not needed anymore)
@wire: declarative fetch, requires cacheable=true, reactive on $ props

LIFECYCLE ORDER
───────────────
constructor → connectedCallback → renderedCallback → disconnectedCallback
connectedCallback: start timers, subscribe, call Apex
renderedCallback: access DOM, init JS libraries (use flag)
disconnectedCallback: cleanup timers, unsubscribe

COMMUNICATION PATTERNS
────────────────────────
Parent→Child: @api property + @api method
Child→Parent: CustomEvent + dispatchEvent
Unrelated: Lightning Message Service (LMS)

LMS PATTERN
───────────
publish(messageContext, channel, payload)
subscribe(messageContext, channel, callback, {scope: APPLICATION_SCOPE})
unsubscribe(subscription) — in disconnectedCallback!

WIRE vs IMPERATIVE
──────────────────
@wire: page load, reactive, cached (cacheable=true required)
Imperative: user action, DML, loading state, complex flow

refreshApex(wiredResult): clear cache + re-fetch

PERFORMANCE
───────────
key={record.Id} in for:each — prevent full re-render
Virtual scroll / infinite load for large datasets
Debounce user input (300ms)
LDS shared cache for standard CRUD

YOUR PROJECT
────────────
casePollingManager.js: connectedCallback/disconnectedCallback, LMS subscribe
medicalReview.js: 2800+ lines, @wire, imperative, Console API
CSR_Summary (Aura): $A.enqueueAction pattern
IVP_ChangeNotifierLightningService__c: Message Channel for cross-component comms
```
