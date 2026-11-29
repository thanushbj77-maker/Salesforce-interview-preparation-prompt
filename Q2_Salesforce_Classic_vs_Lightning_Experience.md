# 🎯 Question 2: What is the Difference Between Salesforce Classic and Lightning Experience?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"Salesforce Classic is the older UI framework based on traditional HTML and JavaScript. Lightning Experience is the modern, component-based UI built on Salesforce's Lightning Design System and uses either Aura or Lightning Web Components. Lightning gives you a much better user experience with faster performance, app pages, utility bars, path components, and built-in mobile support. In my project, we're fully on Lightning — we use both Aura components like CSR_Summary and modern LWC components like medicalReview. We don't use Classic at all."*

### 🔊 Detailed Answer (1–2 minutes)
> *"Salesforce Classic was the original UI that Salesforce provided from the early 2000s. It was built on old-style HTML, s-controls, and JavaScript. While it's functional, it doesn't support modern UI patterns.*
>
> *Lightning Experience, introduced in 2015, is a completely redesigned UI built on the Lightning Design System. It enables component-based development through Aura and Lightning Web Components. Lightning gives you features like Dynamic Pages via App Builder, Utility Bars, Sales Path, Kanban Views, Workspace Tabs, and built-in mobile responsiveness.*
>
> *The key difference in development is: Classic uses Visualforce pages with Apex controllers, while Lightning uses either Aura components with JavaScript controllers/helpers or the modern LWC with standard JavaScript modules.*
>
> *Our project is 100% Lightning — we have over 100 Aura components like `CSR_Summary`, `CSRForm`, `CSR_Grid` and 56 LWC components like `medicalReview`, `casePollingManager`, and `taskContainerWidget`. LWC is our preferred approach for new components because it aligns with modern web standards and performs better."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 Salesforce Classic

- The **original Salesforce UI** (around since ~2004)
- Built on older HTML, CSS, and JavaScript
- Uses **Visualforce** pages with **Apex controllers** for custom UI
- Uses **S-Controls** (deprecated) and older JavaScript APIs
- Does **not** support modern component-based development
- Limited mobile support
- No App Builder, no Dynamic Pages

### 📌 Lightning Experience

- **Modern, redesigned Salesforce UI** (introduced 2015)
- Built on the **Salesforce Lightning Design System (SLDS)**
- Two UI frameworks:
  - **Aura Components** (released 2014 — older Lightning framework)
  - **Lightning Web Components / LWC** (released 2019 — modern standard)
- Supports App Builder, Utility Bars, Path, Kanban, Workspace Tabs
- Full mobile support (Salesforce Mobile App)
- Performance-optimized rendering

---

### 🆚 Classic vs Lightning — Full Comparison

| Feature | Salesforce Classic | Lightning Experience |
|---------|-------------------|---------------------|
| **UI Framework** | Visualforce + Apex | Aura + LWC |
| **JavaScript** | Old-style JS (s-controls) | Modern JS (ES6+) |
| **Mobile** | Limited | Full (responsive + app) |
| **App Builder** | ❌ Not supported | ✅ Fully supported |
| **Dynamic Pages** | ❌ | ✅ |
| **Utility Bar** | ❌ | ✅ |
| **Path Component** | ❌ | ✅ |
| **Kanban View** | ❌ | ✅ |
| **Einstein AI features** | ❌ | ✅ |
| **Performance** | Slower (full page loads) | Faster (SPA-style) |
| **Customization** | Visualforce pages | LWC / Aura components |
| **Salesforce Future** | No new features added | Active development |
| **Component Reuse** | Limited | Full (LWC modules) |
| **Security (Locker)** | No | Lightning Locker / LWC Sandbox |

---

### 🏗️ Aura vs LWC — The Two Lightning Frameworks

| Aspect | Aura Components | Lightning Web Components (LWC) |
|--------|----------------|-------------------------------|
| Released | 2014 | 2019 |
| Programming Model | Proprietary Aura events | Standard Web Components (W3C) |
| JavaScript | Aura-specific helpers/controllers | Standard ES6+ modules |
| Performance | Slower (more abstraction) | Faster (native browser APIs) |
| Data Binding | Two-way by default | Explicit (`@track`, `@api`) |
| Event System | Custom Aura events | Custom Events (DOM standard) |
| Testing | JSTest (Aura) | Jest |
| Salesforce Direction | Maintenance mode | Active development ✅ |
| Recommended for new dev? | ❌ No | ✅ Yes |

> 💡 **Rule of Thumb:** Use **LWC** for all new development. Use **Aura** only when you need features that LWC doesn't support yet (like Dynamic Component Creation with `$A.createComponent`).

---

### 🔒 Lightning Locker Service

- Lightning Experience has a **security sandboxing mechanism** called **Lightning Locker**
- Prevents one component from accessing DOM of another component
- Wraps all JS with strict mode
- LWC has its own version called **LWC Sandbox** (even stricter)
- Classic has no such protection

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. Lightning-Only Project

Your project is **100% Lightning Experience** — there are no Visualforce pages for the main application UI. The project uses both Aura and LWC.

### B. LWC Components — Modern Lightning

**File:** `force-app/main/default/lwc/medicalReview/medicalReview.js`

```javascript
import { LightningElement, track, wire } from 'lwc';
import { ShowToastEvent } from 'lightning/platformShowToastEvent';
import { CurrentPageReference } from 'lightning/navigation';
import { EnclosingTabId, setTabLabel, setTabIcon, IsConsoleNavigation } from 'lightning/platformWorkspaceApi';
import { getRecord } from 'lightning/uiRecordApi';
import userId from '@salesforce/user/Id';
import USER_NAME from '@salesforce/schema/User.Name';
import getMedicalReviewData from '@salesforce/apex/MedicalReviewController.getMedicalReviewData';
```

**What this demonstrates:**
- ✅ `LightningElement` — base LWC class (Lightning Experience only)
- ✅ `@track` — reactive property (re-renders component when value changes)
- ✅ `@wire` — declarative data binding to Apex or Wire Adapters
- ✅ `ShowToastEvent` — built-in Lightning toast notifications
- ✅ `CurrentPageReference` — Lightning navigation service
- ✅ `EnclosingTabId`, `IsConsoleNavigation` — Lightning Console API (utility bar / workspace tabs)
- ✅ `getRecord` — Lightning Data Service (no Apex needed for simple reads)
- ✅ `@salesforce/user/Id` — secure user context import
- ✅ `@salesforce/schema/User.Name` — schema-aware field reference (compile-time validation)
- ✅ `@salesforce/apex/...` — lazy-loaded Apex method import

### C. LWC HTML Template

**File:** `force-app/main/default/lwc/medicalReview/medicalReview.html`

```html
<template>
    <div class="medical-review">
        <template lwc:if={showExportStartedToast}>
            <lightning-icon icon-name="utility:success" size="small"></lightning-icon>
        </template>
        <div class="mr-header">
            <h1 class="mr-page-title">{title}</h1>
        </div>
    </div>
</template>
```

**What this demonstrates:**
- ✅ `lwc:if` — conditional rendering (Lightning Experience only — Classic uses `rendered` attribute in Visualforce)
- ✅ `lightning-icon` — base Lightning component from SLDS
- ✅ `{title}` — one-way data binding from JS to template
- ✅ Separation of concerns — HTML, JS, CSS in separate files (unlike Visualforce where everything mixed)

### D. Aura Component — CSR_Summary

**File:** `force-app/main/default/aura/CSR_Summary/`

Structure:
```
CSR_Summary.cmp          ← Markup (like HTML)
CSR_SummaryController.js ← Event handlers
CSR_SummaryHelper.js     ← Business logic
CSR_Summary.css          ← Styles
CSR_Summary.auradoc      ← Documentation
```

**Key Difference from LWC:**
- Aura uses a `.cmp` file (not `.html`)
- Has separate `Controller.js` and `Helper.js` files (LWC has single `.js`)
- Uses Aura event system (component events, application events)
- More files = more complexity

### E. `@AuraEnabled` — Bridge Between Apex and Lightning

**File:** `force-app/main/default/classes/BasePollingManager.cls`

```apex
@AuraEnabled(cacheable=true)
public static Map<String, Object> getSobjectRecord(Id recordId) {
    // Returns Case or CSR_Local record data
    // cacheable=true → Can be used with @wire in LWC
}
```

**What `cacheable=true` means:**
- Salesforce caches the result on the **client side**
- The method can be used with `@wire` decorator in LWC
- **Cannot** perform DML (insert/update/delete)
- Improves performance — reduces server round-trips
- For read-only operations only

**What `cacheable=false` (default) means:**
- Not cached
- **Can** perform DML
- Used with `imperative Apex` calls (not `@wire`)
- Must be called explicitly in JS: `methodName({ params }).then().catch()`

---

## 4️⃣ Real-Time Business Scenario

### Medical Review Dashboard in a Pharma Safety App

**Business Requirement:**
Medical reviewers need a rich, interactive dashboard to review case safety reports, timelines of events, products, and medical history — all on a single page.

**Classic Approach (Old):**
- Build multiple Visualforce pages
- Full page refresh on every action
- No reusable components
- Poor mobile experience

**Lightning Approach (What Your Project Does):**
- Build `medicalReview` LWC component with sections for EPA, Products, Events, Medical History
- Use `@wire` for automatic data loading
- Use `lightning/platformWorkspaceApi` for tab navigation in console layout
- Export to PDF using `MedicalReviewExportPdfController`
- Push notifications via Platform Events when export is complete

**Result:**
- Single-page application experience
- Real-time updates without page refresh
- Mobile-ready
- Reusable component library

---

## 5️⃣ Technical Deep Dive

### LWC Lifecycle (Lightning-specific — Classic has no equivalent)

```
constructor()     → Component created, DOM not ready
connectedCallback() → Component inserted into DOM
renderedCallback() → Component rendered/re-rendered
disconnectedCallback() → Component removed from DOM
errorCallback(error, stack) → Child component error caught
```

### Data Flow in Lightning

```
Salesforce Database
      ↓
Apex (@AuraEnabled)   OR   Lightning Data Service (wire adapters)
      ↓                              ↓
JS Controller (@wire or imperative)
      ↓
HTML Template (one-way binding: {variable})
      ↑
User Action → JS Handler → Update property → Re-render
```

### Key Lightning Decorators

| Decorator | Purpose |
|-----------|---------|
| `@api` | Public property — accessible from parent component |
| `@track` | Reactive private property (deep watching) |
| `@wire` | Declarative connection to Apex or Wire Adapter |

> In modern LWC, all reactive properties are tracked automatically. `@track` is only needed for deep mutation of objects/arrays.

---

## 6️⃣ Code Example — LWC Component (Lightning Experience)

```javascript
// myComponent.js — LWC (Lightning Experience)
import { LightningElement, api, wire } from 'lwc';
import { getRecord } from 'lightning/uiRecordApi';
import { ShowToastEvent } from 'lightning/platformShowToastEvent';
import getCaseDetails from '@salesforce/apex/CaseService.getCaseDetails';

const FIELDS = ['Case.CaseNumber', 'Case.Status'];

export default class MyComponent extends LightningElement {
    @api recordId;         // Received from parent or record page
    caseData;
    error;

    // Declarative @wire — auto-calls when recordId changes
    @wire(getRecord, { recordId: '$recordId', fields: FIELDS })
    wiredRecord({ error, data }) {
        if (data) {
            this.caseData = data;
        } else if (error) {
            this.showError(error.body.message);
        }
    }

    // Imperative Apex call — for DML or conditional calls
    handleSaveClick() {
        getCaseDetails({ caseId: this.recordId })
            .then(result => {
                this.caseData = result;
                this.dispatchEvent(new ShowToastEvent({
                    title: 'Success',
                    message: 'Case loaded',
                    variant: 'success'
                }));
            })
            .catch(error => {
                this.showError(error.body.message);
            });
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

```html
<!-- myComponent.html -->
<template>
    <lightning-card title="Case Details">
        <template lwc:if={caseData}>
            <p>Case Number: {caseData.fields.CaseNumber.value}</p>
            <p>Status: {caseData.fields.Status.value}</p>
        </template>
        <template lwc:else>
            <lightning-spinner alternative-text="Loading"></lightning-spinner>
        </template>
        <div slot="footer">
            <lightning-button label="Load Case" onclick={handleSaveClick}></lightning-button>
        </div>
    </lightning-card>
</template>
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **Can you use Visualforce in Lightning?** | Yes — in a Visualforce `iframe`, but it has limitations and is not recommended for new development |
| 2 | **What is Lightning Locker Service?** | Security sandbox that isolates components from each other's DOM |
| 3 | **Can you migrate Aura to LWC?** | Yes — Salesforce provides migration guides; LWC is recommended for all new development |
| 4 | **What is `@wire`?** | Declarative decorator that connects LWC to Apex or Wire Adapters for automatic data fetching |
| 5 | **What is cacheable=true?** | Marks an Apex method as read-only and cacheable, allowing use with `@wire` |
| 6 | **What is Lightning Design System (SLDS)?** | Salesforce's CSS framework for consistent UI look and feel in Lightning |
| 7 | **What is Lightning App Builder?** | Drag-and-drop tool to build record, app, and home pages with Lightning components |
| 8 | **Can LWC call Aura?** | LWC cannot directly call Aura methods, but Aura can embed LWC |
| 9 | **What are base Lightning components?** | Pre-built components like `lightning-button`, `lightning-input`, `lightning-datatable` |
| 10 | **What is `ShowToastEvent`?** | LWC event to display toast notification messages in Lightning Experience |
| 11 | **What is Lightning Data Service?** | Built-in service to read/write records without Apex — uses `getRecord`, `updateRecord`, `createRecord` |
| 12 | **Why is LWC faster than Aura?** | LWC uses native browser Web Component APIs — less framework overhead |
| 13 | **What is `lwc:if` vs `if:true`?** | `lwc:if` is the modern syntax (API v55+); `if:true` is the older Aura-style conditional — deprecated |
| 14 | **What is `@api`?** | Marks a property as public — parent components can pass data to it |
| 15 | **Is Salesforce Classic deprecated?** | Not officially removed, but no new features are added. Lightning is the present and future |

---

## 8️⃣ Tricky Questions & Common Mistakes

### ❌ Mistake: "Visualforce is dead"
> Visualforce still works in Lightning Experience (inside iframes). But it doesn't get new Lightning features. Use LWC for new custom UI.

### ❌ Mistake: "Aura and LWC are the same"
> They're both Lightning frameworks but different:
> - Aura = proprietary framework, more complex
> - LWC = web standards-based, faster, simpler

### ❌ Tricky: When does `@wire` NOT work?
> `@wire` only works with `@AuraEnabled(cacheable=true)` Apex methods. If you need to call an Apex method that does DML, you **must** use imperative Apex (`.then().catch()` pattern).

### ❌ Tricky: Can you use `@track` with `@api`?
> No. `@api` is public (parent can set it). `@track` is for private reactive properties. They are mutually exclusive. `@api` properties are automatically reactive.

---

## 9️⃣ Project-Based Interview Explanation

> *"Our project is fully on Lightning Experience. We have both Aura and LWC components. For example, the `medicalReview` LWC component is a complex dashboard that medical reviewers use to review patient data, event timelines, products, and generate reports.*
>
> *In that component, we use `@wire` with `getRecord` from Lightning Data Service for user data, and we call multiple Apex methods imperatively for different sections of the review. We use `lightning/platformWorkspaceApi` for console tab management, which is a purely Lightning Experience feature.*
>
> *We also have Aura components like `CSR_Summary`, `CSR_Grid`, and `CSRForm` which were built earlier in the project. These handle the main case entry forms. As we add new components, we prefer LWC because it's simpler, performs better, and follows web standards."*

---

## 📝 10. Revision Notes

```
╔═══════════════════════════════════════════════════════════╗
║       CLASSIC vs LIGHTNING — REVISION NOTES               ║
╚═══════════════════════════════════════════════════════════╝

CLASSIC
───────
• Old UI framework (HTML + JS + Apex/Visualforce)
• Uses Visualforce pages
• No App Builder, no mobile, no path, no kanban
• Still functional but no new feature investment

LIGHTNING EXPERIENCE
─────────────────────
• Modern UI (SLDS + Aura/LWC)
• Two frameworks: Aura (2014) + LWC (2019)
• App Builder, Utility Bar, Path, Kanban, Console
• Mobile-first, responsive design

AURA vs LWC
───────────
• Aura: .cmp file, Controller+Helper JS, Aura events
• LWC: .html + .js + .css, ES6, DOM events, faster
• New dev → always use LWC

KEY LWC DECORATORS
───────────────────
• @api      → Public property (parent → child data)
• @track    → Deep reactive (private)
• @wire     → Declarative Apex/adapter binding

@AuraEnabled
─────────────
• cacheable=true  → Read-only, works with @wire, cached
• cacheable=false → Can do DML, imperative calls only

LWC LIFECYCLE
─────────────
• constructor()
• connectedCallback()
• renderedCallback()
• disconnectedCallback()
• errorCallback()

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• LWC: medicalReview, casePollingManager, taskContainerWidget (56 total)
• Aura: CSR_Summary, CSRForm, CSR_Grid, CSR_Navigation (100+ total)
• @AuraEnabled(cacheable=true): BasePollingManager, CaseGatewayService
• Lightning imports: platformWorkspaceApi, navigation, platformShowToastEvent
• File: force-app/main/default/lwc/medicalReview/medicalReview.js
```

---

## ✅ 11. Final Checklist

### 🔟 Top 10 Points
1. Classic = Visualforce; Lightning = Aura + LWC
2. LWC is preferred for new development (web standards)
3. Aura is in maintenance mode — no new features planned
4. `@wire` only works with `cacheable=true` Apex methods
5. `@api` = public property; `@track` = deep reactive; `@wire` = data binding
6. LWC lifecycle: constructor → connectedCallback → renderedCallback
7. Lightning Locker = security sandbox for components
8. `lwc:if` is modern; `if:true` is deprecated
9. Lightning Data Service (`getRecord`) avoids Apex for simple reads
10. Lightning Experience has Console, Utility Bar, App Builder — Classic does not

### ❓ 5 Most Likely Questions
1. *"What is the difference between Aura and LWC?"*
2. *"What is `@AuraEnabled(cacheable=true)` vs non-cacheable?"*
3. *"How does `@wire` work in LWC?"*
4. *"Can you use Visualforce in Lightning Experience?"*
5. *"What LWC lifecycle hooks have you used?"*

---

*📌 Next: [Q3 — Explain the Architecture of Salesforce](./Q3_Salesforce_Architecture.md)*
