# 🎯 Question 36: What is Salesforce DX (SFDX)?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"Salesforce DX (SFDX) is Salesforce's modern developer experience platform. It includes: the Salesforce CLI (`sf` command), source-driven development where metadata lives in a Git repository instead of only in the org, Scratch Orgs for disposable dev environments, Dev Hub for managing scratch orgs, and 2nd Generation Packages (2GP) for modular package development. In our project, we use SFDX with the `force-app` source format — all metadata including Apex, LWC, objects, and permissions are version-controlled in Git, and the CI/CD pipeline uses `sf project deploy` to deploy changes."*

---

## 2️⃣ Core SFDX Concepts

### Project Structure

```
namespace_tivpcore/
├── sfdx-project.json              ← Project config (api version, packages)
├── .forceignore                   ← Files to exclude from push/pull
├── force-app/
│   └── main/
│       └── default/
│           ├── classes/           ← Apex classes
│           ├── triggers/          ← Apex triggers
│           ├── lwc/               ← Lightning Web Components
│           ├── aura/              ← Aura Components
│           ├── objects/           ← Custom Objects + Fields
│           ├── customMetadata/    ← CMT records
│           ├── permissionsets/    ← Permission Sets
│           ├── profiles/          ← Profiles
│           ├── flexipages/        ← Lightning Pages
│           └── namedCredentials/  ← Named Credentials
```

### Key SFDX Commands

```bash
# Auth
sf org login web --alias myDevOrg
sf org logout --alias myDevOrg

# Source Deploy/Retrieve
sf project deploy start                    # Deploy all source
sf project deploy start --source-dir force-app/main/default/classes/MyClass.cls
sf project retrieve start                  # Pull from org
sf project retrieve start --source-dir force-app

# Testing
sf apex run test --test-level RunAllTestsInOrg --code-coverage

# Org info
sf org display
sf org list

# Apex Execute
sf apex run --file scripts/apex/setup.apex

# SOQL
sf data query --query "SELECT Id FROM Case LIMIT 5"

# Scratch Orgs
sf org create scratch --definition-file config/project-scratch-def.json --alias myScratch
sf org delete scratch --alias myScratch
```

---

## 3️⃣ Project Configuration

### Your `sfdx-project.json`

```json
{
  "packageDirectories": [
    {
      "path": "force-app",
      "default": true,
      "package": "namespace_tivpcore",
      "versionName": "...",
      "versionNumber": "..."
    }
  ],
  "namespace": "",
  "sourceApiVersion": "57.0"
}
```

### Source Format vs Metadata API Format

| Feature | Source Format (SFDX) | Metadata API Format |
|---------|---------------------|---------------------|
| Object fields | Separate files per field | One big XML file |
| Profiles | Broken into smaller files | One huge XML |
| Git-friendly | ✅ Yes | Limited |
| CI/CD | ✅ Excellent | Limited |
| Package.xml | Not needed | Required |

---

## 4️⃣ CI/CD with SFDX

```
Developer → Git commit → PR → CI pipeline
                                 ↓
                        sf project deploy start
                             --test-level RunLocalTests
                             --target-org staging
                                 ↓
                        Tests pass? → Deploy to Production
```

---

## 5️⃣ Revision Notes

```
SALESFORCE DX (SFDX)
──────────────────────
Core components:
• sf CLI (Salesforce CLI, was sfdx)
• Source-driven development (Git = source of truth)
• Scratch Orgs (temporary dev/test environments)
• Dev Hub (control org for scratch org management)
• 2GP (2nd Gen Packaging, CI/CD-friendly)

KEY COMMANDS
─────────────
sf org login web              — authenticate
sf project deploy start       — deploy to org
sf project retrieve start     — pull from org
sf apex run test              — run tests
sf data query                 — SOQL from CLI

SOURCE FORMAT
──────────────
• force-app/main/default/ — standard directory
• Each metadata type in its own subfolder
• Files end in -meta.xml
• Object fields: separate .field-meta.xml files

YOUR PROJECT
────────────
• force-app/main/default/ — 300+ Apex classes, 10+ LWC, 20+ triggers
• .sf/orgs/ — org metadata catalog
• All metadata version-controlled in Git
• Multiple environments via Named Credentials
```
