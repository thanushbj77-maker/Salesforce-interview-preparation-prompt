# 🎯 Question 9: What is a Lightning App Builder?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"Lightning App Builder is a drag-and-drop tool in Salesforce that lets you build Lightning pages — record pages, app pages, and home pages — by placing standard and custom components onto a canvas without writing code. Each page is stored as a FlexiPage metadata type. In our project, we have over 10 FlexiPages including `Case_Console`, `Case_Record_Page_New`, and `CSR_Local_Record_Page` — these embed our custom Aura and LWC components to build the complex case safety reporting UI."*

### 🔊 Detailed Answer (1–2 minutes)
> *"Lightning App Builder is a point-and-click tool for building the layout of Lightning pages. It's the modern replacement for classic Page Layouts in terms of UI composition.*
>
> *You can build three types of pages: Record Pages (shown when you view a specific record), App Pages (custom tabs in a Lightning App), and Home Pages (the home tab).*
>
> *What makes it powerful is that you can add both standard Salesforce components — like Record Detail, Related List, Chatter — and your own custom LWC or Aura components. You can also set conditional visibility: show a component only if a field has a certain value, or only for mobile users, or only if a user has a specific permission.*
>
> *In our project, FlexiPages like `Case_Console` are the main container for all our custom components — `CSR_Summary` for case summary, `CSRForm` for data entry, `CSR_Grid` for related list display. The FlexiPage is what ties all these components together on a single page."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 Three Types of Lightning Pages

| Page Type | Where It Appears | Use Case |
|-----------|-----------------|---------|
| **Record Page** | When viewing a specific record | Custom Case detail page |
| **App Page** | As a tab in a Lightning App | Dashboard, search tools |
| **Home Page** | Home tab | Org-wide home with reports |

---

### 📌 Key Features of Lightning App Builder

**1. Component Placement**
- Drag standard or custom components onto a page canvas
- Arrange in columns (1, 2, or 3 column layouts)
- Nest within tabs or accordion sections

**2. Conditional Visibility**
- Show/hide components based on:
  - Record field values (e.g., show component only when Status = 'Open')
  - User's Profile
  - Device type (Desktop vs Phone)
  - Custom Permissions

**3. Page Assignment**
- Assign a page as Default
- Assign by App
- Assign by App and Profile
- Assign by App and Record Type
- Assign by App, Profile, and Record Type (most granular)

**4. Dynamic Forms** (Lightning-only feature)
- Move individual fields out of page layouts and into the FlexiPage directly
- Apply conditional visibility to individual fields (not just components)
- More granular than page layouts

---

### 📌 FlexiPage Metadata

Every page built in Lightning App Builder is stored as a `.flexipage-meta.xml` file:

```xml
<!-- Example: Case_Layout.flexipage-meta.xml (simplified) -->
<FlexiPage>
    <masterLabel>Case Layout</masterLabel>
    <pageType>RecordPage</pageType>
    <sobjectType>Case</sobjectType>
    <flexiPageRegions>
        <name>main</name>
        <itemInstances>
            <componentInstance>
                <componentName>force:recordDetail</componentName>
            </componentInstance>
            <componentInstance>
                <componentName>c:csrSummary</componentName>
            </componentInstance>
        </itemInstances>
    </flexiPageRegions>
</FlexiPage>
```

---

### 📌 Making a LWC Available in Lightning App Builder

```xml
<!-- myComponent.js-meta.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>59.0</apiVersion>
    <isExposed>true</isExposed>  <!-- Must be true to appear in App Builder -->
    <targets>
        <target>lightning__RecordPage</target>   <!-- Record pages -->
        <target>lightning__AppPage</target>       <!-- App pages -->
        <target>lightning__HomePage</target>      <!-- Home pages -->
    </targets>
    <targetConfigs>
        <targetConfig targets="lightning__RecordPage">
            <property name="recordId" type="String" label="Record Id"/>
        </targetConfig>
    </targetConfigs>
</LightningComponentBundle>
```

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. FlexiPages in Your Project

**File location:** `force-app/main/default/flexipages/`

| FlexiPage | Type | Purpose |
|-----------|------|---------|
| `Case_Console.flexipage-meta.xml` | RecordPage | Main Case record page (Console app) |
| `Case_Layout.flexipage-meta.xml` | RecordPage | Standard Case record view |
| `Case_Layout_SM.flexipage-meta.xml` | RecordPage | Small/mobile Case view |
| `Case_Record_Page_New.flexipage-meta.xml` | RecordPage | New Case creation page |
| `Case_Record_Page_Collapse.flexipage-meta.xml` | RecordPage | Collapsed/condensed Case view |
| `CSR_Local_Record_Page.flexipage-meta.xml` | RecordPage | Country-specific local case page |
| `CSR_Local_Record_Page_New.flexipage-meta.xml` | RecordPage | New local case creation |
| `Connected_Analytics_UtilityBar.flexipage-meta.xml` | AppPage | Analytics utility bar integration |
| `External_Analytics_UtilityBar.flexipage-meta.xml` | AppPage | External analytics bar |
| `External_Dashboard_Record_Page.flexipage-meta.xml` | RecordPage | Dashboard record view |

### B. Console Navigation — Case_Console FlexiPage

The `Case_Console` FlexiPage uses **Console Navigation** — this is an advanced Lightning App feature that provides:
- Workspace Tabs (multiple records open simultaneously)
- Utility Bar (floating tools at the bottom)
- Subtabs within a workspace

This is confirmed by `medicalReview.js` using:
```javascript
import { EnclosingTabId, setTabLabel, setTabIcon, IsConsoleNavigation } 
    from 'lightning/platformWorkspaceApi';
```

### C. CSR_FlexiPageTemplate — Custom Layout Template

**File:** `force-app/main/default/aura/CSR_FlexiPageTemplate/`

Your project has a **custom FlexiPage template** (`CSR_FlexiPageTemplate`) — this is an advanced feature where you define your own page template (column layouts) for use in Lightning App Builder, beyond the standard 2-column or 3-column layouts.

---

## 4️⃣ Real-Time Business Scenario

### Complex Case Safety Report Page

**Requirement:**
- Medical reviewers need a single page showing: Case Summary, Patient Data, Reaction Events, Products, Documents, and Tasks
- Data entry users need a simplified page with just the form
- Mobile users need a compact view

**Solution with Lightning App Builder:**

```
Case_Console FlexiPage:
  ├── CSR_Summary Aura component (case header)
  ├── Tab 1: CSRForm (data entry)
  ├── Tab 2: medicalReview LWC (medical review dashboard)
  ├── Tab 3: CSR_Grid (related lists)
  ├── Tab 4: CSR_Attachments (documents via Box)
  └── Utility Bar: CSRBellNotification, task widgets

Case_Layout_SM FlexiPage (mobile):
  └── Simplified 1-column layout with key fields only

Conditional Visibility:
  → medicalReview tab: only shown when Status = 'Medical Review'
  → CSR_Grid: only shown for Data Entry profile users
```

---

## 5️⃣ Technical Deep Dive

### Dynamic Forms vs Page Layouts

| Feature | Classic Page Layout | Dynamic Forms |
|---------|--------------------|--------------| 
| Field placement | On layout (all or nothing) | On FlexiPage (individually) |
| Conditional field visibility | ❌ | ✅ |
| Field sections | On layout | On FlexiPage |
| Performance | Standard | Faster (loads on demand) |
| Supported objects | All | Most (not all) |

### `@api` on LWC for App Builder Properties

```javascript
// myComponent.js
export default class MyComponent extends LightningElement {
    @api recordId;    // Automatically set by App Builder/record page
    @api userId;      // Can be configured by admin in App Builder
    
    // Admin in App Builder can set this via property panel:
    @api showPanel = true;  // Shows as checkbox in App Builder config
}
```

---

## 6️⃣ Code Example — LWC for Lightning App Builder

```javascript
// caseStatusPanel.js
import { LightningElement, api, wire } from 'lwc';
import { getRecord } from 'lightning/uiRecordApi';

const FIELDS = ['Case.Status', 'Case.Priority'];

export default class CaseStatusPanel extends LightningElement {
    @api recordId;              // Auto-set by App Builder record page context
    @api showPriority = false;  // Configurable property in App Builder

    @wire(getRecord, { recordId: '$recordId', fields: FIELDS })
    caseRecord;

    get status() {
        return this.caseRecord?.data?.fields?.Status?.value;
    }

    get priority() {
        return this.caseRecord?.data?.fields?.Priority?.value;
    }
}
```

```xml
<!-- caseStatusPanel.js-meta.xml -->
<LightningComponentBundle>
    <apiVersion>59.0</apiVersion>
    <isExposed>true</isExposed>
    <targets>
        <target>lightning__RecordPage</target>
    </targets>
    <targetConfigs>
        <targetConfig targets="lightning__RecordPage">
            <!-- recordId is auto-provided, no need to declare -->
            <property name="showPriority" 
                      type="Boolean" 
                      label="Show Priority" 
                      default="false"/>
        </targetConfig>
    </targetConfigs>
</LightningComponentBundle>
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **What is a FlexiPage?** | The metadata type for pages built in Lightning App Builder |
| 2 | **What are the 3 types of Lightning pages?** | Record Page, App Page, Home Page |
| 3 | **How do you make a LWC available in App Builder?** | Set `isExposed=true` and declare `targets` in `.js-meta.xml` |
| 4 | **What is `@api recordId`?** | Public property auto-populated by the record page context |
| 5 | **What is conditional component visibility?** | Show/hide components in App Builder based on field values, profile, device, or permissions |
| 6 | **What is Dynamic Forms?** | Moving individual fields to FlexiPage with per-field conditional visibility |
| 7 | **What is Console Navigation?** | A Lightning App type that opens records in workspace tabs and subtabs |
| 8 | **What is a Utility Bar?** | A persistent bar at the bottom of a Console app for tools like phone, notes, tasks |
| 9 | **What is `targetConfigs` in meta.xml?** | Defines configurable properties that admins can set in Lightning App Builder for each component instance |
| 10 | **Can you have multiple FlexiPages for the same record type?** | Yes — assigned by different App, Profile, or Record Type combinations |

---

## 8️⃣ Tricky Questions

### ❌ Tricky: "Is Lightning App Builder only for admins?"
> No — developers build the LWC/Aura components that appear in it. Admins drag-and-drop them on the canvas. It's a collaboration between developers and admins.

### ❌ Tricky: "What is `isExposed=false`?"
> The component exists but is NOT available in Lightning App Builder. It's used as a child component only.

---

## 9️⃣ Project-Based Interview Explanation

> *"We use Lightning App Builder extensively through FlexiPages. The main Case page (`Case_Console`) is a Console-navigation page — it supports workspace tabs so medical reviewers can have multiple cases open simultaneously. We have a custom FlexiPage template (`CSR_FlexiPageTemplate`) built as an Aura component that provides our specific column layout beyond what standard App Builder offers. Our components like `CSR_Summary`, `CSRForm`, and `medicalReview` are exposed for use in App Builder via `isExposed=true` in their meta.xml files."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║          LIGHTNING APP BUILDER — REVISION NOTES           ║
╚══════════════════════════════════════════════════════════╝

LIGHTNING APP BUILDER
─────────────────────
• Drag-and-drop tool for building Lightning pages
• Output: FlexiPage (.flexipage-meta.xml)
• 3 page types: Record, App, Home

KEY FEATURES
─────────────
• Standard + custom components
• Conditional visibility (field, profile, device, permission)
• Dynamic Forms (per-field conditional)
• Page assignment: Default / App / App+Profile / App+RecordType

LWC FOR APP BUILDER
────────────────────
• isExposed: true (required)
• targets: declare lightning__RecordPage, AppPage, etc.
• targetConfigs: define admin-configurable properties
• @api recordId: auto-set on record pages

CONSOLE NAVIGATION
──────────────────
• Workspace tabs = multiple records open at once
• Utility bar = persistent bottom tools
• lightning/platformWorkspaceApi for tab management

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• 10+ FlexiPages: Case_Console, Case_Layout, CSR_Local_Record_Page
• CSR_FlexiPageTemplate: Custom Aura template component
• Console nav: EnclosingTabId, IsConsoleNavigation in medicalReview.js
• Components embedded: CSR_Summary, CSRForm, CSR_Grid, medicalReview
```

---

*📌 Next: [Q10 — What are Lightning Components? What are the types?](./Q10_Lightning_Components.md)*
