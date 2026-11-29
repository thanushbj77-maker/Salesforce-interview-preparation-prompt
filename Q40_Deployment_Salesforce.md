# 🎯 Question 40: How Do You Handle Deployment in Salesforce?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"Salesforce deployment moves metadata between orgs using Change Sets, SFDX CLI, or Metadata API tools like ANT. Modern best practice is SFDX-based CI/CD: developers work in scratch orgs or sandboxes, commit to Git, and CI/CD pipelines (GitHub Actions, Azure DevOps, Jenkins) run tests and deploy to staging, then production. In our project, we use SFDX with the `force-app` source format. Deployment order matters — dependent components must be deployed before dependents, and test classes must pass. The critical thing for managed packages is understanding what can and cannot be changed post-release."*

---

## 2️⃣ Deployment Methods

| Method | Type | Use Case |
|--------|------|---------|
| **Change Sets** | UI-based | Simple migrations, non-technical users |
| **SFDX CLI** | Command-line | CI/CD, developers, automation |
| **Metadata API** | Low-level API | Custom tooling |
| **ANT Migration Tool** | XML-based | Legacy, being deprecated |

### Change Sets

```
Outbound Change Set (source org) → Upload → Inbound Change Set (target org) → Deploy

Steps:
1. Create Outbound Change Set in source org
2. Add components
3. Upload
4. In target org: Inbound Change Sets → Validate → Deploy

Limitations:
❌ No delete (can't delete components via change set)
❌ No version control integration
❌ Manual process
```

### SFDX Deployment

```bash
# Deploy specific directory
sf project deploy start \
  --source-dir force-app/main/default/classes \
  --target-org staging

# Deploy and run tests
sf project deploy start \
  --source-dir force-app \
  --test-level RunLocalTests \
  --target-org production

# Validate without deploying (dry run)
sf project deploy validate \
  --source-dir force-app \
  --test-level RunLocalTests \
  --target-org production

# Check deployment status
sf project deploy report --job-id <deploymentId>
```

### Test Levels

| Level | Tests Run |
|-------|-----------|
| `NoTestRun` | None (sandbox only) |
| `RunSpecifiedTests` | Only specified tests |
| `RunLocalTests` | All tests in the org (not managed package) |
| `RunAllTestsInOrg` | Every test including managed packages |

---

## 3️⃣ Project Deployment Strategy

### Environment Strategy

```
Developer Sandbox → Dev Integration Sandbox → SIT Sandbox → UAT Sandbox → Production
        ↓                    ↓                    ↓              ↓               ↓
    Local dev            sf deploy          Regression       User testing    Production
   scratch org                              testing          sign-off        release
```

### Your Named Credentials Follow This

```
Mulesoft_credentials_demo1 — Demo
Mulesoft_credentials_dev1  — Dev
Mulesoft_credentials_dit0  — DIT0 (Integration Test)
Mulesoft_credentials_dit1  — DIT1 (Integration Test)
Mulesoft_credentials_poc1  — POC
```

### Deployment Considerations

**Order matters:**
```
1. Custom Objects + Fields
2. Custom Metadata Types (structure)
3. Custom Settings (structure)
4. Permission Sets
5. Apex Classes (non-trigger)
6. Apex Triggers
7. Lightning Web Components
8. Aura Components
9. Flexipages
10. Custom Metadata Records
```

**Destructive Changes:**
```bash
# To delete components, need destructiveChanges.xml
sf project deploy start --pre-destructive-changes destructiveChanges.xml
```

---

## 4️⃣ CI/CD Pipeline

```yaml
# Example GitHub Actions workflow
name: Salesforce CI/CD
on:
  push:
    branches: [main]
    
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Install Salesforce CLI
        run: npm install -g @salesforce/cli
        
      - name: Authenticate to Org
        run: |
          echo ${{ secrets.SF_AUTH_URL }} | sf org login sfdx-url \
            --sfdx-url-stdin --alias targetOrg
            
      - name: Deploy and Test
        run: |
          sf project deploy start \
            --source-dir force-app \
            --test-level RunLocalTests \
            --target-org targetOrg
```

---

## 5️⃣ Revision Notes

```
SALESFORCE DEPLOYMENT
──────────────────────
3 methods: Change Sets (UI), SFDX CLI, Metadata API

SFDX COMMANDS
─────────────
sf project deploy start — deploy
sf project deploy validate — dry run (no actual deploy)
sf project deploy report — check status

TEST LEVELS
───────────
NoTestRun — dev/sandbox only
RunLocalTests — required for Production
RunAllTestsInOrg — comprehensive

DEPLOYMENT BEST PRACTICES
──────────────────────────
1. Always validate before deploy to Production
2. Deploy in correct order (parent before child)
3. Run all tests — 75% coverage required for Production
4. Backup Production before deploying
5. Use feature branches in Git
6. Deploy to staging first, test, then Production

YOUR PROJECT
────────────
• SFDX source format (force-app/main/default/)
• .forceignore — exclude deployment-time artifacts
• sfdx-project.json — package config
• 5 environments (demo/dev/dit0/dit1/poc1) with Named Credentials
• CustomMetadata records deployed as metadata files
• All 300+ classes, 20+ triggers version-controlled in Git
```
