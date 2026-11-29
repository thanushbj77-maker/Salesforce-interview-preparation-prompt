# 🎯 Question 11: Explain the Lifecycle Methods in Aura and LWC

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"LWC has 5 lifecycle hooks: `constructor`, `connectedCallback`, `renderedCallback`, `disconnectedCallback`, and `errorCallback`. The most commonly used are `connectedCallback` for initialization — loading data, setting up subscriptions — and `disconnectedCallback` for cleanup like clearing timers or unsubscribing. In our `casePollingManager` LWC, `connectedCallback` starts the polling mechanism to detect case changes, and `disconnectedCallback` stops the polling to prevent memory leaks."*

### 🔊 Detailed Answer (1–2 minutes)
> *"In LWC, lifecycle hooks are methods that the framework calls at specific points in the component's life. `constructor` fires first when the component is created — the DOM isn't ready yet, so you shouldn't access the template. `connectedCallback` fires when the component is inserted into the DOM — this is where you load initial data, subscribe to LMS, start polling, or set up event listeners. `renderedCallback` fires after every render — be careful here because it can fire multiple times and cause infinite loops if you update reactive properties inside it. `disconnectedCallback` fires when the component is removed — clean up timers and subscriptions here. `errorCallback` catches errors from child components.*
>
> *In Aura, the equivalent lifecycle is: `init` (component initialization), `render` (before DOM update), `afterRender` (after DOM update), `rerender` (on re-renders), and `unrender` (component removed).*
>
> *In practice, LWC lifecycle is simpler and cleaner than Aura's. In our `casePollingManager`, we use `connectedCallback` to start a 30-second polling interval that checks for case record changes, and `disconnectedCallback` to stop the polling when the user navigates away."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 LWC Lifecycle Hooks — Complete Flow

```
Component Created
      ↓
constructor()           ← First hook; parent before child; DOM not ready
      ↓
connectedCallback()     ← Component in DOM; child before parent; use for init
      ↓
render()                ← Internal framework method (do NOT override in custom code)
      ↓
renderedCallback()      ← After every render; use with isRendered guard
      ↓
(Component is in DOM and running...)
      ↓
disconnectedCallback()  ← Component removed from DOM; use for cleanup
      ↓
errorCallback(error, stack) ← Child throws error; caught by parent
```

---

### 📌 LWC Hook Details

| Hook | When | Use For | Caution |
|------|------|---------|---------|
| `constructor()` | Component instance created | Super initialization, properties | No DOM access yet; don't access `template` |
| `connectedCallback()` | Component added to DOM | Load data, subscribe LMS, start timers | Fires multiple times on reconnect |
| `renderedCallback()` | After each render | 3rd party lib init (D3.js), DOM refs | Can cause infinite loop — use `isRendered` flag |
| `disconnectedCallback()` | Component removed | Unsubscribe, clear timers | Always clean up here |
| `errorCallback(error, stack)` | Child throws error | Error boundary logging | Only catches errors from child components |

---

### 📌 Order of Hooks in Parent-Child

```
Parent constructor()
  Child constructor()
  Child connectedCallback()
Parent connectedCallback()
  Child renderedCallback()
Parent renderedCallback()
```

> **Key:** constructor = parent first; connectedCallback = child first; renderedCallback = child first

---

### 📌 Aura Lifecycle Methods

| Aura Method | Equivalent LWC | When |
|------------|---------------|------|
| `init` handler | `connectedCallback` | Component initialized |
| `render` | (internal) | Before DOM update |
| `afterRender` | `renderedCallback` | After DOM update |
| `rerender` | `renderedCallback` | On subsequent renders |
| `unrender` | `disconnectedCallback` | Component destroyed |

**Aura syntax:**
```xml
<!-- In .cmp file -->
<aura:handler name="init" value="{!this}" action="{!c.doInit}"/>
```

```javascript
// In Controller.js
({
    doInit: function(component, event, helper) {
        helper.loadData(component); // Initialize component
    }
})
```

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. `casePollingManager` LWC — Real Lifecycle Usage

**File:** `force-app/main/default/lwc/casePollingManager/casePollingManager.js`

```javascript
export default class CasePollingManager extends LightningElement {
    @api recordId;
    pollingIntervalFromSettings = 30000; // 30 seconds
    subscription = null;

    // ✅ Wire — reactive connection to Apex (auto-calls on recordId change)
    @wire(getSobjectRecord, { recordId: '$recordId' })
    wiredCaseRecord(result) {
        this.wiredCaseRecordResult = result;
        const { data, error } = result;
        if (data?.isDataRetrieved) {
            if (this.isRecordModified(data.lastModifiedDate) && !this.skipPollingRefreshOnlyOneTime) {
                this.dispatchEvent(new RefreshEvent());  // Refresh page
                this.publishMessageToChannel();           // Notify via LMS
            }
        }
    }

    // ✅ connectedCallback — called when component enters the DOM
    connectedCallback() {
        // Get tab info (Console navigation) with 1 second delay
        setTimeout(() => {
            getFocusedTabInfo().then((tabInfo) => {
                this.focusedTabId = tabInfo.tabId;
                this.loadPollingSettings();  // Load config from Custom Settings
            });
        }, 1000);
    }

    // ✅ disconnectedCallback — called when component leaves the DOM
    disconnectedCallback() {
        this.stopPolling();  // ← CRITICAL: stop timer to prevent memory leak
    }
}
```

**What this demonstrates:**

1. **`connectedCallback`** starts the polling cycle — loads Custom Setting configuration, then starts a `setTimeout` loop
2. **`disconnectedCallback`** stops polling when user navigates away — prevents memory leak and unnecessary API calls
3. **`@wire` with function** — the wire handler executes on every new data fetch, checking if the record was modified since last check
4. **`RefreshEvent`** — when record change detected, fires a Lightning refresh event to reload the full page
5. **LMS publish** — also notifies other components on the page via `IVP_ChangeNotifierLightningService` message channel

---

## 4️⃣ Real-Time Business Scenario

### Auto-Refresh for Concurrent Case Editing

**Requirement:**
When multiple users are working on the same Case Safety Report simultaneously, User A's changes should be reflected on User B's screen within 30 seconds without manual refresh.

**Solution using LWC Lifecycle:**

```
connectedCallback():
  → Load polling interval (30s) from Custom Settings
  → Start setTimeout loop calling refreshApex every 30s
  → Subscribe to LMS channel for immediate notifications

@wire(getSobjectRecord):
  → On each poll, check if LastModifiedDate changed
  → If changed: dispatch RefreshEvent (full page refresh)
  → Also publish LMS message to notify all components

disconnectedCallback():
  → Set disablePolling = true
  → Timer stops on next iteration (clean exit)
```

---

## 5️⃣ Technical Deep Dive

### Common Mistakes with `renderedCallback`

```javascript
// ❌ DANGEROUS — causes infinite render loop
renderedCallback() {
    this.myProperty = 'updated'; // Triggers re-render → renderedCallback again
}

// ✅ CORRECT — use isRendered guard
isRendered = false;
renderedCallback() {
    if (!this.isRendered) {
        this.isRendered = true;
        // Initialize 3rd party library like D3.js
        this.initChart();
    }
}
```

### `constructor` Limitations

```javascript
constructor() {
    super(); // Required in LWC
    // ❌ Cannot do this — DOM not ready
    // this.template.querySelector('.myDiv'); 
    
    // ✅ Can do this — set simple properties
    this.myProperty = 'initial value';
}
```

### Error Boundary Pattern

```javascript
// Parent component catches child errors
errorCallback(error, stack) {
    console.error('Child error:', error.message);
    console.error('Stack:', stack);
    this.showErrorToUser = true;
    this.errorMessage = error.message;
}
```

---

## 6️⃣ Code Example — Full Lifecycle Pattern

```javascript
import { LightningElement, api, wire } from 'lwc';
import { subscribe, unsubscribe, MessageContext } from 'lightning/messageService';
import { refreshApex } from '@salesforce/apex';
import getCaseData from '@salesforce/apex/CaseService.getCaseData';
import MY_CHANNEL from '@salesforce/messageChannel/MyChannel__c';

export default class LifecycleDemo extends LightningElement {
    @api recordId;
    isRendered = false;
    subscription = null;
    pollingTimer = null;
    wiredResult;

    @wire(MessageContext) messageContext;

    @wire(getCaseData, { caseId: '$recordId' })
    wiredCaseData(result) {
        this.wiredResult = result;  // Store for refreshApex
    }

    // 1. CONSTRUCTOR — first hook, parent before child
    constructor() {
        super();
        // Initialize non-reactive properties only
        this.isLoading = false;
    }

    // 2. CONNECTED — component in DOM, child before parent
    connectedCallback() {
        // Subscribe to LMS
        this.subscription = subscribe(
            this.messageContext,
            MY_CHANNEL,
            (message) => this.handleMessage(message)
        );
        // Start auto-refresh every 30 seconds
        this.pollingTimer = setInterval(() => {
            refreshApex(this.wiredResult);
        }, 30000);
    }

    // 3. RENDERED — after each render (use guard!)
    renderedCallback() {
        if (!this.isRendered) {
            this.isRendered = true;
            // DOM available — initialize 3rd-party chart
        }
    }

    // 4. DISCONNECTED — cleanup is mandatory
    disconnectedCallback() {
        // Unsubscribe from LMS
        unsubscribe(this.subscription);
        this.subscription = null;
        // Clear polling timer
        if (this.pollingTimer) {
            clearInterval(this.pollingTimer);
        }
    }

    // 5. ERROR — catch child component errors
    errorCallback(error, stack) {
        console.error('Error:', error.message);
    }

    handleMessage(message) {
        refreshApex(this.wiredResult);
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **What is `connectedCallback` used for?** | Initializing data, subscribing to LMS, starting timers |
| 2 | **Why should you clean up in `disconnectedCallback`?** | To prevent memory leaks from lingering timers/subscriptions |
| 3 | **What happens if you update a reactive property in `renderedCallback`?** | Causes an infinite render loop — always use an `isRendered` guard |
| 4 | **What is `errorCallback` used for?** | Catching errors thrown by child components |
| 5 | **In what order do parent/child lifecycle hooks fire?** | constructor: parent→child; connectedCallback: child→parent; renderedCallback: child→parent |
| 6 | **What is `refreshApex`?** | LWC utility to re-execute a `@wire` Apex call and refresh cached data |
| 7 | **What is `RefreshEvent`?** | A Lightning standard event that tells the page to do a full record refresh |
| 8 | **Can you access the DOM in `constructor`?** | No — the DOM isn't ready yet in `constructor` |
| 9 | **What is Aura's equivalent of `connectedCallback`?** | The `init` handler in the Controller |
| 10 | **What is `aura:handler name="init"`?** | Aura syntax for calling a function when the component initializes |

---

## 8️⃣ Tricky Questions

### ❌ Tricky: "Does `connectedCallback` fire only once?"
> No. If the component is removed and re-added to the DOM (e.g., in a conditional `lwc:if`), `connectedCallback` fires again. Always handle this gracefully.

### ❌ Tricky: "What if you throw in `constructor`?"
> The component fails to mount and an error bubbles to the parent's `errorCallback`.

---

## 9️⃣ Project-Based Interview Explanation

> *"A perfect example of lifecycle hooks in our project is `casePollingManager`. This component polls the server every 30 seconds to check if the Case record has been modified by another user.*
>
> *In `connectedCallback`, we first get the focused Console tab ID, then load the polling interval from a Custom Setting, and finally start the polling loop using `setTimeout`. We also subscribe to a Lightning Message Service channel here.*
>
> *In `disconnectedCallback`, we set `disablePolling = true` which stops the polling timer on its next iteration — this prevents memory leaks when the user navigates to a different record or closes the tab.*
>
> *When the `@wire` detects a changed `LastModifiedDate`, it dispatches a `RefreshEvent` and publishes an LMS message — both of which cause the page to refresh, showing the latest data to all concurrent users."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║       LWC LIFECYCLE METHODS — REVISION NOTES             ║
╚══════════════════════════════════════════════════════════╝

LWC LIFECYCLE ORDER
────────────────────
1. constructor()         → parent first; no DOM; super() required
2. connectedCallback()   → child first; DOM ready; init/subscribe/timers
3. render()              → framework internal; don't override
4. renderedCallback()    → child first; every render; use isRendered guard
5. disconnectedCallback() → cleanup; unsubscribe; clear timers
6. errorCallback(e,s)    → parent catches child errors

PARENT-CHILD ORDER
──────────────────
constructor:        Parent → Child
connectedCallback:  Child → Parent
renderedCallback:   Child → Parent

KEY RULES
──────────
• Never access DOM in constructor
• Use isRendered guard in renderedCallback
• Always cleanup in disconnectedCallback
• errorCallback only catches CHILD errors (not self)

AURA EQUIVALENTS
─────────────────
init handler     = connectedCallback
afterRender      = renderedCallback
unrender         = disconnectedCallback

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• casePollingManager.js: connectedCallback starts 30s polling
• casePollingManager.js: disconnectedCallback stops polling
• @wire(getSobjectRecord): detects case LastModifiedDate changes
• RefreshEvent + LMS publish when change detected
• File: force-app/main/default/lwc/casePollingManager/
```

---

*📌 Next: [Q12 — What is the difference between Aura Components and LWC?](./Q12_Aura_vs_LWC.md)*
