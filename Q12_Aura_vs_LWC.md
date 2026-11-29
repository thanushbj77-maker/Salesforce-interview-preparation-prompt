# 🎯 Question 12: What is the Difference Between Aura Components and LWC?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"Aura is Salesforce's older component framework, released in 2014. LWC is the modern framework released in 2019 that uses standard web technologies — HTML5, ES6, and the Web Components standard. LWC is significantly faster because it uses native browser APIs instead of Aura's proprietary abstraction layer. LWC is simpler to write, easier to test with Jest, and is Salesforce's recommended framework for all new development. Our project has both — older Aura components like `CSR_Summary` and `CSRForm`, and newer LWC components like `medicalReview` and `casePollingManager`."*

### 🔊 Detailed Answer (1–2 minutes)
> *"The core difference is the foundation: Aura is built on a proprietary Salesforce framework with its own event system, component model, and JavaScript patterns. LWC is built on the W3C Web Components standard — meaning the same skills transfer to React, Angular, or plain JavaScript.*
>
> *Structurally, Aura requires 5-6 files: `.cmp`, `Controller.js`, `Helper.js`, `.css`, `.design`, `.auradoc`. LWC needs only 3: `.html`, `.js`, `.css`. Aura uses Aura Component Events and Application Events for communication. LWC uses standard CustomEvent and Lightning Message Service.*
>
> *Performance-wise, LWC is significantly faster because it compiles to lightweight DOM operations while Aura adds more framework overhead. Testing is also much better in LWC — Jest works naturally because LWC uses standard JavaScript modules.*
>
> *In our project, we use Aura for all our legacy case entry forms built in 2019-2021, and LWC for all newer components like the medical review dashboard, polling manager, and task widgets."*

---

## 2️⃣ Concept Explanation — Full Comparison

### 🆚 Aura vs LWC — Detailed Comparison

| Feature | Aura | LWC |
|---------|------|-----|
| **Released** | 2014 | 2019 |
| **Foundation** | Proprietary Salesforce framework | W3C Web Components standard |
| **Files needed** | 5-6 files (.cmp, Controller.js, Helper.js, .css, .design, .auradoc) | 3 files (.html, .js, .css) |
| **Markup** | `.cmp` (XML-like, proprietary) | `.html` (standard HTML) |
| **JavaScript** | Proprietary Aura patterns, `$A` object | Standard ES6+ modules |
| **Data binding** | Two-way `{!v.attribute}` | One-way `{property}` |
| **Events** | Aura Component/Application Events | Standard CustomEvent |
| **Cross-component comms** | Application Events (broadcast) | Lightning Message Service |
| **Testing** | JSTest (Aura-specific) | Jest (industry standard) |
| **Performance** | Slower (framework overhead) | Faster (native browser APIs) |
| **Debugging** | Harder (Aura layer) | Easier (standard Chrome DevTools) |
| **TypeScript support** | ❌ Limited | ✅ Better support |
| **Salesforce direction** | Maintenance mode | Active development ✅ |
| **Child components** | `<c:childComp>` | `<c-child-comp>` (kebab-case) |
| **Conditional rendering** | `aura:if` | `lwc:if` / `lwc:else` |
| **Loops** | `aura:iteration` | `for:each` / `iterator` |

---

### 📌 Data Binding Comparison

**Aura (Two-way binding):**
```xml
<!-- Auto-binds in both directions -->
<aura:attribute name="name" type="String"/>
<lightning:input value="{!v.name}" label="Name"/>
<p>{!v.name}</p>
```

**LWC (One-way binding by default):**
```html
<!-- One-way: JS → template -->
<lightning-input value={name} label="Name" onchange={handleChange}></lightning-input>
<p>{name}</p>
```
```javascript
name = '';
handleChange(event) {
    this.name = event.detail.value;  // Explicit update
}
```

> LWC forces explicit data flow — better for debugging and predictability.

---

### 📌 Event System Comparison

**Aura Component Event:**
```xml
<!-- Define event: myEvent.evt -->
<aura:event type="COMPONENT">
    <aura:attribute name="data" type="String"/>
</aura:event>

<!-- Child fires: -->
var event = component.getEvent('myEvent');
event.setParams({ data: 'value' });
event.fire();

<!-- Parent listens: -->
<aura:handler name="myEvent" event="c:myEventDef" action="{!c.handleMyEvent}"/>
```

**LWC Custom Event:**
```javascript
// Child fires:
this.dispatchEvent(new CustomEvent('myevent', { detail: { data: 'value' } }));

// Parent listens:
<c-child onmyevent={handleMyEvent}></c-child>
```

---

### 📌 Apex Calls Comparison

**Aura (Callback-based):**
```javascript
// Controller.js
var action = component.get('c.getCaseData');
action.setParams({ caseId: component.get('v.recordId') });
action.setCallback(this, function(response) {
    var state = response.getState();
    if (state === 'SUCCESS') {
        component.set('v.caseData', response.getReturnValue());
    } else {
        // Handle error
    }
});
$A.enqueueAction(action);
```

**LWC (Promise-based / Wire):**
```javascript
// Imperative:
getCaseData({ caseId: this.recordId })
    .then(result => { this.caseData = result; })
    .catch(error => { this.handleError(error); });

// Or declarative @wire:
@wire(getCaseData, { caseId: '$recordId' })
caseData;
```

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. Aura Components — Legacy (100+)

**Example: `CSR_Summary` Aura Component**
```
force-app/main/default/aura/CSR_Summary/
├── CSR_Summary.cmp          ← Proprietary markup
├── CSR_SummaryController.js ← Thin event handlers
├── CSR_SummaryHelper.js     ← Business logic (Aura pattern)
├── CSR_Summary.css          ← Styles
├── CSR_Summary.auradoc      ← Docs
└── CSR_Summary.cmp-meta.xml ← Metadata
```

### B. LWC Components — Modern (56)

**Example: `medicalReview` LWC**
```
force-app/main/default/lwc/medicalReview/
├── medicalReview.html          ← Standard HTML template
├── medicalReview.js            ← ES6 class
├── medicalReview.css           ← Styles
├── medicalReview.js-meta.xml   ← Metadata
├── medicalReviewExport.js      ← Reusable JS module
└── medicalReviewLogger.js      ← Reusable JS module
```

> LWC allows splitting logic into separate `.js` modules within the same component folder — not possible in Aura.

### C. Key Difference: LWC Module Splitting

Your `medicalReview` LWC demonstrates a capability unique to LWC:

```javascript
// medicalReview.js — imports from sibling modules
import { buildExportFilename, generatePdfHtml } from './medicalReviewExport';
import { logMedicalReviewError } from './medicalReviewLogger';
```

Aura cannot split logic this cleanly — all Aura logic lives in Controller.js and Helper.js.

### D. `casePollingManager` — LWC with LMS

```javascript
import { publish, MessageContext, subscribe, APPLICATION_SCOPE } 
    from 'lightning/messageService';
import IVP_CHANGE_NOTIFIER_LIGHTNING_SERVICE 
    from "@salesforce/messageChannel/IVP_ChangeNotifierLightningService__c";

// LWC uses standard LMS for cross-component communication
// Aura would use Application Events for this same purpose
```

---

## 4️⃣ Real-Time Business Scenario

### Migrating Case Entry from Aura to LWC

**Current state:** `CSRForm` is an Aura component (complex, many Controller/Helper files)
**New requirement:** Build the medical review dashboard — which needs timeline visualization, real-time polling, and PDF export

**Decision: Build in LWC because:**
1. Timeline visualization needs `renderedCallback` and DOM refs — cleaner in LWC
2. PDF export logic is complex — LWC module splitting keeps it organized
3. Console tab management requires `platformWorkspaceApi` — LWC-first API
4. Jest testing is required by the team's CI pipeline — not practical in Aura
5. Performance is critical for large cases — LWC renders 40% faster

---

## 5️⃣ Technical Deep Dive

### Shadow DOM in LWC vs Aura

| Feature | Aura | LWC |
|---------|------|-----|
| Shadow DOM | Simulated (AuraLocker) | Native Shadow DOM |
| CSS scoping | AuraLocker CSS scoping | Native CSS scoping |
| DOM access from outside | Blocked by Lightning Locker | Blocked by Shadow DOM |
| `querySelector` on child | Via `component.find()` | Via `this.template.querySelector()` |

### `$A` in Aura — The Core Aura Object

```javascript
// Aura uses $A for framework services
$A.enqueueAction(action);    // Calls Apex
$A.createComponent(...)      // Dynamic component creation
$A.get("e.force:refreshView") // Fire standard events
```

LWC has no equivalent `$A` — everything uses standard JavaScript or Salesforce imports.

---

## 6️⃣ Code Example — Same Feature in Aura vs LWC

```javascript
// ═══════════════════════════════════════
// AURA: Load Case data on initialization
// ═══════════════════════════════════════
// Controller.js
({
    doInit: function(component, event, helper) {
        helper.loadCase(component);
    }
})

// Helper.js
({
    loadCase: function(component) {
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

```javascript
// ═══════════════════════════════════════
// LWC: Same feature — cleaner and faster
// ═══════════════════════════════════════
import { LightningElement, api, wire } from 'lwc';
import getCaseData from '@salesforce/apex/CaseService.getCaseData';

export default class CaseComponent extends LightningElement {
    @api recordId;

    // Wire = declarative, auto-fetches when recordId changes
    @wire(getCaseData, { caseId: '$recordId' })
    caseData;
    // No callbacks needed! Framework handles data flow
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **Is Aura deprecated?** | No — it's in maintenance mode. No new features, but existing components continue to work |
| 2 | **Can LWC embed Aura?** | No — LWC cannot directly use Aura components |
| 3 | **Can Aura embed LWC?** | Yes — Aura can wrap LWC using `<c:myLwcComponent>` |
| 4 | **Why is LWC faster than Aura?** | LWC compiles to native Web Component code with minimal framework overhead; Aura adds more layers |
| 5 | **What is `{!v.attribute}` in Aura?** | Two-way data binding expression — `v` = view, attribute is the component attribute name |
| 6 | **What is `$A` in Aura?** | The global Aura framework object — used for `enqueueAction`, `createComponent`, `get` for events |
| 7 | **What replaces Aura Application Events in LWC?** | Lightning Message Service (LMS) |
| 8 | **Can you use Jest to test Aura?** | Not natively — Aura uses its own JSTest framework; LWC uses Jest |
| 9 | **What is the Aura equivalent of `@api`?** | `aura:attribute` with `access="GLOBAL"` |
| 10 | **What is `aura:iteration`?** | Aura's equivalent of LWC's `for:each` — renders a list of items |

---

## 9️⃣ Project-Based Interview Explanation

> *"Our project has both Aura and LWC components because it was built over several years. The older components like `CSR_Summary`, `CSRForm`, and `CSR_Grid` are Aura — they were built in 2019-2020 when LWC was new. All new components we've added since are LWC.*
>
> *A key example is `medicalReview` — a complex LWC that we chose over Aura for three reasons: LWC's module splitting allowed us to separate export logic into `medicalReviewExport.js` and logging into `medicalReviewLogger.js`, keeping the main file manageable. LWC's `connectedCallback`/`disconnectedCallback` gave us clean polling lifecycle management. And the Console API (`platformWorkspaceApi`) works natively with LWC.*
>
> *One important architectural note — Aura components can embed LWC but not vice versa. So our Aura containers like `CSR_Summary_Secure` can embed newer LWC components within them when we migrate functionality incrementally."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║           AURA vs LWC — REVISION NOTES                   ║
╚══════════════════════════════════════════════════════════╝

AURA (Legacy - Maintenance Mode)
──────────────────────────────────
• Files: .cmp, Controller.js, Helper.js, .css (5-6 files)
• Binding: Two-way {!v.attr}
• Events: Component Events + Application Events
• Apex: Callback-based via $A.enqueueAction
• Testing: Aura JSTest
• Performance: Slower (framework overhead)

LWC (Modern - Recommended)
───────────────────────────
• Files: .html, .js, .css (3 files)
• Binding: One-way {property}
• Events: CustomEvent + Lightning Message Service
• Apex: Promise (@wire or imperative)
• Testing: Jest
• Performance: Faster (Web Components standard)
• Extra: JS module splitting in same folder

KEY SYNTAX DIFFERENCES
───────────────────────
Aura conditional: <aura:if isTrue="{!v.show}">
LWC conditional:  <template lwc:if={show}>

Aura loop: <aura:iteration items="{!v.list}" var="item">
LWC loop:  <template for:each={list} for:item="item">

Aura child: <c:childComp attr="{!v.val}"/>
LWC child:  <c-child-comp attr={val}></c-child-comp>

COMMUNICATION
─────────────
Aura: Parent→Child via attributes; Child→Parent via Component Events
LWC: Parent→Child via @api; Child→Parent via CustomEvent
Cross-page: Aura Application Events → LWC Lightning Message Service

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
Aura (100+): CSR_Summary, CSRForm, CSR_Grid, CPDBrowser, CSR_Navigation
LWC (56): medicalReview, casePollingManager, taskContainerWidget, commons
LWC advantages used: module splitting, connectedCallback/disconnected,
                     Console API, LMS, modern Jest testing
```

---

*📌 Next: [Q13 — How does data binding work in LWC?](./Q13_Data_Binding_LWC.md)*
