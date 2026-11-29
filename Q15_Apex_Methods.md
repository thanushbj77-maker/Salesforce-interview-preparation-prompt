# 🎯 Question 15: What are the Methods in Apex?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore` (Pharmacovigilance CSR App)

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer (30–45 seconds)
> *"In Apex, methods can be instance methods (called on an object) or static methods (called on the class directly). They have access modifiers: public, private, protected, and global. Methods can be virtual or abstract for inheritance. Special annotations like `@AuraEnabled` expose methods to LWC/Aura, `@future` runs them asynchronously, `@InvocableMethod` lets Flows call them, and `@TestVisible` makes private methods accessible in tests. In our project, `CSRService` has a mix of constructors, instance methods for business operations, and static utility methods."*

### 🔊 Detailed Answer (1–2 minutes)
> *"Apex methods are similar to Java methods. They have a return type, name, parameters, and a body. The key access modifiers are: public (accessible to any class), private (only within the class), protected (accessible in subclasses), and global (accessible across namespace boundaries — required for managed packages).*
>
> *Static methods belong to the class, not to instances. They can't access instance variables and are useful for utility functions. Instance methods can access both instance and static members.*
>
> *Virtual methods can be overridden by subclasses; abstract methods must be overridden. This is how the Trigger Handler pattern works in our project — `TriggerHandler` has virtual methods like `beforeInsert()`, `afterUpdate()` that each handler class overrides.*
>
> *Special annotations transform methods: `@AuraEnabled` makes methods available to LWC, `@future` makes them asynchronous, `@InvocableMethod` enables Flow to call them, `@RemoteAction` for Visualforce, and `@HttpGet`/`@HttpPost` for REST services.*
>
> *In `CSRService`, we have constructors for initialization, instance methods for operations (createCSRAsync, mergeCSRFollowupSync), and static utility methods (parseJSON, commitWork)."*

---

## 2️⃣ Concept Explanation — Basics to Advanced

### 📌 Method Structure

```apex
[access_modifier] [static] [virtual/abstract/override] 
[return_type] methodName([parameters]) {
    // method body
    return value; // if not void
}
```

---

### 📌 Access Modifiers

| Modifier | Accessible From | Use Case |
|---------|----------------|---------|
| `public` | Any class in the same namespace | Standard method |
| `private` | Only within the same class | Helper methods |
| `protected` | Same class + subclasses | Base class utilities |
| `global` | Any class, any namespace | Managed package APIs |

---

### 📌 Method Types

#### 1. Instance Methods
```apex
public class Calculator {
    private Integer value;
    
    public Calculator(Integer initialValue) {
        this.value = initialValue;  // 'this' refers to current instance
    }
    
    public Integer add(Integer n) {
        return this.value + n;  // Can access instance variables
    }
}
// Usage:
Calculator calc = new Calculator(10);
Integer result = calc.add(5);  // result = 15
```

#### 2. Static Methods
```apex
public class MathUtils {
    // Cannot access instance variables
    // Called on class, not instance
    public static Integer multiply(Integer a, Integer b) {
        return a * b;
    }
}
// Usage:
Integer result = MathUtils.multiply(3, 4);  // result = 12
// No 'new MathUtils()' needed
```

#### 3. Virtual Methods (Overridable)
```apex
public virtual class Animal {
    public virtual String speak() {
        return 'Some sound';
    }
}

public class Dog extends Animal {
    public override String speak() {  // 'override' keyword required
        return 'Woof!';
    }
}
```

#### 4. Abstract Methods (Must Override)
```apex
public abstract class Shape {
    public abstract Decimal getArea();  // No body — subclass MUST implement
    
    public String describe() {  // Can have non-abstract methods
        return 'Shape with area: ' + getArea();
    }
}

public class Circle extends Shape {
    private Decimal radius;
    public Circle(Decimal r) { this.radius = r; }
    
    public override Decimal getArea() {  // Must override
        return Math.PI * radius * radius;
    }
}
```

---

### 📌 Special Annotations

| Annotation | Purpose | Key Rule |
|-----------|---------|---------|
| `@AuraEnabled` | LWC/Aura can call this method | Must be `public static` or `global static` |
| `@AuraEnabled(cacheable=true)` | Cached, works with `@wire` | No DML allowed |
| `@future` | Async method | Must be `public static`, no return type, only primitive params |
| `@InvocableMethod` | Called from Flow/Process Builder | Must be `public static` |
| `@TestVisible` | Private method accessible in tests | Use on private methods |
| `@RemoteAction` | Old Visualforce AJAX | Mostly replaced by `@AuraEnabled` |
| `@HttpGet`, `@HttpPost`, etc. | REST endpoint methods | In `@RestResource` class |

---

### 📌 Constructor Methods

```apex
public class CaseService {
    private String transactionId;
    private ApiHeaderDto headerDto;
    
    // No-arg constructor
    public CaseService() {
        this.transactionId = '';
    }
    
    // Parameterized constructor
    public CaseService(String transactionId, ApiHeaderDto headerDto) {
        this.transactionId = transactionId;
        this.headerDto = headerDto;
    }
    
    // Method overloading — same name, different params
    public Result process(String caseId) { ... }
    public Result process(String caseId, Boolean async) { ... }
}
```

---

## 3️⃣ Project Implementation Analysis — `namespace_tivpcore`

### A. `CSRService` Method Catalog

```apex
public with sharing class CSRService extends CSROrchestrationBase {

    // ── ENUMS ──────────────────────────────────────────────
    public enum OperationEnum { CSRCREATE, CSRMERGE, CSRCLONE, ... }
    public enum MergeType { MERGETOORIGINALCASE, MERGETOCLONECASE }

    // ── CONSTRUCTORS ───────────────────────────────────────
    public CSRService(String transactionId, ApiHeaderDto headerDto) { ... }
    public CSRService(String transactionId, ApiHeaderDto headerDto, MergeParseDTO mergeDTO) { ... }

    // ── INSTANCE METHODS ───────────────────────────────────
    public void changeCSROwner(CSRHierarchyResult csrHrResult) { ... }
    public void createCSRAsync(CSRHierarchyResult csrHrResult) { ... }
    public void createCSRMultiStageAsync(CSRHierarchyResult csrHrResult) { ... }
    public CSRResult createCSRVersionSync(CSRHierarchyResult ccw) { ... }
    public void createCSRVersionASync(CSRHierarchyResult ccw) { ... }
    public CSRResult mergeCSRFollowupSync(String intakeCanonicalJSON) { ... }
    public void mergeCSRFollowupAsync(String intakeCanonicalJSON) { ... }

    // ── STATIC METHODS ─────────────────────────────────────
    public static LogicalObject parseJSON(String intakeCanonicalJSON) { ... }
    public static void setMergeDTO(MergeParseDTO mergeDTO) { ... }
    public static UnitOfWork prepareSObjects(LogicalObject logicalObject, OperationEnum operation) { ... }
    public static Map<String, Result> commitWork(UnitOfWork uow) { ... }

    // ── FUTURE METHOD ──────────────────────────────────────
    @future
    public static void performAsyncOperation(String transactionId) { ... }
}
```

### B. `TriggerHandler` — Virtual Methods Pattern

```apex
global virtual with sharing class TriggerHandler {

    // Protected virtual methods — can be overridden by child classes
    @TestVisible
    protected virtual void beforeInsert()  { /* empty default */ }
    protected virtual void beforeUpdate()  { /* empty default */ }
    protected virtual void beforeDelete()  { /* empty default */ }
    protected virtual void afterInsert()   { /* empty default */ }
    protected virtual void afterUpdate()   { /* empty default */ }
    protected virtual void afterDelete()   { /* empty default */ }
    protected virtual void afterUndelete() { /* empty default */ }
}

// Child class overrides only the methods it needs:
public with sharing class CaseTriggerHandler extends TriggerHandler {
    
    protected override void beforeUpdate() {
        // Case-specific before update logic
    }
    
    protected override void afterInsert() {
        // Case-specific after insert logic
    }
    
    // No need to override beforeInsert, beforeDelete etc. if not needed
}
```

**What this demonstrates:**
- **Template Method Pattern** — `TriggerHandler.run()` calls the virtual methods
- **Open/Closed Principle** — open for extension (override), closed for modification
- **Default implementations** — empty methods mean child only overrides what it needs

### C. `@AuraEnabled` Methods

```apex
// From BasePollingManager.cls
@AuraEnabled(cacheable=true)
public static Map<String, Object> getSobjectRecord(Id recordId) {
    // Returns Case or CSR_Local data for polling
    // cacheable=true → works with @wire in LWC
}

// From FormController.cls  
@AuraEnabled(Cacheable=false)  // Note: false allows DML
public static Result saveForm(String formData) {
    // Saves form data — DML inside, so NOT cacheable
}
```

### D. `@InvocableMethod` — Flow-Callable Methods

```apex
// Flow can call this method
@InvocableMethod(label='Assign Task To Self' description='Assigns task to current user')
public static List<Result> assignToSelf(List<Id> taskIds) {
    // ... logic ...
}
```

---

## 4️⃣ Real-Time Business Scenario

### Method Design for Case Version Creation

**Business Requirement:** Create a new version of an existing Case Safety Report.

**Method Design Pattern:**

```apex
public class CSRService {

    // 1. Sync method — called from REST API or synchronous trigger
    public CSRResult createCSRVersionSync(CSRHierarchyResult ccw) {
        // Directly executes all 50+ related object cloning
        // Fine for small cases (< 100 records)
        return performClone(ccw);
    }

    // 2. Async method — called for large cases
    public void createCSRVersionASync(CSRHierarchyResult ccw) {
        // Enqueues Queueable for large hierarchy processing
        System.enqueueJob(new CSRCloneAsync(ccw, transactionId, headerDto));
    }

    // 3. Multi-stage method — for very large cases
    public void cloneCSRMultiStageVersionAsync(CSRHierarchyResult ccw) {
        // Chains multiple Queueables for ultra-large cases
        ccw.multiStage = true;
        System.enqueueJob(new CSRCloneAsync(ccw, transactionId, headerDto));
    }
}
```

**Decision logic:**
- Small case: `createCSRVersionSync`
- Medium case: `createCSRVersionASync` → 1 Queueable
- Large case: `cloneCSRMultiStageVersionAsync` → chained Queueables

---

## 5️⃣ Technical Deep Dive

### Method Overloading in Apex

```apex
// Same method name, different parameters
public class Logger {
    public static void log(String message) {
        log(message, 'INFO');  // Calls overloaded version
    }
    
    public static void log(String message, String level) {
        log(message, level, null);
    }
    
    public static void log(String message, String level, Exception ex) {
        // Full implementation
        System.debug(level + ': ' + message);
        if (ex != null) System.debug(ex.getStackTraceString());
    }
}
```

### Return Types and Void

```apex
// void — returns nothing
public void processCase(Case c) { ... }

// Primitive return
public Boolean isActive(Case c) { return c.Status == 'Open'; }

// Collection return
public List<Case> getActiveCases() { return [SELECT Id FROM Case WHERE Status = 'Open']; }

// Custom object return
public CSRResult createCase(CSRHierarchyResult params) { return new CSRResult(); }

// Map return
public static Map<String, Result> commitWork(UnitOfWork uow) { ... }
```

---

## 6️⃣ Code Example

```apex
public with sharing class CaseMethodsDemo {

    // ═══ STATIC UTILITY METHOD ═══
    public static Boolean isHighPriority(Case c) {
        return c.Priority == 'High' || c.Priority == 'Critical';
    }

    // ═══ INSTANCE METHOD WITH OVERLOADING ═══
    public List<Case> getCases(String status) {
        return getCases(status, 100);  // Default limit
    }

    public List<Case> getCases(String status, Integer limitSize) {
        return [SELECT Id, CaseNumber, Status FROM Case
                WHERE Status = :status LIMIT :limitSize];
    }

    // ═══ VIRTUAL METHOD FOR SUBCLASS OVERRIDE ═══
    public virtual String getStatusLabel(String status) {
        return status;  // Default — subclass can override for custom label
    }

    // ═══ @AuraEnabled — LWC-callable ═══
    @AuraEnabled(cacheable=true)
    public static List<Case> getCasesForLWC(String status) {
        return new CaseMethodsDemo().getCases(status, 50);
    }

    // ═══ @InvocableMethod — Flow-callable ═══
    @InvocableMethod(label='Close Cases' description='Closes a list of cases')
    public static void closeCases(List<Id> caseIds) {
        List<Case> casesToClose = [SELECT Id FROM Case WHERE Id IN :caseIds];
        for (Case c : casesToClose) { c.Status = 'Closed'; }
        update casesToClose;
    }

    // ═══ @TestVisible — test without making public ═══
    @TestVisible
    private static String buildCaseTitle(String prefix, String number) {
        return prefix + '-' + number;
    }
}
```

---

## 7️⃣ Follow-Up Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | **What is the difference between `public` and `global`?** | `public` = same namespace; `global` = any namespace (required for managed packages) |
| 2 | **Can you have constructors in Apex?** | Yes — same name as class, no return type |
| 3 | **Can you overload methods in Apex?** | Yes — same name, different parameter types/counts |
| 4 | **What is `@TestVisible`?** | Makes private method accessible in test classes without making it public |
| 5 | **What is an abstract method?** | A method with no body — subclass MUST override it |
| 6 | **What is a virtual method?** | A method that CAN be overridden by subclass (but doesn't have to be) |
| 7 | **Can a static method access `this`?** | No — `this` refers to instance; static methods have no instance |
| 8 | **What is `@InvocableMethod`?** | Annotation making Apex callable from Flow/Process Builder |
| 9 | **What must `@future` methods have?** | Must be `public static`, void return type, only primitive or primitive collection params |
| 10 | **What is method chaining in Apex?** | Calling methods on the returned object: `service.getCase(id).getPatients().size()` |

---

## 9️⃣ Project-Based Interview Explanation

> *"Our `CSRService` demonstrates all types of Apex methods. It has two constructors — one for standard use and one that also accepts a `MergeParseDTO` for merge operations. It has instance methods like `createCSRVersionSync` and `mergeCSRFollowupSync` that perform operations on the class state. It has static utility methods like `parseJSON`, `prepareSObjects`, and `commitWork` that are reusable across different entry points.*
>
> *The virtual method pattern in `TriggerHandler` is particularly elegant — `beforeInsert()`, `afterUpdate()` etc. are protected virtual methods with empty bodies. Each handler class overrides only the methods it needs. This means `CaseTriggerHandler` doesn't need to implement `beforeDelete()` if the Case object doesn't need before-delete logic.*
>
> *We also use `@TestVisible` extensively to make private helper methods testable without exposing them publicly — this is good for maintaining proper encapsulation while still having comprehensive test coverage."*

---

## 📝 10. Revision Notes

```
╔══════════════════════════════════════════════════════════╗
║           APEX METHODS — REVISION NOTES                  ║
╚══════════════════════════════════════════════════════════╝

METHOD TYPES
─────────────
instance method  → called on object (new MyClass().myMethod())
static method    → called on class (MyClass.myMethod())
constructor      → no return type, same name as class
virtual          → can be overridden (override keyword)
abstract         → must be overridden (no body)

ACCESS MODIFIERS
────────────────
public    → same namespace
private   → same class only
protected → same class + subclasses
global    → any namespace (managed package APIs)

SPECIAL ANNOTATIONS
────────────────────
@AuraEnabled(cacheable=true) → @wire in LWC, no DML
@AuraEnabled(cacheable=false) → imperative, allows DML
@future                      → async, static, void, primitive params only
@InvocableMethod             → Flow/Process Builder callable
@TestVisible                 → private method in tests
@HttpGet/@HttpPost etc.      → REST endpoint

OVERLOADING
───────────
Same name + different parameters = valid
Same name + same parameters = compile error

YOUR PROJECT (namespace_tivpcore)
──────────────────────────────────
• CSRService: 2 constructors, 15+ instance methods, 4 static
• TriggerHandler: 7 protected virtual methods (Template Method Pattern)
• BasePollingManager: @AuraEnabled(cacheable=true) for @wire binding
• FormController: @AuraEnabled(cacheable=false) for DML saves
• MedicalReviewExportPdfFuture: @future static void generate(...)
```

---

*📌 Next: [Q16 — What is the difference between @AuraEnabled(cacheable=true) and non-cacheable?](./Q16_AuraEnabled_Cacheable.md)*
