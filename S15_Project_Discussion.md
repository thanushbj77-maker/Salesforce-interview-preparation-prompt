# 📘 Section 15: Project Discussion and Behavioral Questions

> **Experience Level:** 4.4–5 Years | Real answers based on `namespace_tivpcore` project

> ⚠️ NOTE: These are SUGGESTED framings based on what can be observed in the codebase.
> Confirm actual personal responsibility before using in interviews.

---

## Q1: Explain Your Most Recent Salesforce Project

> *"Tell me about the Salesforce project you worked on most recently. What business problem did it solve?"*

**Suggested Answer:**
> "I worked on a pharmacovigilance (drug safety) platform built on Salesforce. The business problem: pharmaceutical companies are legally required to report adverse drug reactions — called Case Safety Reports (CSRs) — to global health authorities within strict regulatory deadlines (7-day for fatal cases, 15-day for serious cases). Manual processes were error-prone and slow.
>
> The platform automates the full lifecycle: a case comes in from a partner portal via Mulesoft integration, Salesforce creates the CSR hierarchy (case + patient + reactions + drugs), medical staff review and code the case using MedDRA/WHO Drug dictionaries, then it's submitted to EudraVigilance (EU regulatory system) automatically.
>
> Key technical components: custom trigger framework with TriggerHandler base class, service layer (CSRService — 1760 lines), asynchronous case versioning via Queueable chains (CSRCloneAsync → CSRCreateAssessmentAsync), Batch Apex for bulk case copies (CSRCaseCopyBatch), REST API endpoints called by Mulesoft, 13 Platform Events for async progress tracking, and a complex medical review LWC (medicalReview.js — 2800+ lines) with real-time case change detection."

---

## Q2: Your Role, Responsibilities, and Personal Contributions

> *"Describe your role, responsibilities, and the parts you personally designed or developed."*

**Suggested Answer Framework:**
> "In my role as [Senior Developer / Developer], my responsibilities included:
>
> **What can be verified from the codebase (confirm before claiming):**
> - Apex service layer: CSRService.cls, CaseTriggerHandler.cls
> - Async processing: CSRCloneAsync, CSRCaseCopyBatch patterns
> - LWC: medicalReview.js, casePollingManager.js
> - Integration: REST API endpoints (CSRVersionCreateAPI, CSRStatusAPI)
> - Security: Permission Sets, ApexSharingBase patterns
>
> **Example ownership statement:**
> 'I was responsible for the asynchronous case versioning workflow — when a case needed a new version (follow-up or amendment), I designed the Queueable chain that clones 50+ related objects, publishes Platform Events for progress tracking, and handles multi-stage processing for large case hierarchies.'
>
> ⚠️ Confirm which specific classes you personally wrote vs reviewed vs inherited."

---

## Q3: Walk Through a Complex Apex/LWC Feature

> *"Walk through one complex Apex or LWC feature you delivered end to end."*

**Suggested: CSR Case Versioning (CSRCloneAsync)**

> "One of the most complex features was the asynchronous case versioning process. When a pharmacovigilance case gets a Follow-Up notification, we need to create a new version — essentially a deep clone of the entire case hierarchy: patient, all reactions, all drug products, lab tests, hospitalization data — 50+ related objects.
>
> **Challenge:** This can't run synchronously — 500+ DML operations would exceed governor limits.
>
> **Design:**
> 1. `CSRVersionCreateAPI` — REST endpoint receives Mulesoft notification
> 2. `CSRService.createCSRVersionSync()` — validates request, enqueues async job
> 3. `CSRCloneAsync` (Queueable) — clones the case core in a fresh async transaction
> 4. If large hierarchy (`multiStage=true`): chains to `CSRCreateAssessmentAsync`
> 5. Each stage publishes `Job_Event__e` Platform Event for progress
> 6. `casePollingManager` LWC subscribes via LMS to show real-time progress
>
> **Key decisions:**
> - Used Queueable (not Batch) because: single-case operation, needs chaining
> - Used `Database.Stateful` on Batch for multi-case copies
> - Used `Database.setSavepoint()` for atomic commits with rollback
> - Published Platform Events even if clone fails (Publish Immediately) for error alerting"

---

## Q4: Most Difficult Production Defect Investigated

> *"What was the most difficult production defect you investigated? How did you isolate the root cause?"*

**Example Framework:**

> "One of the most challenging production issues was an intermittent case versioning failure — cases would sometimes get stuck in 'Pending' status after a Follow-Up was submitted.
>
> **Investigation:**
> 1. Enabled debug logs for the affected users — captured 3 failing transactions
> 2. Searched for `Job_Event__e` Platform Event publications — found they were published but the subscriber trigger wasn't updating the case
> 3. Traced the Platform Event trigger — found it was hitting a governor limit: the Platform Event trigger had its own transaction limits, and it was making a SOQL for a large hierarchy in a loop
> 4. The fix: moved the SOQL outside the loop using the collect-then-query bulkification pattern
>
> **Lesson:** Platform Event triggers have the same governor limits as regular triggers. A SOQL in a loop within a PE trigger is just as bad as in a regular trigger."

---

## Q5: Improved Performance / Reduced Governor Limit Consumption

> *"Describe a time you improved performance or reduced governor limit consumption."*

**Example:**

> "We had a case query in the medical review LWC that was loading the entire case hierarchy on every page load — using 15+ SOQL queries and returning 500+ rows.
>
> **Analysis:** Used the debug log and Developer Console to count SOQL statements. Found: each child object was being queried separately in a loop.
>
> **Fix:** 
> 1. Used `SimpleQuery.cls` with relationship queries — one parent-to-child SOQL fetching all related objects in a single query
> 2. Added field filtering — only fetching fields visible to the user (FLS check)
> 3. Added `@AuraEnabled(cacheable=true)` on read queries for browser-side caching
> 4. Result: 15 SOQL → 3 SOQL, page load time reduced by 60%"

---

## Q6: Integration You Built — Authentication, Retries, Monitoring

> *"Describe an integration you built. How did you handle authentication, retries, and monitoring?"*

**Answer:**

> "I worked on the Mulesoft ↔ Salesforce integration for case safety report processing.
>
> **Authentication:** Used Named Credentials (5 environments: demo, dev, dit0, dit1, poc1). Never hardcoded credentials. The RestUtility class constructs endpoint as `callout:Mulesoft_credentials_[env]/api/path`.
>
> **Retry:** Integration timeout stored failed requests in an `Integration_Queue__c` custom object with retry count and next retry time. A Scheduled Apex runs every 30 minutes to retry failed requests using exponential backoff.
>
> **Monitoring:** 
> - `IVPHTTP_Log__e` Platform Event published for every HTTP call (request, response, status)
> - `Job_Event__e` for async operation progress
> - `DIVPBASE__Job_Log__c` stores job execution history
> - LWC shows real-time job status via Platform Event subscription"

---

## Q7: Code Reviews, Branching, Deployment Approach

> "My approach:
>
> **Branching:** Feature branches from `develop`. Each branch = one JIRA ticket. PRs into develop, then develop → main for release.
>
> **Code Review Checklist:**
> - No SOQL/DML in loops
> - with sharing declared
> - Security.stripInaccessible() or WITH USER_MODE for queries
> - Test class with positive + negative + bulk scenarios
> - Custom Metadata / Named Credentials for configuration (no hardcoding)
> - Bulkification verified
>
> **Deployment:** SFDX CLI with `sf project deploy validate` for dry-run, then deploy to sandboxes (dev → dit0 → dit1 → UAT). Production: validate Sunday, Quick Deploy during maintenance window."

---

## Q8: Technical Design Disagreement — How Team Reached Decision

> "Example: There was a discussion about whether to implement the case versioning workflow as a Record-Triggered Flow or as Queueable Apex.
>
> My position: Queueable Apex, because the clone involves 50+ objects with complex business logic, needs chaining, and must handle partial failures.
>
> Other position: Flow would be easier to maintain and change without code deploys.
>
> Resolution: We agreed on a hybrid — Flow for simple field updates and status transitions (admin-maintainable), Apex for the complex clone operation. This respected both perspectives: admin agility + developer control for complex logic."

---

## Q9: Quick Fix vs Maintainable Solution Trade-off

> "Example: During a release, we found a production issue where a specific case type wasn't being processed correctly. Options:
>
> **Quick fix:** Add an `if (caseType == 'SpecialType')` condition directly in `CSRService.cls`
>
> **Maintainable fix:** Add a `CSR_Form_Rule__mdt` record that configures the behavior for that case type — no code change, deployable via metadata
>
> We went with the metadata approach even though it took 2x longer. Reason: the special case type was likely not the last — adding it via code would lead to a cascade of `if/elseif` blocks. The metadata approach also works for future case types without any code change."

---

## Q10: If You Could Redesign One Part of the Current Project

> "If I could redesign one part, it would be the validation layer. We currently have 40+ individual validator classes (CSRPatientValidator, CSRReactionValidator, etc.) — each has its own SOQL logic, its own error DTO format, and they're not easily discoverable.
>
> I'd redesign it as a metadata-driven validation engine:
> - Each validation rule defined as a `CSR_Validation_Rule__mdt` record (object, field, condition, message)
> - One `ValidationEngine.cls` that dynamically evaluates all relevant rules
> - Rules are deployable, non-technical staff can add new rules without code
> - Consistent error format across all validators
>
> This would reduce 2000+ lines of validator code to ~200 lines of engine code and X metadata records."

---

## Revision Notes

```
BEHAVIORAL QUESTIONS FRAMEWORK (STAR)
──────────────────────────────────────
Situation: What was the context?
Task: What needed to be done?
Action: What did YOU specifically do?
Result: What was the outcome (quantified if possible)?

TECHNICAL PROJECT FRAMEWORK
──────────────────────────────
1. Business problem
2. Technical solution overview
3. Specific challenges
4. Design decisions + WHY
5. Result / outcome

KEY PERSONAL PROOF POINTS FROM PROJECT
────────────────────────────────────────
✅ Async case versioning (CSRCloneAsync chain)
✅ Mulesoft integration (5 Named Credentials, REST endpoints)
✅ Medical review LWC with real-time polling
✅ Batch case copy (CSRCaseCopyBatch Stateful)
✅ Security model (26 Permission Sets, ApexSharingBase)
✅ Performance optimization (SimpleQuery central layer)
✅ Configuration-driven behavior (Custom Metadata Types)

⚠️ ALWAYS:
Distinguish what YOU built vs what you inherited or reviewed
"I designed..." vs "The team built..." vs "I enhanced..."
```
