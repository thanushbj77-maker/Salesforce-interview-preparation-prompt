# 🎯 Question 4: What are the Different Salesforce Editions?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"Salesforce has several editions — Essentials, Professional, Enterprise, and Unlimited — each offering progressively more features and customization capabilities. For development purposes, the most important editions are Enterprise and Unlimited, because they support Apex code, custom triggers, process automation, and API access. Developer Edition is a free special edition used for development and testing. In my experience, enterprise-grade projects like ours always use Enterprise or Unlimited, because we need full Apex, unlimited custom objects, managed packages, and advanced security features."*

### 🔊 Detailed Answer (1–2 minutes)
> *"Salesforce editions are different tiers of the Salesforce platform, each with different feature sets and pricing.*
>
> *Essentials is the entry-level edition — good for small businesses, but no Apex, no custom development. Professional adds more features but still has limited API access and no Apex triggers. Enterprise edition is where real customization begins — full Apex, Triggers, Flows, unlimited API calls, and managed packages. Unlimited takes that further with more storage, more sandboxes, and 24/7 support. Developer Edition is a free sandbox-like org for development and learning.*
>
> *There's also a Performance edition which is older and being phased out, and Einstein 1 editions which bundle AI features.*
>
> *For our project, we work in an org that's Enterprise or Unlimited — because we have over 1,200 Apex classes, 100+ triggers, Platform Events, complex sharing, and multiple managed package installations. None of that would be possible in Professional or below."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📋 Salesforce Editions Comparison

| Feature | Essentials | Professional | Enterprise | Unlimited | Developer |
|---------|-----------|-------------|-----------|-----------|-----------|
| **Price (approx/user/mo)** | $25 | $80 | $165 | $330 | Free |
| **Custom Objects** | 10 | 50 | Unlimited | Unlimited | Unlimited |
| **Apex / Triggers** | ❌ | ❌ | ✅ | ✅ | ✅ |
| **API Access** | ❌ | Limited | Unlimited | Unlimited | Limited |
| **Flows** | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Process Builder** | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Validation Rules** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Managed Packages** | ❌ | ❌ | ✅ | ✅ | ✅ |
| **Platform Events** | ❌ | ❌ | ✅ | ✅ | ✅ |
| **Sharing Rules** | ❌ | ❌ | ✅ | ✅ | ✅ |
| **Full Sandbox** | ❌ | ❌ | 1 | 1 | ❌ |
| **Partial Sandbox** | ❌ | ❌ | 1 | Unlimited | ❌ |
| **Developer Sandbox** | ❌ | ❌ | Unlimited | Unlimited | ❌ |
| **24/7 Support** | ❌ | ❌ | ❌ | ✅ | ❌ |

---

### 📌 Edition Details

#### 1. Essentials
- **Target:** Small businesses (1–10 users)
- **Key limitation:** No Apex, no triggers, no APIs
- **Use when:** You only need basic CRM (Contacts, Accounts, Opportunities)

#### 2. Professional
- **Target:** Small-to-mid businesses
- **Key limitation:** Limited API calls, no Apex, no triggers
- **Use when:** Need automation but no custom development

#### 3. Enterprise ⭐ (Most Common for Enterprise Apps)
- **Target:** Large companies with complex needs
- **Key features:** Full Apex, unlimited triggers, unlimited API, managed packages, full sandboxes
- **Use when:** Building enterprise applications, complex integrations

#### 4. Unlimited
- **Target:** Companies needing maximum capacity
- **Additional over Enterprise:** More storage, 24/7 support, unlimited partial sandboxes, Premier Success Plan
- **Use when:** Mission-critical applications with heavy data volumes

#### 5. Developer Edition (Free)
- **Target:** Developers and learners
- **Key limitation:** 5MB data storage, 20MB file storage, limited users
- **Use when:** Development, learning, testing managed packages
- **URL:** `developer.salesforce.com/signup`

#### 6. Einstein 1 (Newest)
- **Includes:** Enterprise features + Einstein AI + Data Cloud + Tableau
- **Sales Edition / Service Edition:** Bundles of relevant features

---

### 🔧 Sandbox Types (Part of Edition Features)

| Sandbox Type | Copies Metadata? | Copies Data? | Refresh Interval | Available In |
|-------------|-----------------|-------------|-----------------|-------------|
| **Developer** | ✅ | ❌ | 1 day | Enterprise+ |
| **Developer Pro** | ✅ | ❌ (1GB) | 1 day | Enterprise+ |
| **Partial Copy** | ✅ | ✅ (sample) | 5 days | Enterprise+ |
| **Full** | ✅ | ✅ (all) | 29 days | Enterprise+ |

> 💡 **Developer sandboxes** are free and unlimited in Enterprise/Unlimited — this is what your team uses daily for development.

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. What Edition Does Your Project Use?

Your project strongly indicates **Enterprise or Unlimited Edition** based on:

| Evidence | Enterprise/Unlimited Feature |
|---------|------------------------------|
| 1,230+ Apex Classes | Requires Enterprise+ (Apex not available below) |
| 100+ Triggers | Requires Enterprise+ |
| 26+ Permission Sets | Available in Enterprise+ |
| Managed Package (`DIVPBASE`) | Requires Enterprise+ to install/create |
| Platform Events | Requires Enterprise+ |
| Apex Sharing (`ApexSharingBase`) | Requires Enterprise+ |
| Box integration via Named Credentials | Requires Enterprise+ |
| Complex Sharing Rules | Requires Enterprise+ |

### B. Managed Package = Enterprise-Only Feature

Your project is delivered as a **managed package** (`DIVPBASE` namespace). Managed packages:
- Can only be created and installed in **Enterprise Edition or higher**
- Allow you to distribute your Salesforce application to multiple customer orgs
- Provide IP protection — customers can't see your Apex source code
- Support versioned upgrades

This is a significant architectural decision — your project is a **product** sold to pharmaceutical companies, not just a custom org configuration.

### C. Developer Org Usage

Your development team likely uses:
- **Developer sandboxes** for individual development
- **Partial Copy sandboxes** for integration testing
- **Full sandbox** for UAT/staging before production release

---

## 4️⃣ Real-Time Business Scenario

### Choosing the Right Edition for a Pharma Safety App

**Scenario:** A pharmaceutical company wants to implement the CSR (Case Safety Report) pharmacovigilance application.

**Analysis:**
- Needs: Custom objects for Patient, Reaction, Product, Reporter
- Needs: Apex for complex business rules
- Needs: REST integrations with MedDRA and WHO Drug
- Needs: Managed package installation
- Needs: Platform Events for async processing
- Needs: Apex Sharing for business-unit data isolation

**Decision: Enterprise or Unlimited Edition**
- Professional doesn't have Apex or Unlimited API → ruled out
- Enterprise supports all required features
- Unlimited is chosen if: heavy data volumes, 24/7 support needed, more sandboxes needed

---

## 5️⃣ Technical Deep Dive

### Governor Limits Vary by Async Context (not by edition)

```
Synchronous Transaction:
  - SOQL: 100 queries
  - DML: 150 statements
  - CPU: 10,000 ms

Asynchronous Transaction (Batch, Queueable, Future):
  - SOQL: 200 queries
  - DML: 150 statements
  - CPU: 60,000 ms
```

> Governor limits are the same across editions — they are per-transaction, not per-edition.

### API Limits (Edition-dependent)

| Edition | Daily API Calls |
|---------|----------------|
| Essentials | No API |
| Professional | 1,000/user/day |
| Enterprise | 1,000/user/day (minimum 1M) |
| Unlimited | 1,000/user/day (higher minimum) |

---

## 6️⃣ Code Example — Detecting Edition Features at Runtime

```apex
// You can check org limits programmatically
public class OrgInfoService {
    
    public static Map<String, Integer> getOrgLimits() {
        Map<String, Integer> limits = new Map<String, Integer>();
        
        // Check governor limit usage
        limits.put('SOQL_Used', Limits.getQueries());
        limits.put('SOQL_Max', Limits.getLimitQueries());
        limits.put('DML_Used', Limits.getDmlStatements());
        limits.put('DML_Max', Limits.getLimitDmlStatements());
        limits.put('CPU_Used', Limits.getCpuTime());
        limits.put('CPU_Max', Limits.getLimitCpuTime());
        
        return limits;
    }
    
    @AuraEnabled(cacheable=true)
    public static String getOrgEditionInfo() {
        // Organization object contains edition info
        List<Organization> orgList = [SELECT OrganizationType, IsSandbox, Name 
                                       FROM Organization LIMIT 1];
        if (!orgList.isEmpty()) {
            return orgList[0].OrganizationType + ' | Sandbox: ' + orgList[0].IsSandbox;
        }
        return 'Unknown';
    }
}
```

**What `OrganizationType` returns:**
- `"Enterprise Edition"`
- `"Unlimited Edition"`
- `"Developer Edition"`
- `"Professional Edition"`

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **Which edition supports Apex?** | Enterprise, Unlimited, and Developer editions |
| 2 | **Is Developer Edition the same as a sandbox?** | No — Developer Edition is a free standalone org; sandboxes are copies of your production org |
| 3 | **What is the cheapest edition that supports Apex?** | Enterprise Edition |
| 4 | **What is a managed package?** | A packaged Salesforce app with a namespace, available on AppExchange, can be installed in Enterprise+ |
| 5 | **Can you install managed packages in Professional?** | No — only Enterprise and above |
| 6 | **What are the sandbox types?** | Developer, Developer Pro, Partial Copy, Full |
| 7 | **What is a Full Sandbox?** | An exact copy of your production org — metadata + data |
| 8 | **How often can you refresh a Full Sandbox?** | Once every 29 days |
| 9 | **What is Trailhead Playground?** | A free special org for Trailhead learning — similar to Developer Edition |
| 10 | **What is a scratch org?** | A temporary, source-driven org used in Salesforce DX for development |

---

## 8️⃣ Tricky Questions & Common Mistakes

### ❌ Mistake: "Developer Edition = Sandbox"
> Developer Edition is a **free standalone org** — it doesn't copy your production data/metadata. A sandbox is a **copy of your specific production org**.

### ❌ Mistake: "All editions have API access"
> Professional Edition has very limited API access. Essentials has NO API access. For integration-heavy projects, you need Enterprise or Unlimited.

### ❌ Tricky: "What edition supports Platform Events?"
> Platform Events require **Enterprise Edition or higher**. This is an important point for async architecture discussions.

### ❌ Tricky: "Can you upgrade from Professional to Enterprise?"
> Yes — but it's costly and requires Salesforce account management. It's NOT as simple as upgrading software. Data migration and configuration reviews are required.

---

## 9️⃣ Project-Based Interview Explanation

> *"Our project is built on Enterprise or Unlimited Edition. I know this because we use full Apex development with 1,200+ classes, 100+ triggers, Platform Events, managed package installation, Apex Sharing, and Named Credentials — none of which are available below Enterprise Edition.*
>
> *We also use multiple sandbox types: Developer sandboxes for each developer's daily work, and Partial Copy or Full sandboxes for integration testing. When releasing a new version of the managed package, we validate it in a Full sandbox before pushing to production.*
>
> *The fact that our application is a managed package (`DIVPBASE`) means it's designed to be installed in multiple pharmaceutical company orgs — each of which also needs Enterprise or Unlimited Edition to support all our features."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════╗
║       SALESFORCE EDITIONS — REVISION NOTES           ║
╚══════════════════════════════════════════════════════╝

EDITIONS (bottom to top)
─────────────────────────
Essentials   → Basic CRM, no Apex, no API
Professional → More features, limited API, no Apex
Enterprise   → Full Apex, Triggers, API, Managed Packages ⭐
Unlimited    → Enterprise + more storage, sandboxes, 24/7 support
Developer    → Free, like Unlimited but tiny limits (for dev/learning)
Einstein 1   → Enterprise + AI + Data Cloud + Tableau

KEY ENTERPRISE FEATURES (most important for devs)
──────────────────────────────────────────────────
✅ Apex Classes and Triggers
✅ Unlimited Custom Objects
✅ Unlimited API calls
✅ Managed Package installation
✅ Platform Events
✅ Apex Sharing
✅ Named Credentials
✅ Full/Partial/Developer Sandboxes
✅ Permission Sets + Sharing Rules

SANDBOX TYPES
─────────────
Developer     = Metadata only, refresh daily, free in Enterprise+
Developer Pro = Metadata + 1GB data, refresh daily
Partial Copy  = Metadata + sample data, refresh 5 days
Full          = Everything copied, refresh 29 days

SCRATCH ORGS (Salesforce DX)
─────────────────────────────
• Temporary source-driven orgs (1–30 days)
• Created from definition files
• Used in CI/CD pipelines
• Not tied to production org

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• Edition: Enterprise or Unlimited (inferred from features used)
• Managed Package: DIVPBASE namespace
• Key features: Apex, Triggers, Platform Events, Apex Sharing
• Org type check: Organization.OrganizationType
```

---

## ✅ 11. Final Checklist

### 🔟 Top 10 Points
1. 4 main editions: Essentials, Professional, Enterprise, Unlimited
2. Apex requires Enterprise or higher — no exceptions
3. Developer Edition = free standalone dev org (not a sandbox copy)
4. Managed packages require Enterprise or higher to install
5. Sandboxes are copies of your production org — 4 types
6. Full sandbox = all data copied, refresh every 29 days
7. Developer sandbox = metadata only, refresh daily
8. Scratch orgs = temporary DX orgs, not sandbox copies
9. Platform Events require Enterprise or higher
10. Governor limits are the same in all editions (per transaction)

### ❓ 5 Most Likely Questions
1. *"Which editions support Apex development?"*
2. *"What is the difference between a sandbox and a Developer Edition?"*
3. *"What are the different sandbox types?"*
4. *"What is a scratch org?"*
5. *"Which edition would you recommend for a large enterprise project?"*

---

*📌 Next: [Q5 — What is a Profile, and how is it different from a Permission Set?](./Q5_Profile_vs_Permission_Set.md)*
