# 🎯 Question 37: What are Reports and Dashboards in Salesforce?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"Reports in Salesforce are tools for analyzing data — they let you query and display Salesforce records in tabular, summary, matrix, or joined formats. Dashboards are visual displays of report data using charts, gauges, tables, and metrics — they give a real-time summary of business KPIs. Reports run against record data filtered by running user's sharing settings. In our pharma project, reports would be used for case safety report tracking — open cases by geography, cases approaching submission deadlines, reaction frequency by drug product. We use Apex and LWC for more complex analytical views since they require custom hierarchy traversal."*

---

## 2️⃣ Report Types

| Type | Description | Use Case |
|------|-------------|---------|
| **Tabular** | Simple list of records | Export data, see all cases |
| **Summary** | Grouped rows with subtotals | Cases by country, by status |
| **Matrix** | Grouped by rows AND columns | Cases by country × month |
| **Joined** | Multiple report blocks | Side-by-side comparison |

### Report Concepts

```
Report Type: defines which objects + fields are available
   (Standard: Accounts with Contacts, Custom: Cases with Patients)

Filters:
  Standard: Filter on fields
  Cross-filter: Include/exclude records with related records
  Row limit: Top N records

Bucket fields: Group values without formula fields
  e.g., Age < 18 → "Minor", 18-65 → "Adult", > 65 → "Senior"

Summary formulas: Custom calculations on grouped data
Row-level formulas: Per-record calculations
```

### Dashboard Components

| Component | Description |
|-----------|-------------|
| **Chart** | Bar, pie, line, funnel |
| **Gauge** | Progress toward a target |
| **Metric** | Single KPI number |
| **Table** | Tabular data from report |
| **Visualforce** | Custom VF page |
| **LWC** | Custom LWC component |

### Running User in Dashboards

```
Dynamic Dashboard: 
  "Run as logged-in user" → each viewer sees data they can access
  
Static Dashboard:
  "Run as specific user" → all viewers see same data (that user's access)
```

---

## 3️⃣ Project Context

In the pharmacovigilance context, reports would include:
- **Open Cases by Region** — Summary report on Case Safety Reports by geography
- **Cases Approaching Deadline** — Tabular report filtered by PSUR/submission due dates
- **Adverse Reaction Frequency** — Matrix report by drug product × reaction type
- **Case Status Pipeline** — Summary by status (Draft, Under Review, Submitted, Closed)

The project uses **LWC-based analytics** for complex case hierarchies (`medicalReview.js`, `casePollingManager.js`) because:
1. Requires hierarchy traversal (parent CSR + follow-up versions)
2. Needs real-time updates via Platform Events
3. Custom timeline visualization not possible in standard reports

---

## 4️⃣ Limitations of Reports

| Limitation | Workaround |
|-----------|-----------|
| Max 2,000 rows displayed | Export to Excel via Data Export |
| No real-time data | Add filters, schedule refresh |
| Complex logic | Use Formula fields or Apex |
| Cross-object (no lookup) | Custom Report Types |
| Real-time refresh | Use LWC + Apex + Platform Events |

---

## 5️⃣ Revision Notes

```
REPORTS
────────
4 types: Tabular, Summary, Matrix, Joined
Components: Report Type, Filters, Groupings, Formulas

Report Type = data model (which objects/relationships)
Standard Report Types: pre-built
Custom Report Types: build your own

DASHBOARDS
───────────
Visual layer on top of reports
Dynamic: running user = logged-in user (data visibility)
Static: running user = specified user (same data for all)
Components: Chart, Gauge, Metric, Table, VF, LWC

LIMITS
───────
Reports: 2,000 rows displayed max, 200 million rows processed
Dashboards: 20 components per dashboard

YOUR PROJECT
────────────
• Complex case analytics via LWC (medicalReview.js)
• casePollingManager — real-time case status monitoring
• Standard reports for administrative dashboards
• Custom LWC preferred for clinical data (hierarchy, real-time)
```
