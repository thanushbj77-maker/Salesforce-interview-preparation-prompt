# 📘 Section 12: Deployment, Debugging and Release Management — Deep Dive

> **Experience Level:** 4.4–5 Years | **Skips:** Basic deployment covered in Q40

---

## Q1: Common Ways to Deploy Metadata

```
1. CHANGE SETS (Legacy, UI-based)
   Source org → Outbound Change Set → Upload → Target org → Inbound → Deploy
   Pros: Easy for admins, no CLI needed
   Cons: No delete, no version control, manual process, no CI/CD
   Use for: Simple, one-off admin changes

2. SALESFORCE CLI (SFDX) — Modern
   sf project deploy start --source-dir force-app --test-level RunLocalTests
   Pros: Automated, CI/CD compatible, source format, delete support
   Cons: Technical skill required
   Use for: Developer deployments, CI/CD pipelines

3. METADATA API (Low-level)
   Retrieve → Modify → Deploy via metadata containers
   Tools: ANT Migration Tool (legacy), custom tooling
   Use for: Custom tooling, complex automation

4. PACKAGES (ISV/ISV+)
   Unlocked Package: versioned, trackable, CI/CD, can be installed
   Managed Package: IP-protected, AppExchange
   Use for: Modular org-building, ISV products

5. COPADO / GEARSET / FLOSUM (3rd party tools)
   Git-native deployment, approval workflows, conflict detection
   Use for: Enterprise teams needing governance + automation
```

---

## Q2: Change Sets vs SFDX CLI

| Feature | Change Sets | SFDX CLI |
|---------|-------------|---------|
| Version control | ❌ | ✅ |
| Delete components | ❌ | ✅ (destructive changes) |
| CI/CD pipeline | ❌ | ✅ |
| Rollback | ❌ Manual | ✅ Git revert |
| Dependency order | Manual | Automatic |
| Test execution | ✅ | ✅ |
| Partial deployment | ❌ | ✅ |
| Package.xml | ✅ Required | Not needed (source format) |

---

## Q3: Packages — Types and When to Use

```
UNLOCKED PACKAGES:
  • Source-driven, versioned metadata containers
  • Can be installed/upgraded across orgs
  • No code protection (unlike Managed)
  • Track what's in the package + what's not
  • Use for: Modular org development, sharing code between orgs
  • CI/CD: Create version → test → promote → install
  
  sf package create --name "CSR Core" --type Unlocked
  sf package version create --package "CSR Core"
  sf package install --package 04t...

MANAGED PACKAGES:
  • Code protected (Apex not visible)
  • Namespace required
  • AppExchange distribution
  • Use for: ISV products (DIVPBASE in your project)
  
UNMANAGED PACKAGES:
  • No namespace, code visible, not upgradeable
  • Use for: Templates, sharing sample code

2GP (Second Generation Packaging):
  Uses Dev Hub, source-driven, CI/CD-friendly
  Dependencies declared in sfdx-project.json
```

---

## Q4: Sandbox in Development Lifecycle

```
SANDBOX TYPES:
  Developer Sandbox:  
    Storage: 200MB, Refresh: daily
    Use: Individual developer work, isolated testing
    Data: No production data
    
  Developer Pro Sandbox:
    Storage: 1GB, Refresh: daily
    Use: Teams, more complex testing
    
  Partial Copy Sandbox:
    Storage: 5GB, Refresh: 5 days
    Data: Subset of production data
    Use: QA testing with realistic data
    
  Full Copy Sandbox:
    Storage: Same as production, Refresh: 29 days
    Data: ALL production data
    Use: Performance testing, UAT, final validation

TYPICAL LIFECYCLE:
  Developer Sandbox → (merge to dev branch)
  Integration Sandbox → (all dev merged, integration tests)
  QA/SIT Sandbox → (regression testing)
  UAT Sandbox → (user acceptance, stakeholders)
  Production → (release!)

In your project: 
  dit0, dit1 environments correspond to DIT (Developer Integration Test) sandboxes
  demo, dev, poc environments for specific purposes
  Named Credentials per environment prevent hardcoding
```

---

## Q5: CI/CD Pipeline for Salesforce

```yaml
# Typical GitHub Actions workflow:
name: Salesforce CI/CD

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Install Salesforce CLI
        run: npm install -g @salesforce/cli
        
      - name: Authenticate to Target Org
        run: |
          echo "${{ secrets.SFDX_AUTH_URL }}" > auth.txt
          sf org login sfdx-url --sfdx-url-file auth.txt --alias targetOrg
          
      - name: Validate Deployment (Dry Run)
        run: |
          sf project deploy validate \
            --source-dir force-app \
            --test-level RunLocalTests \
            --target-org targetOrg
            
      - name: Deploy to Org (main branch only)
        if: github.ref == 'refs/heads/main'
        run: |
          sf project deploy start \
            --source-dir force-app \
            --test-level RunLocalTests \
            --target-org targetOrg

# WHAT CI CHECKS:
# 1. Deployment validates (no missing dependencies)
# 2. All tests pass with 75%+ coverage
# 3. No critical Apex errors (PMD scan)
# 4. Code review approved by senior developer
```

---

## Q6: Validation Deployment vs Quick Deployment

```
VALIDATE (Dry Run):
  Runs: Compilation + tests
  Result: Validation passes or fails (no actual deployment)
  Use: Verify deployment will succeed BEFORE deploying
  Good for: Get a "deployment receipt" you can use for Quick Deploy
  
  sf project deploy validate --source-dir force-app --test-level RunLocalTests

QUICK DEPLOYMENT:
  Uses: Pre-validated deployment receipt (within 10 days of validation)
  Skips: Running tests again (since they already passed)
  Faster: Deploy without re-running tests
  Requirement: Original validation must have used RunLocalTests or RunAllTests
  
  sf project deploy quick --job-id <validationJobId>

USE CASE:
  Monday: Run validation → takes 2 hours (tests)
  Wednesday: Deploy during maintenance window → Quick Deploy (minutes, no tests)
  
  Production deploy strategy:
  1. Validate on Wednesday morning (runs tests)
  2. Deploy Friday evening (Quick Deploy — no test re-run needed)
```

---

## Q7: Investigate Deployment Failure Due to Dependencies

```
COMMON DEPENDENCY FAILURES:

1. Missing Apex Class Reference:
   Error: "Type cannot be constructed: TriggerHandler"
   Fix: Deploy TriggerHandler.cls BEFORE CaseTriggerHandler.cls
   
2. Missing Custom Object/Field:
   Error: "Field DIVPBASE__Status__c does not exist"
   Fix: Deploy managed package / object definition first
   
3. Missing Custom Metadata:
   Error: "Record type with label X not found"
   Fix: Check deployment order
   
4. Missing Named Credential:
   Error: "Named Credential Mulesoft_credentials_dev1 not found"
   Fix: Create Named Credential in target org first
   
INVESTIGATION STEPS:
  1. Read the full error message (not just the first line)
  2. Identify the MISSING component
  3. Check if it's: 
     - In another package (DIVPBASE?) — install package first
     - In a different directory — deploy that directory first
     - A configuration item — create manually in target org
  4. Add to deployment: sf project deploy start --source-dir force-app,customMetadata
  5. Use --dry-run to test without deploying
  
TOOL: sf project deploy validate --results for detailed error
```

---

## Q8: Debug Logs — Trace Apex and Flow Execution

```
SETUP DEBUG LOGS:
  Setup > Debug Logs → New → Select User → Log Category levels

LOG CATEGORIES:
  Apex Code: DEBUG level → see System.debug() output
  Apex Profiling: INFO → see limit usage
  Database: INFO → see SOQL queries
  Workflow: FINER → see workflow execution
  Callout: INFO → see HTTP calls
  Validation: INFO → see validation rules
  
DEVELOPER CONSOLE:
  Debug menu → View Log Panels → Execution Log
  Filter: "USER_DEBUG" to see only System.debug()
  Performance: check "Executed Units (ms)" for slow methods

APEX IN DEBUG LOG:
  Look for: 
    SOQL_EXECUTE_BEGIN/END → query execution time
    DML_BEGIN/END → DML timing
    CODE_UNIT_STARTED/FINISHED → method execution
    LIMIT_USAGE_FOR_NS → governor limit usage

FLOW DEBUGGING:
  Flow debug tool: Run flow with debug mode → step-by-step execution
  Trace flags: Enable Workflow logging category
  Error: Check System Log tab in Developer Console
  
  For failing flows:
  1. Enable debug logs for the user
  2. Reproduce the issue
  3. Open log → filter by FLOW
  4. Look for FLOW_ELEMENT_FAULT or FLOW_ELEMENT_ERROR

In your project: IVPLog__e Platform Event for in-app logging
IVPHTTP_Log__e for HTTP call logging
Logger.cls — custom logging service
```

---

## Q9: Safe Rollback / Mitigation for Failed Release

```
PRE-RELEASE PREPARATION:
  1. Validation deployment: validates ALL tests pass
  2. Backup plan: know exactly what to do if deploy fails
  3. Maintenance window: deploy during low-traffic period
  4. Data backup: export affected records before deploy

IF DEPLOY FAILS (Partial):
  Salesforce deployment is ALL-OR-NOTHING at component level
  If any component fails → entire deployment fails
  No partial deployment committed
  → Fix the failing component, re-deploy

PRODUCTION ISSUE AFTER DEPLOY:
  Option 1: Quick Fix (hotfix)
    Create hotfix branch → fix → validate → Quick Deploy
    Fast for critical issues
    
  Option 2: Rollback
    Deploy the PREVIOUS version of changed files from Git
    sf project deploy start (old version files)
    For triggers: deploy previous trigger + handler versions
    
  Option 3: Configuration bypass (fastest)
    TriggerHandler bypass: set DIVPBASE__CSR_Automation_Configuration__c.Triggers__c = true
    Disables ALL triggers immediately via Custom Setting (no code deploy)
    Then fix and re-deploy properly
    
  Option 4: Permission bypass
    Temporarily remove Permission Set causing issue
    Buy time to fix the real problem
    
Your project pattern: CSR_Automation_Configuration__c Custom Setting
  → Admin can disable all triggers immediately without deployment
  → Critical safety valve for production incidents
```

---

## Q10: Defect Reported Only in Production — Investigation

```
CHALLENGE: Can't reproduce in sandbox

STEP-BY-STEP INVESTIGATION:

1. GATHER INFO:
   What user? What action? What error message? What time?
   
2. CHECK PRODUCTION DEBUG LOGS:
   Setup > Debug Logs → check if log exists for that user/time
   If no log: Enable logs for that user, ask them to reproduce
   
3. ANALYZE THE LOG:
   Filter by: ERROR, EXCEPTION, FATAL_ERROR
   Check governor limits: LIMIT_USAGE_FOR_NS
   Check SOQL count, DML count, CPU time
   
4. CHECK PRODUCTION DATA:
   Is there production data that doesn't exist in sandbox?
   Large volume (sandbox has 10K records, prod has 10M)?
   Specific record configuration?
   
5. CHECK RECENT RELEASES:
   What was deployed recently?
   Git log: what changed in the last 2 weeks?
   
6. CHECK SYSTEM EVENTS:
   Was there a Salesforce seasonal release?
   Any critical updates auto-activated?
   
7. REPRODUCE IN SCRATCH ORG:
   Create scratch org with similar config
   Import representative data
   Reproduce the exact steps

8. FIX:
   Hotfix branch → validate → Quick Deploy

Your project tools:
  IVPLog__e — application logs (search for transaction ID)
  IVPHTTP_Log__e — HTTP errors
  DIVPBASE__Job_Log__c — async job execution history
```

---

## Revision Notes

```
DEPLOYMENT METHODS
──────────────────
Change Sets: manual, no delete, no version control
SFDX CLI: sf project deploy start, automated, CI/CD
Packages: Unlocked (versioned), Managed (IP protected)

SANDBOX TYPES
─────────────
Developer: 200MB, daily refresh, isolated
Partial Copy: 5GB, 5-day refresh, subset of data
Full Copy: Same as prod, 29-day refresh

VALIDATE vs QUICK DEPLOY
────────────────────────
Validate: compile + run tests, no actual deploy
Quick Deploy: use validated receipt, skip tests (faster)
Valid for: 10 days after successful validation

ROLLBACK OPTIONS
────────────────
1. Re-deploy previous version from Git
2. Config bypass: Custom Setting toggle (triggers off)
3. Permission bypass: remove problematic permission set
4. Hotfix: quick targeted fix deploy

DEBUG LOGS
──────────
Setup > Debug Logs > New > User > Level
Developer Console > Open Raw Log
Filter by: ERROR, EXCEPTION, USER_DEBUG
Flow debugging: Run flow in debug mode

YOUR PROJECT
────────────
DIVPBASE__CSR_Automation_Configuration__c — trigger bypass switch (production safety)
IVPLog__e — in-app logging
DIVPBASE__Job_Log__c — async job tracking
5 environments (demo/dev/dit0/dit1/poc1) with Named Credentials
CSRPurgeVersionSchedulable: Schedulable pattern for maintenance
```
