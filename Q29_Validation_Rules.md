# 🎯 Question 29: What is a Validation Rule?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"A Validation Rule is a declarative check that runs before a record is saved. You write a formula that returns TRUE when the data is INVALID — if it evaluates to true, Salesforce blocks the save and shows the error message. Validation rules are enforced in all contexts: UI, API, Apex DML, Flow. In our pharma project, complex multi-field validation logic lives in Apex `Validator` classes because the rules involve cross-object logic, hierarchy traversal, and conditional logic that formulas can't express — but simpler field validations use standard validation rules."*

---

## 2️⃣ Concept Explanation

### Validation Rule Formula

```
If formula is TRUE → Record CANNOT be saved → Show error
If formula is FALSE → Record saved successfully

Example:
  Formula: AND(ISPICKVAL(Status, 'Closed'), ISBLANK(Resolution__c))
  Error: "Resolution is required when Status is Closed"
```

### Common Formula Functions

```
ISBLANK(field)         → field is null/empty
ISPICKVAL(field, 'val') → picklist has specific value
OR(cond1, cond2)       → at least one true
AND(cond1, cond2)      → both true
NOT(condition)         → inverse
LEN(text)              → text length
REGEX(text, pattern)   → regex match
DATEVALUE(datetime)    → extract date
TODAY()                → current date
NOW()                  → current datetime
PRIORVALUE(field)      → value before current save
ISNEW()                → is insert (not update)
ISCHANGED(field)       → field value changed
```

### Validation Rule vs Apex Validation

| Feature | Validation Rule | Apex (Trigger/Class) |
|---------|----------------|---------------------|
| Complexity | Formula-based | Any logic |
| Cross-object | Limited (parent lookup) | Full SOQL |
| Performance | Fast (formula engine) | Depends on code |
| Bulkification | Automatic | Developer's responsibility |
| Testing | No test needed | Requires test class |
| When to use | Simple field-level rules | Complex multi-object rules |

---

## 3️⃣ Project Implementation

### `CSRValidator`, `CSRPatientValidator`, etc. — Apex Validation

Your project has a **comprehensive Apex validation layer**:

```
Validators (40+):
  CSRValidator.cls
  CSRPatientValidator.cls
  CSRReactionValidator.cls
  CSRProductValidator.cls
  CSRDrugDosageRegimenValidator.cls
  CSREventHospitalizationValidator.cls
  ... (one per object)
```

**Why Apex instead of Validation Rules?**
1. **Cross-object logic** — validate that Patient's age is consistent with drug dosage regimen
2. **Complex conditions** — MedDRA coding required only for certain case types
3. **Dynamic rules** — rules come from Custom Metadata Types (`CSR_Form_Rule__mdt`)
4. **Hierarchy validation** — check parent case's status before allowing child record change

### `BaseValidator` Pattern

```apex
public abstract class BaseValidator {
    // Template method pattern
    public abstract List<ErrorDto> validate(List<SObject> records, Map<Id, SObject> oldMap);
}

public class CSRPatientValidator extends BaseValidator {
    public override List<ErrorDto> validate(List<SObject> records, Map<Id, SObject> oldMap) {
        // Complex cross-field validation
        // Returns list of errors (not exception-based)
    }
}
```

---

## 4️⃣ Validation Rule Examples for Pharma

```
// Field required when case type is "Serious"
AND(ISPICKVAL(DIVPBASE__Seriousness__c, 'Serious'), ISBLANK(DIVPBASE__Hospitalization_Date__c))
Error: "Hospitalization date is required for serious cases"

// Date cannot be in the future
DIVPBASE__Onset_Date__c > TODAY()
Error: "Event onset date cannot be in the future"

// Age must be positive
DIVPBASE__Patient_Age__c < 0
Error: "Patient age cannot be negative"
```

---

## 5️⃣ Revision Notes

```
VALIDATION RULE
───────────────
• Formula returns TRUE → save BLOCKED + error shown
• Returns FALSE → save succeeds
• Enforced: UI, API, Apex DML, Flow, all contexts

COMMON FUNCTIONS
────────────────
ISBLANK, ISPICKVAL, ISCHANGED, ISNEW, PRIORVALUE
AND, OR, NOT, IF
TODAY(), NOW(), DATEVALUE()
LEN(), REGEX()

VALIDATION RULE vs APEX
────────────────────────
Validation Rule: simple field checks, fast, no test class needed
Apex: complex multi-object logic, hierarchy, dynamic rules

YOUR PROJECT
────────────
• 40+ Apex Validator classes (one per object)
• BaseValidator abstract class (Template Method Pattern)
• CSRPatientValidator, CSRReactionValidator, CSRProductValidator...
• Rules from CSR_Form_Rule__mdt (Custom Metadata)
• Errors returned as List<ErrorDto> (not exceptions)
```
