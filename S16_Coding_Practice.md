# 📘 Section 16: Coding and Whiteboard Practice

> **Experience Level:** 4.4–5 Years | Complete code solutions with explanation

---

## Exercise 1: Bulkified Trigger — Copy Account Field to Related Contacts

```apex
// Q: Write a bulkified trigger that copies a selected Account field to related Contacts

trigger AccountTrigger on Account (after update) {
    new AccountTriggerHandler().run();
}

// Handler:
public class AccountTriggerHandler extends TriggerHandler {
    
    protected override void afterUpdate() {
        // Step 1: Collect IDs of accounts where Phone changed
        Set<Id> changedAccountIds = new Set<Id>();
        for (Account acc : (List<Account>) Trigger.new) {
            Account old = (Account) Trigger.oldMap.get(acc.Id);
            if (acc.Phone != old.Phone) {  // Only process when Phone changed
                changedAccountIds.add(acc.Id);
            }
        }
        
        if (changedAccountIds.isEmpty()) return;  // Early exit — no work needed
        
        // Step 2: ONE SOQL for all contacts across all changed accounts
        List<Contact> toUpdate = new List<Contact>();
        for (Contact ct : [
            SELECT Id, AccountId, Phone
            FROM Contact
            WHERE AccountId IN :changedAccountIds
            WITH USER_MODE  // Enforce FLS + sharing
        ]) {
            Account parentAcc = (Account) Trigger.newMap.get(ct.AccountId);
            if (parentAcc != null && ct.Phone != parentAcc.Phone) {
                ct.Phone = parentAcc.Phone;
                toUpdate.add(ct);
            }
        }
        
        // Step 3: ONE DML for all updates
        if (!toUpdate.isEmpty()) {
            List<Database.SaveResult> results = Database.update(toUpdate, false);
            for (Database.SaveResult r : results) {
                if (!r.isSuccess()) {
                    System.debug('Contact update failed: ' + r.getErrors()[0].getMessage());
                }
            }
        }
    }
}

// TEST:
@isTest
static void testPhoneCopiedToContacts() {
    Account acc = new Account(Name = 'Test', Phone = '1111111111');
    insert acc;
    insert new List<Contact>{
        new Contact(LastName = 'C1', AccountId = acc.Id),
        new Contact(LastName = 'C2', AccountId = acc.Id)
    };
    
    Test.startTest();
    acc.Phone = '9999999999';
    update acc;
    Test.stopTest();
    
    List<Contact> updated = [SELECT Phone FROM Contact WHERE AccountId = :acc.Id];
    for (Contact ct : updated) {
        System.assertEquals('9999999999', ct.Phone, 'Phone should match account');
    }
}
```

---

## Exercise 2: Group Contacts by AccountId Using Map

```apex
// Q: Write an Apex method that groups Contacts by AccountId using a Map

public static Map<Id, List<Contact>> groupContactsByAccount(List<Contact> contacts) {
    Map<Id, List<Contact>> result = new Map<Id, List<Contact>>();
    
    for (Contact ct : contacts) {
        if (ct.AccountId == null) continue;  // Skip orphan contacts
        
        if (!result.containsKey(ct.AccountId)) {
            result.put(ct.AccountId, new List<Contact>());
        }
        result.get(ct.AccountId).add(ct);
    }
    return result;
}

// USAGE:
List<Contact> allContacts = [SELECT Id, AccountId, FirstName, LastName 
                              FROM Contact WHERE AccountId IN :accountIds];
Map<Id, List<Contact>> byAccount = groupContactsByAccount(allContacts);

for (Id accountId : byAccount.keySet()) {
    List<Contact> accountContacts = byAccount.get(accountId);
    System.debug('Account ' + accountId + ' has ' + accountContacts.size() + ' contacts');
}
```

---

## Exercise 3: Remove Duplicates from List Preserving Order

```apex
// Q: Write a method that removes duplicate strings from a List while preserving order

public static List<String> removeDuplicatesPreserveOrder(List<String> input) {
    if (input == null || input.isEmpty()) return new List<String>();
    
    List<String> result = new List<String>();
    Set<String> seen = new Set<String>();  // For O(1) duplicate lookup
    
    for (String item : input) {
        if (!seen.contains(item)) {
            result.add(item);     // Add to result
            seen.add(item);       // Mark as seen
        }
        // If already seen: skip (preserving order of first occurrence)
    }
    return result;
}

// TEST:
List<String> input = new List<String>{'apple', 'banana', 'apple', 'cherry', 'banana'};
List<String> output = removeDuplicatesPreserveOrder(input);
// Expected: ['apple', 'banana', 'cherry']
System.assertEquals(new List<String>{'apple', 'banana', 'cherry'}, output);
```

---

## Exercise 4: SOQL — Accounts with Contacts + Accounts with No Contacts

```apex
// Q4a: Accounts WITH their Contacts (parent-to-child subquery)
List<Account> accountsWithContacts = [
    SELECT Id, Name,
           (SELECT Id, FirstName, LastName, Email 
            FROM Contacts 
            ORDER BY LastName)
    FROM Account
    WHERE Industry = 'Pharma'
    ORDER BY Name
    LIMIT 200
];

// Q4b: Accounts with NO Contacts (anti-join)
List<Account> accountsWithNoContacts = [
    SELECT Id, Name
    FROM Account
    WHERE Id NOT IN (
        SELECT AccountId 
        FROM Contact 
        WHERE AccountId != null
    )
    ORDER BY Name
];

// Using Apex to separate them:
Map<Id, Account> withContacts = new Map<Id, Account>();
Map<Id, Account> withoutContacts = new Map<Id, Account>();

for (Account acc : accountsWithContacts) {
    if (acc.Contacts != null && !acc.Contacts.isEmpty()) {
        withContacts.put(acc.Id, acc);
    } else {
        withoutContacts.put(acc.Id, acc);
    }
}
```

---

## Exercise 5: Aggregate SOQL — Count Open Opportunities by Account

```apex
// Q: Write an aggregate SOQL to count open Opportunities by Account

// Method 1: Pure SOQL
List<AggregateResult> results = [
    SELECT AccountId, Account.Name accName, COUNT(Id) openCount
    FROM Opportunity
    WHERE IsClosed = false
    GROUP BY AccountId, Account.Name
    ORDER BY COUNT(Id) DESC
    LIMIT 100
];

for (AggregateResult ar : results) {
    Id accountId = (Id) ar.get('AccountId');
    String accName = (String) ar.get('accName');
    Integer count = (Integer) ar.get('openCount');
    System.debug(accName + ': ' + count + ' open opportunities');
}

// Method 2: Return Map for use in business logic
public static Map<Id, Integer> getOpenOpportunityCountByAccount(Set<Id> accountIds) {
    Map<Id, Integer> countMap = new Map<Id, Integer>();
    
    for (AggregateResult ar : [
        SELECT AccountId, COUNT(Id) cnt
        FROM Opportunity
        WHERE AccountId IN :accountIds AND IsClosed = false
        GROUP BY AccountId
    ]) {
        countMap.put((Id) ar.get('AccountId'), (Integer) ar.get('cnt'));
    }
    return countMap;
}
```

---

## Exercise 6: Partial-Success DML — Return Record-Level Errors

```apex
// Q: Write an Apex service that performs partial-success DML and returns record-level errors

public class BulkDmlService {
    
    public class DmlResult {
        public List<Id> successIds = new List<Id>();
        public List<DmlError> errors = new List<DmlError>();
        public Boolean hasErrors() { return !errors.isEmpty(); }
        public Integer totalProcessed() { return successIds.size() + errors.size(); }
    }
    
    public class DmlError {
        public Id recordId;
        public String errorMessage;
        public List<String> affectedFields;
        public String statusCode;
        
        public DmlError(Id id, Database.Error err) {
            this.recordId = id;
            this.errorMessage = err.getMessage();
            this.affectedFields = err.getFields();
            this.statusCode = err.getStatusCode().name();
        }
    }
    
    public static DmlResult insertRecords(List<SObject> records) {
        DmlResult result = new DmlResult();
        
        List<Database.SaveResult> saveResults = Database.insert(records, false);
        
        for (Integer i = 0; i < saveResults.size(); i++) {
            if (saveResults[i].isSuccess()) {
                result.successIds.add(saveResults[i].getId());
            } else {
                // Collect ALL errors (a record can have multiple)
                for (Database.Error err : saveResults[i].getErrors()) {
                    result.errors.add(new DmlError(
                        records[i].Id,  // null for new records — use index
                        err
                    ));
                }
            }
        }
        return result;
    }
}

// USAGE:
BulkDmlService.DmlResult result = BulkDmlService.insertRecords(caseList);
if (result.hasErrors()) {
    for (BulkDmlService.DmlError err : result.errors) {
        System.debug('Failed: ' + err.errorMessage + ' on ' + err.affectedFields);
    }
}
```

---

## Exercise 7: Queueable with Named Credential Callout

```apex
// Q: Write a Queueable class that performs a callout using a Named Credential

public class CaseNotificationQueueable implements Queueable, Database.AllowsCallouts {
    
    private Set<Id> caseIds;
    private String environment;
    
    public CaseNotificationQueueable(Set<Id> caseIds, String environment) {
        this.caseIds = caseIds;
        this.environment = environment;
    }
    
    public void execute(QueueableContext context) {
        // Query cases inside execute (not before enqueueing)
        List<Case> cases = [SELECT Id, Subject, Status, External_Id__c 
                            FROM Case WHERE Id IN :caseIds];
        
        for (Case c : cases) {
            try {
                sendNotification(c);
            } catch (CalloutException e) {
                // Log failure, don't rethrow (allow other cases to process)
                EventBus.publish(new IVPLog__e(
                    Message__c = 'Callout failed for case ' + c.Id + ': ' + e.getMessage()
                ));
            }
        }
    }
    
    private void sendNotification(Case c) {
        // Named Credential: callout:Mulesoft_credentials_dev1
        HttpRequest req = new HttpRequest();
        req.setEndpoint('callout:Mulesoft_credentials_' + environment + '/api/v1/case-notify');
        req.setMethod('POST');
        req.setHeader('Content-Type', 'application/json');
        req.setHeader('X-Case-Id', c.Id);
        req.setBody(JSON.serialize(new Map<String, String>{
            'caseId' => c.Id,
            'externalId' => c.External_Id__c,
            'status' => c.Status
        }));
        req.setTimeout(30000);  // 30 seconds
        
        HttpResponse res = new Http().send(req);
        
        if (res.getStatusCode() != 200) {
            throw new CalloutException(
                'Unexpected status: ' + res.getStatusCode() + ' - ' + res.getBody()
            );
        }
    }
}

// ENQUEUE FROM TRIGGER:
// System.enqueueJob(new CaseNotificationQueueable(Trigger.newMap.keySet(), 'dev1'));
```

---

## Exercise 8: Batch Apex with start, execute, finish

```apex
// Q: Write a Batch Apex class with proper start, execute, finish methods

public class ContactActivationBatch implements Database.Batchable<SObject>, Database.Stateful {
    
    private Integer processed = 0;
    private Integer failed = 0;
    private List<String> failureMessages = new List<String>();
    private Date activationDate;
    
    public ContactActivationBatch(Date activationDate) {
        this.activationDate = activationDate;
    }
    
    public Database.QueryLocator start(Database.BatchableContext bc) {
        return Database.getQueryLocator([
            SELECT Id, AccountId, IsActive__c, Eligibility_Date__c
            FROM Contact
            WHERE IsActive__c = false
            AND Eligibility_Date__c <= :activationDate
            AND Account.Status__c = 'Approved'
            ORDER BY Id
        ]);
    }
    
    public void execute(Database.BatchableContext bc, List<Contact> scope) {
        List<Contact> toUpdate = new List<Contact>();
        
        for (Contact ct : scope) {
            ct.IsActive__c = true;
            ct.Activated_Date__c = this.activationDate;
            toUpdate.add(ct);
        }
        
        List<Database.SaveResult> results = Database.update(toUpdate, false);
        
        for (Integer i = 0; i < results.size(); i++) {
            if (results[i].isSuccess()) {
                processed++;
            } else {
                failed++;
                failureMessages.add(
                    'Contact ' + toUpdate[i].Id + ': ' + 
                    results[i].getErrors()[0].getMessage()
                );
            }
        }
    }
    
    public void finish(Database.BatchableContext bc) {
        // Send summary notification
        EventBus.publish(new Job_Event__e(
            Status__c = failed == 0 ? 'Completed' : 'Completed_With_Errors',
            Message__c = 'Contact Activation: ' + processed + ' activated, ' + 
                         failed + ' failed'
        ));
        
        // Alert if failures exist
        if (!failureMessages.isEmpty()) {
            Messaging.SingleEmailMessage email = new Messaging.SingleEmailMessage();
            email.setToAddresses(new List<String>{'admin@company.com'});
            email.setSubject('Contact Activation Batch - Failures');
            email.setPlainTextBody(String.join(failureMessages, '\n'));
            Messaging.sendEmail(new List<Messaging.SingleEmailMessage>{email});
        }
    }
}
```

---

## Exercise 9: LWC That Retrieves Records via Wired Apex + Refreshes After Update

```javascript
// caseManager.js
import { LightningElement, api, wire } from 'lwc';
import { refreshApex } from '@salesforce/apex';
import { ShowToastEvent } from 'lightning/platformShowToastEvent';
import getCases from '@salesforce/apex/CaseService.getCasesByAccount';
import updateCaseStatus from '@salesforce/apex/CaseService.updateCaseStatus';

export default class CaseManager extends LightningElement {
    @api accountId;
    
    cases = [];
    error;
    isLoading = false;
    wiredCasesResult;  // Store for refreshApex
    
    @wire(getCases, { accountId: '$accountId' })  // $ = reactive
    wiredCases(result) {
        this.wiredCasesResult = result;  // Store entire result
        if (result.data) {
            this.cases = result.data;
            this.error = undefined;
        } else if (result.error) {
            this.error = result.error.body.message;
            this.cases = [];
        }
    }
    
    handleStatusChange(event) {
        const caseId = event.target.dataset.id;
        const newStatus = event.target.value;
        
        this.isLoading = true;
        updateCaseStatus({ caseId: caseId, status: newStatus })
            .then(() => {
                this.dispatchEvent(new ShowToastEvent({
                    title: 'Success',
                    message: 'Case status updated',
                    variant: 'success'
                }));
                return refreshApex(this.wiredCasesResult);  // Refresh wire data
            })
            .catch(error => {
                this.dispatchEvent(new ShowToastEvent({
                    title: 'Error',
                    message: error.body.message,
                    variant: 'error'
                }));
            })
            .finally(() => {
                this.isLoading = false;
            });
    }
}
```

```html
<!-- caseManager.html -->
<template>
    <lightning-card title="Cases" icon-name="standard:case">
        <template lwc:if={isLoading}>
            <lightning-spinner alternative-text="Loading"></lightning-spinner>
        </template>
        <template lwc:elseif={error}>
            <p class="slds-text-color_error">{error}</p>
        </template>
        <template lwc:else>
            <template for:each={cases} for:item="case">
                <div key={case.Id} class="slds-box slds-m-bottom_small">
                    <span>{case.Subject}</span>
                    <lightning-combobox
                        data-id={case.Id}
                        value={case.Status}
                        options={statusOptions}
                        onchange={handleStatusChange}>
                    </lightning-combobox>
                </div>
            </template>
        </template>
    </lightning-card>
</template>
```

---

## Exercise 10: Jest Test for LWC — Success + Error

```javascript
// caseManager.test.js
import { createElement } from '@lwc/engine-dom';
import CaseManager from 'c/caseManager';
import getCases from '@salesforce/apex/CaseService.getCasesByAccount';
import updateCaseStatus from '@salesforce/apex/CaseService.updateCaseStatus';

// Mock Apex methods
jest.mock('@salesforce/apex/CaseService.getCasesByAccount', 
    () => ({ default: jest.fn() }), { virtual: true });
jest.mock('@salesforce/apex/CaseService.updateCaseStatus', 
    () => ({ default: jest.fn() }), { virtual: true });

const mockCases = [
    { Id: '5001000001', Subject: 'Test Case 1', Status: 'Open' },
    { Id: '5001000002', Subject: 'Test Case 2', Status: 'New' }
];

describe('c-case-manager', () => {
    
    afterEach(() => {
        while (document.body.firstChild) {
            document.body.removeChild(document.body.firstChild);
        }
        jest.clearAllMocks();
    });
    
    it('renders cases when wire returns data', async () => {
        // Mock the wire adapter to return data
        getCases.mockResolvedValue(mockCases);
        
        const element = createElement('c-case-manager', { is: CaseManager });
        element.accountId = 'ACC001';
        document.body.appendChild(element);
        
        // Wait for async rendering
        await Promise.resolve();
        
        const caseItems = element.shadowRoot.querySelectorAll('.slds-box');
        expect(caseItems.length).toBe(2);  // Should render 2 cases
    });
    
    it('shows error when wire returns error', async () => {
        getCases.mockRejectedValue({ body: { message: 'Server Error' } });
        
        const element = createElement('c-case-manager', { is: CaseManager });
        element.accountId = 'ACC001';
        document.body.appendChild(element);
        
        await Promise.resolve();
        
        const errorEl = element.shadowRoot.querySelector('.slds-text-color_error');
        expect(errorEl).not.toBeNull();
        expect(errorEl.textContent).toBe('Server Error');
    });
    
    it('refreshes data after successful status update', async () => {
        getCases.mockResolvedValue(mockCases);
        updateCaseStatus.mockResolvedValue(undefined);
        
        const element = createElement('c-case-manager', { is: CaseManager });
        document.body.appendChild(element);
        
        await Promise.resolve();
        
        // Simulate status change
        const combobox = element.shadowRoot.querySelector('lightning-combobox');
        combobox.dispatchEvent(new CustomEvent('change', { detail: { value: 'Closed' } }));
        
        await Promise.resolve();
        
        // Should have called updateCaseStatus
        expect(updateCaseStatus).toHaveBeenCalledWith({ 
            caseId: mockCases[0].Id, status: 'Closed' 
        });
    });
});
```

---

## Exercise 11: Trigger Handler with Before/After Insert and Update

```apex
// Q: Design a trigger handler with separate methods for before/after insert and update

trigger ContactTrigger on Contact (before insert, before update, after insert, after update) {
    new ContactTriggerHandler().run();
}

public class ContactTriggerHandler extends TriggerHandler {
    
    protected override void beforeInsert() {
        // Set default values before record is saved
        for (Contact ct : (List<Contact>) Trigger.new) {
            if (String.isBlank(ct.LeadSource)) {
                ct.LeadSource = 'Internal';
            }
            if (ct.Phone == null && ct.MobilePhone != null) {
                ct.Phone = ct.MobilePhone;  // Default phone from mobile
            }
        }
    }
    
    protected override void beforeUpdate() {
        // Validate changes
        for (Contact ct : (List<Contact>) Trigger.new) {
            Contact old = (Contact) Trigger.oldMap.get(ct.Id);
            
            // Prevent changing email after verification
            if (ct.Email != old.Email && old.Email_Verified__c == true) {
                ct.Email.addError('Cannot change email after it has been verified');
            }
        }
    }
    
    protected override void afterInsert() {
        // Create related records (needs ID, so must be after insert)
        List<Task> tasks = new List<Task>();
        for (Contact ct : (List<Contact>) Trigger.new) {
            if (ct.AccountId != null) {
                tasks.add(new Task(
                    WhoId = ct.Id,
                    WhatId = ct.AccountId,
                    Subject = 'Welcome - new contact added',
                    Status = 'Open',
                    ActivityDate = Date.today().addDays(7)
                ));
            }
        }
        if (!tasks.isEmpty()) {
            Database.insert(tasks, false);
        }
    }
    
    protected override void afterUpdate() {
        // Check for status change
        Map<Id, Contact> statusChanged = new Map<Id, Contact>();
        for (Contact ct : (List<Contact>) Trigger.new) {
            Contact old = (Contact) Trigger.oldMap.get(ct.Id);
            if (ct.Status__c != old.Status__c) {
                statusChanged.put(ct.Id, ct);
            }
        }
        if (!statusChanged.isEmpty()) {
            ContactService.processStatusChanges(statusChanged, Trigger.oldMap);
        }
    }
}
```

---

## Exercise 12: Integration Architecture — Salesforce Publishing Event to External

```
ARCHITECTURE DIAGRAM:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

External Subscriber                    Salesforce
(EudraVigilance / Partner Portal)      (namespace_tivpcore)
─────────────────────                  ─────────────────────

              ◄─── REST Callback ───    @future / Queueable
                                        makes callout to
OR                                      external endpoint
              ◄─── Platform Event ───  Trigger on CSR_Change__e
                (via CometD/EmpApi)     publishes event

OR
              ◄─── Outbound Message    Workflow Rule fires
                                        sends SOAP message

RECOMMENDED FOR CSR SUBMISSION:

1. Case status changes to "Ready for Submission"
   ↓
2. CaseTrigger (after update) detects status change
   ↓
3. Enqueue: CSRSubmissionQueueable (implements Queueable, Database.AllowsCallouts)
   ↓
4. CSRSubmissionQueueable.execute():
   - Builds submission payload (XML/JSON)
   - Calls: callout:EudraVigilance_credentials/api/submit
   - Receives: Submission ID
   - Updates Case.Submission_Id__c
   - Publishes: Job_Event__e (Status = Submitted)
   ↓
5. EudraVigilance sends ASYNC callback when processed
   ↓
6. Callback → Salesforce REST endpoint (CSRSubmissionCallbackAPI)
   - Updates Case.Submission_Status__c
   - Publishes: CSR_Change__e Platform Event
   ↓
7. casePollingManager LWC receives CSR_Change__e via empApi
   - Refreshes UI with new submission status

DESIGN PRINCIPLES:
  ✅ Named Credential for auth (never hardcoded)
  ✅ Queueable for callout (not trigger sync)
  ✅ Idempotency: include Case.External_Id__c in submission
  ✅ Retry: store in Integration_Queue__c on timeout
  ✅ Logging: IVPHTTP_Log__e for every HTTP call
  ✅ Monitoring: Job_Event__e + Job_Log__c for visibility
```

---

## Revision Notes

```
CODING PATTERNS TO MEMORIZE
──────────────────────────────
1. Bulkified trigger:
   Set<Id> → 1 SOQL → Map → loop without SOQL → List → 1 DML

2. Remove duplicates preserving order:
   new List() + new Set() — set for O(1) check, list for order

3. Group by field:
   Map<Id, List<SObject>> — check containsKey → add to list

4. Partial success DML:
   Database.operation(list, false) → check .isSuccess() per result

5. Queueable with callout:
   implements Queueable, Database.AllowsCallouts
   Named Credential: 'callout:CredentialName/path'

6. Batch pattern:
   start() → execute() → finish()
   Stateful for cross-chunk accumulation
   Database.insert(records, false) in execute()

7. LWC wire + refresh:
   wiredResult → refreshApex(wiredResult) after save
   Store result: this.wiredResult = result;

8. Jest testing:
   jest.mock for Apex imports
   await Promise.resolve() for async rendering
   element.shadowRoot.querySelector() for DOM access
```
