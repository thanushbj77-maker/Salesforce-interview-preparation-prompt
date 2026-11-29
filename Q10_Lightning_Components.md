# 🎯 Question 10: What are Lightning Components? What are the Types?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"Lightning Components are the building blocks for the Lightning Experience UI. There are two frameworks: Aura Components, which is the original framework, and Lightning Web Components (LWC), which is the modern standard. Within LWC, there are also Base Lightning Components — pre-built components like `lightning-button`, `lightning-input`, and `lightning-datatable`. Our project has 100+ Aura components and 56 LWC components. We use Aura for older components and LWC for all new development because it aligns with web standards and performs better."*

### 🔊 Detailed Answer (1–2 minutes)
> *"Lightning Components are reusable UI building blocks for Salesforce's Lightning Experience. There are two types of custom component frameworks:*
>
> *First, Aura Components — released in 2014. They use a proprietary event system, have separate Controller.js and Helper.js files, and use `.cmp` markup files. Aura components communicate through component events and application events.*
>
> *Second, Lightning Web Components (LWC) — released 2019. They're built on web standards: standard JavaScript modules, standard Custom Events, and standard HTML. They're faster, simpler, and the recommended choice for all new development.*
>
> *Then there are Base Lightning Components — these are Salesforce-provided ready-to-use components like `lightning-button`, `lightning-card`, `lightning-datatable`, `lightning-input` — available in both Aura and LWC.*
>
> *In our project, complex components like `medicalReview` (LWC) handle the full medical review dashboard with timeline visualization, export functionality, and console tab management. Aura components like `CSR_Summary`, `CSRForm`, and `CSR_Grid` handle the core case safety report entry and display."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 Three Types of Lightning Components

```
Lightning Components
├── 1. Aura Components (Custom — legacy)
│      .cmp, Controller.js, Helper.js, .css
├── 2. Lightning Web Components (Custom — modern)
│      .html, .js, .css, .js-meta.xml
└── 3. Base Lightning Components (Provided by Salesforce)
       lightning-button, lightning-input, lightning-datatable, etc.
```

---

### 📌 Type 1: Aura Components

**File structure:**
```
CSR_Summary/
├── CSR_Summary.cmp          ← Markup
├── CSR_SummaryController.js ← Event handlers (thin)
├── CSR_SummaryHelper.js     ← Business logic
├── CSR_Summary.css          ← Styles
├── CSR_Summary.auradoc      ← Documentation
└── CSR_Summary.cmp-meta.xml ← Metadata
```

**Key Aura concepts:**

```javascript
// Controller.js — event handlers
({
    doInit: function(component, event, helper) {
        helper.loadData(component);
    },
    handleSave: function(component, event, helper) {
        helper.saveRecord(component, event);
    }
})

// Helper.js — reusable logic
({
    loadData: function(component) {
        var action = component.get('c.getCaseData');
        action.setParams({ caseId: component.get('v.recordId') });
        action.setCallback(this, function(response) {
            if (response.getState() === 'SUCCESS') {
                component.set('v.caseData', response.getReturnValue());
            }
        });
        $A.enqueueAction(action);
    }
})
```

**Aura event types:**
- **Component Event** — parent-child communication
- **Application Event** — org-wide broadcast (any component can listen)

---

### 📌 Type 2: Lightning Web Components (LWC)

**File structure:**
```
medicalReview/
├── medicalReview.html          ← Template
├── medicalReview.js            ← Controller
├── medicalReview.css           ← Styles
├── medicalReview.js-meta.xml   ← Metadata
├── medicalReviewExport.js      ← Module import (utility)
└── medicalReviewLogger.js      ← Module import (logger)
```

**Key LWC concepts:**

```javascript
// ES6 class-based — web standard
import { LightningElement, api, track, wire } from 'lwc';

export default class MyComponent extends LightningElement {
    @api  recordId;      // Public — set by parent or App Builder
    @track privateData;  // Deep reactive tracking
    
    @wire(getRecord, { recordId: '$recordId', fields: FIELDS })
    caseRecord;          // Declarative data binding
    
    connectedCallback() { /* Lifecycle hook */ }
    
    handleClick(event) {
        const detail = { message: 'clicked' };
        this.dispatchEvent(new CustomEvent('myevent', { detail }));
    }
}
```

**LWC communication patterns:**
| Direction | Mechanism |
|-----------|----------|
| Parent → Child | `@api` property or method |
| Child → Parent | `CustomEvent` + `dispatchEvent` |
| Sibling | LMS (Lightning Message Service) |
| Any → Any | LMS (Lightning Message Service) |
| Component → Apex | `@wire` or imperative Apex |

---

### 📌 Type 3: Base Lightning Components

Ready-to-use components following SLDS:

| Component | Purpose |
|-----------|---------|
| `lightning-button` | Styled button |
| `lightning-input` | Text input with label |
| `lightning-datatable` | Sortable, inline-edit data table |
| `lightning-card` | Content card container |
| `lightning-icon` | SLDS icon |
| `lightning-badge` | Status badge |
| `lightning-spinner` | Loading spinner |
| `lightning-modal` | Modal dialog |
| `lightning-combobox` | Dropdown picklist |
| `lightning-record-form` | Auto-layout form for a record |
| `lightning-record-edit-form` | Custom record edit form |
| `lightning-record-view-form` | Custom record view form |

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. LWC Components in Your Project (56 total)

**Selected key LWC components:**

| LWC Component | Purpose |
|--------------|---------|
| `medicalReview` | Full medical review dashboard (timeline, sections, export) |
| `casePollingManager` | Polls for case record updates (uses `@wire`, `@AuraEnabled(cacheable=true)`) |
| `taskContainerWidget` | Task management widget |
| `taskRecordComponent` | Individual task record display |
| `userAssignmentUI` | User assignment interface |
| `userGroupSharingModal` | Sharing modal for groups |
| `lwcRoutingModal` | Case routing workflow modal |
| `meddraPopoverLWC` | MedDRA coding popover |
| `meddraActionPanelLWC` | MedDRA action panel |
| `searchableDropdown` | Reusable searchable dropdown |
| `paginator` | Reusable pagination |
| `commons` | Shared utility module |
| `csrLogger` | Frontend logging utility |

### B. Aura Components in Your Project (100+ total)

**Selected key Aura components:**

| Aura Component | Purpose |
|---------------|---------|
| `CSR_Summary` | Case Safety Report header summary |
| `CSRForm` | Case data entry form |
| `CSR_Grid` | Dynamic grid/table for related data |
| `CSR_Navigation` | Navigation component |
| `CSR_RoutingHandler` | Routing workflow handler |
| `CSRFormContainer` | Form container with validation |
| `CPDBrowser` | Coded Product Dictionary browser |
| `BulkPrintCase` | Bulk printing of cases |
| `CSR_FlexiPageTemplate` | Custom App Builder page template |

### C. The `medicalReview` LWC — Most Complex Component

**File:** `force-app/main/default/lwc/medicalReview/medicalReview.js`

```javascript
import { LightningElement, track, wire } from 'lwc';
import { ShowToastEvent } from 'lightning/platformShowToastEvent';
import { CurrentPageReference } from 'lightning/navigation';
import { EnclosingTabId, setTabLabel, setTabIcon, IsConsoleNavigation } 
    from 'lightning/platformWorkspaceApi';
import { getRecord } from 'lightning/uiRecordApi';

// 10+ Apex method imports
import getMedicalReviewData from '@salesforce/apex/MedicalReviewController.getMedicalReviewData';
import getMedicalReviewSection from '@salesforce/apex/MedicalReviewController.getMedicalReviewSection';
// ...

// JavaScript module imports (service layer in LWC)
import { buildExportFilename, generatePdfHtml, downloadPdfFile } from './medicalReviewExport';
import { logMedicalReviewError } from './medicalReviewLogger';
```

**What makes this component sophisticated:**
1. **Console API** — manages workspace tab label and icon
2. **Multiple Apex imports** — 10+ different data sections loaded independently
3. **JS module splitting** — export logic and logging extracted to separate `.js` files
4. **Timeline visualization** — renders a complex medical event timeline
5. **PDF export** — `stagePreviewHtml` → `renderStagedPdf` for server-side PDF generation
6. **Reactive design** — uses `@wire` for user data, imperative calls for sections

### D. `commons` LWC — Shared Utility Module

**File:** `force-app/main/default/lwc/commons/`

Your project has a `commons` LWC — this is a **JavaScript-only** service component (no HTML) used as a shared utility module by other LWC components.

```javascript
// Utility functions shared across multiple LWC components
// No UI — just logic exports
export { formatDate, buildErrorMessage, sortByField, ... };
```

This is the LWC equivalent of a utility Apex class.

---

## 4️⃣ Real-Time Business Scenario

### Complex Medical Review Dashboard

**Requirement:**
Medical reviewers need to see all case data in one place: timeline of events, product information, medical history, and an export capability.

**LWC Solution (`medicalReview` component):**
- Multiple `@wire` adapters for different data sections
- Lazy loading — only load a section when the user clicks that tab
- Timeline component shows hospitalization, assessments, case versions on a timeline
- Export to PDF via server-side rendering
- Console tab management via `platformWorkspaceApi`

**Why LWC over Aura here:**
- More complex state management with `@track`
- JS module splitting into separate files (`medicalReviewExport.js`, `medicalReviewLogger.js`)
- Better Jest testing support
- Native Custom Events for section communication

---

## 5️⃣ Technical Deep Dive

### Aura vs LWC Communication Comparison

```
AURA Component Events:
// Child fires event:
var event = component.getEvent('myEvent');
event.fire();

// Parent listens:
<aura:handler name="myEvent" event="c:myEventDef" action="{!c.handleMyEvent}"/>

LWC Custom Events:
// Child fires event:
this.dispatchEvent(new CustomEvent('myevent', { detail: { data } }));

// Parent listens:
<c-child-component onmyevent={handleMyEvent}></c-child-component>
// In JS: handleMyEvent(event) { const data = event.detail.data; }
```

### Lightning Message Service (LMS) — Advanced Cross-Component Communication

LMS enables communication between components that don't have parent-child relationship:

```javascript
// Publisher (any component)
import { publish, MessageContext } from 'lightning/messageService';
import MY_CHANNEL from '@salesforce/messageChannel/MyChannel__c';

@wire(MessageContext) messageContext;

publishMessage() {
    publish(this.messageContext, MY_CHANNEL, { payload: 'data' });
}

// Subscriber (any component on the same page)
import { subscribe, MessageContext } from 'lightning/messageService';

@wire(MessageContext) messageContext;
subscription = null;

connectedCallback() {
    this.subscription = subscribe(
        this.messageContext, MY_CHANNEL, 
        (message) => this.handleMessage(message)
    );
}
```

---

## 6️⃣ Code Example — LWC with All Key Features

```javascript
// caseDetailsLWC.js
import { LightningElement, api, track, wire } from 'lwc';
import { ShowToastEvent } from 'lightning/platformShowToastEvent';
import { getRecord, updateRecord } from 'lightning/uiRecordApi';
import getCaseHistory from '@salesforce/apex/CaseService.getCaseHistory';
import CASE_STATUS from '@salesforce/schema/Case.Status';
import CASE_PRIORITY from '@salesforce/schema/Case.Priority';

const FIELDS = [CASE_STATUS, CASE_PRIORITY];

export default class CaseDetailsLWC extends LightningElement {
    @api recordId;              // From record page context
    @track caseHistory = [];    // Reactive array
    isLoading = false;          // Simple reactive (auto-tracked in modern LWC)

    // Declarative wire — auto-fetches Case record
    @wire(getRecord, { recordId: '$recordId', fields: FIELDS })
    caseRecord;

    get caseStatus() {
        return this.caseRecord?.data?.fields?.Status?.value ?? 'Unknown';
    }

    // Called on component mount
    connectedCallback() {
        this.loadHistory();
    }

    // Imperative Apex call
    async loadHistory() {
        this.isLoading = true;
        try {
            this.caseHistory = await getCaseHistory({ caseId: this.recordId });
        } catch (error) {
            this.showError(error.body?.message ?? 'Unknown error');
        } finally {
            this.isLoading = false;
        }
    }

    // Notify parent component
    handleStatusChange(event) {
        this.dispatchEvent(new CustomEvent('statuschange', {
            detail: { status: event.detail.value },
            bubbles: true,
            composed: true  // Crosses shadow DOM boundary
        }));
    }

    showError(message) {
        this.dispatchEvent(new ShowToastEvent({
            title: 'Error',
            message,
            variant: 'error'
        }));
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **What are the two Lightning component frameworks?** | Aura (2014) and LWC (2019) |
| 2 | **What are Base Lightning Components?** | Salesforce-provided components like `lightning-button`, `lightning-input`, `lightning-datatable` |
| 3 | **How do parent and child LWC components communicate?** | Parent→Child: `@api` property; Child→Parent: `CustomEvent` + `dispatchEvent` |
| 4 | **What is Lightning Message Service?** | Pub/sub mechanism for components without parent-child relationship |
| 5 | **What is `@wire`?** | Declarative decorator for automatic data fetching from Apex or Wire Adapters |
| 6 | **What is the difference between `@wire` and imperative Apex?** | `@wire` is automatic/reactive; imperative is explicit and allows DML |
| 7 | **What are Aura Application Events?** | Org-wide events that any Aura component can subscribe to |
| 8 | **Can LWC and Aura communicate?** | Aura can embed LWC; LWC cannot directly call Aura |
| 9 | **What is `composed: true` in CustomEvent?** | Allows the event to cross shadow DOM boundaries to reach ancestors |
| 10 | **What is a JavaScript-only LWC module?** | A LWC with no HTML — only exports JS functions for use by other components |
| 11 | **What is `lwc:ref`?** | A way to get a reference to a DOM element in LWC template |
| 12 | **What is `lwc:spread`?** | Spreads an object as attributes onto an element (API v59+) |
| 13 | **Can a LWC component be used in a Flow?** | Yes — with `lightning__FlowScreen` target in meta.xml |
| 14 | **What is `@salesforce/resourceUrl`?** | Import for static resources in LWC |
| 15 | **What is the Shadow DOM in LWC?** | Each LWC has an isolated shadow root — CSS and DOM are scoped |

---

## 8️⃣ Tricky Questions & Common Mistakes

### ❌ Mistake: "LWC replaces Aura completely"
> LWC is recommended for new development. Aura is in maintenance mode but NOT deprecated. Many existing orgs have Aura components. They coexist — Aura can wrap LWC.

### ❌ Tricky: "Can you use `window` in LWC?"
> Mostly yes for `window.location`, `window.addEventListener`. But use `globalThis` for environment-agnostic code (rule: S7764 in Sonar). Note: in Lightning Locker, `window` is a proxied object.

### ❌ Tricky: "What is the difference between `bubbles` and `composed`?"
> `bubbles: true` = event travels up the DOM tree within the same shadow root.
> `composed: true` = event crosses shadow DOM boundaries (exits component's shadow root to reach ancestors in other components).

---

## 9️⃣ Project-Based Interview Explanation

> *"Our project has both Aura and LWC components — a total of 100+ Aura and 56 LWC components. The LWC components are our newer additions and handle the most complex functionality.*
>
> *The `medicalReview` LWC is our most sophisticated component — it renders a full medical review dashboard with timeline visualization, multiple data sections loaded from separate Apex methods, PDF export capability, and Console tab management. It even splits its logic into separate JS module files: `medicalReviewExport.js` for export operations and `medicalReviewLogger.js` for error logging — this is advanced LWC modular architecture.*
>
> *We also have a `commons` LWC that's a JavaScript-only utility module — no HTML, just exports functions that other LWC components import. This is the LWC equivalent of a utility Apex class.*
>
> *Our Aura components like `CSR_Summary` and `CSRForm` handle the core case form functionality. They use the classic Aura Controller-Helper pattern and communicate through Aura Component Events."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║        LIGHTNING COMPONENTS — REVISION NOTES             ║
╚══════════════════════════════════════════════════════════╝

3 TYPES OF LIGHTNING COMPONENTS
────────────────────────────────
1. Aura: .cmp, Controller.js, Helper.js (legacy, maintenance mode)
2. LWC: .html, .js, .css (modern, web standards, preferred)
3. Base: lightning-button, lightning-input, etc. (Salesforce-provided)

AURA EVENTS
───────────
Component Event: parent-child only
Application Event: org-wide broadcast

LWC COMMUNICATION
─────────────────
Parent→Child: @api property
Child→Parent: CustomEvent + dispatchEvent
Sibling/Any: Lightning Message Service (LMS)

LWC KEY DECORATORS
──────────────────
@api    = public property
@track  = deep reactive
@wire   = declarative Apex/adapter

LWC LIFECYCLE
─────────────
constructor() → connectedCallback() → renderedCallback()
disconnectedCallback() → errorCallback()

LWC MODULE SPLITTING
─────────────────────
Can have multiple .js files in same component folder
Import with relative path: import { fn } from './myUtils'

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
LWC (56):
• medicalReview: Most complex — timeline, export, console tabs
• casePollingManager: Polling for case updates
• commons: Shared JS utility module
• csrLogger: Frontend logging
• meddraPopoverLWC, meddraActionPanelLWC: MedDRA coding

Aura (100+):
• CSR_Summary: Case header summary
• CSRForm: Case data entry
• CSR_Grid: Dynamic related data grid
• CSR_FlexiPageTemplate: Custom App Builder template
• CSR_Navigation: Navigation handler
• CPDBrowser: Coded Product Dictionary browser
```

---

*📌 Next: [Q11 — Explain the lifecycle methods in Aura and LWC](./Q11_Lifecycle_Methods_Aura_LWC.md)*
