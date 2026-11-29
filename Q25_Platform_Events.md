# 🎯 Question 25: What is a Platform Event?

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"Platform Events are Salesforce's implementation of the publish-subscribe messaging pattern. You define an Event object (ending in `__e`), publish it via Apex or Flow, and subscribers — Apex triggers, Flows, or LWC with empApi — react to it asynchronously. They decouple publishers from subscribers and enable real-time, event-driven architecture. In our project, we have 13 Platform Event types including `Job_Event__e` for async job progress, `Medical_Review_Export_Event__e` for PDF export, `CSR_Change__e` for case change notifications, and `IVPLog__e` for logging."*

---

## 2️⃣ Concept Explanation

### Platform Event Basics

```
Publisher (Apex/Flow/External) → Platform Event → Subscriber (Trigger/Flow/LWC)
```

```apex
// Define Platform Event: Job_Event__e (in Setup or metadata)

// PUBLISH (Apex)
Job_Event__e evt = new Job_Event__e(
    Job_Id__c = jobId,
    Status__c = 'Completed',
    Message__c = 'Case cloned successfully'
);
EventBus.publish(evt);  // Publish Immediately behavior
// OR: insert evt;  // Publish After Commit behavior

// SUBSCRIBE (Trigger on Platform Event)
trigger JobEventTrigger on Job_Event__e (after insert) {
    for (Job_Event__e event : Trigger.new) {
        // React to event
        // Note: Platform Event triggers run in separate async transaction
    }
}

// SUBSCRIBE (LWC with empApi)
import { subscribe } from 'lightning/empApi';
subscribe('/event/Job_Event__e', -1, (message) => {
    // Real-time message in browser
});
```

### Publish Behaviors

| Behavior | When Published | Rolls Back With Transaction? |
|---------|---------------|------------------------------|
| **Publish Immediately** | As soon as EventBus.publish() called | ❌ No — fires even if TX rolls back |
| **Publish After Commit** | After transaction commits | ✅ Yes — only fires on success |

```apex
// Publish Immediately (default)
EventBus.publish(new Job_Event__e(Status__c = 'Started'));

// Publish After Commit
Database.SaveResult result = EventBus.publish(new Job_Event__e(Status__c = 'Started'));
// Published only when transaction commits
```

---

## 3️⃣ Project Implementation

### 13 Platform Event Types in Your Project

| Event | Purpose |
|-------|---------|
| `Job_Event__e` | Async job progress tracking |
| `Medical_Review_Export_Event__e` | Trigger PDF generation |
| `CSR_Change__e` | Case modification notifications (LWC refresh) |
| `CSR_Async_Event__e` | Async operation status |
| `Case_Automation__e` | Case automation triggers |
| `IVPLog__e` | Application logging |
| `IVPHTTP_Log__e` | HTTP callout logging |
| `IVP_SF_Notifier__e` | Salesforce notifications |
| `DVC_Notifier__e` | DVC feature notifications |
| `File_Upload_Notification__e` | File upload completion |
| `External_Document_Generation__e` | External doc gen |
| `Product_Study_Group_Member_Event__e` | Product/study group events |
| `User_Configuration_Event__e` | User config changes |

### `PlatformEventsFactory` — Factory Pattern for Events

```apex
public inherited sharing class PlatformEventsFactory {
    
    public PlatformEventsWrapperInterface getWrapper(String type) {
        // Uses Custom Setting to get the wrapper class name dynamically
        DIVPBASE__Platform_Events_Factory_Settings__c settings = 
            DIVPBASE__Platform_Events_Factory_Settings__c.getInstance('Default');
        
        // Dynamic class instantiation — Factory Pattern
        PlatformEventsWrapperInterface instance = 
            (PlatformEventsWrapperInterface) System.Type.forName(settings.DIVPBASE__Wrapper_Class__c).newInstance();
        return instance;
    }
}
```

**What this means:**
- The specific Platform Event wrapper class can be swapped without code changes — via Custom Setting
- Different environments can use different wrapper implementations
- This is Dependency Injection via Platform Events Factory

### Real-World Usage in `casePollingManager` LWC

```javascript
// From casePollingManager.js — subscribes to CSR_Change__e
import { publish, MessageContext, subscribe, APPLICATION_SCOPE } 
    from 'lightning/messageService';
import IVP_CHANGE_NOTIFIER_LIGHTNING_SERVICE 
    from "@salesforce/messageChannel/IVP_ChangeNotifierLightningService__c";

subscribeLMS() {
    this.subscription = subscribe(
        this.messageContext,
        IVP_CHANGE_NOTIFIER_LIGHTNING_SERVICE,
        (message) => this.handleLMSMessage(message),
        { scope: APPLICATION_SCOPE }
    );
}
```

### `MedicalReviewExportPdfFuture` → `Medical_Review_Export_Event__e`

```apex
@future
public static void generate(String requestId, String caseNumber, String caseId, String requesterId) {
    Medical_Review_Export_Event__e exportEvent = new Medical_Review_Export_Event__e(
        Request_Id__c = requestId,
        Case_Number__c = caseNumber,
        Case_Id__c = caseId,
        Requester_Id__c = requesterId
    );
    MedicalReviewExportPdfService.generateAndDeliver(exportEvent);
    // This event triggers the PDF generation flow
}
```

---

## 4️⃣ Platform Events vs Change Data Capture

| Feature | Platform Events | Change Data Capture (CDC) |
|---------|----------------|--------------------------|
| Triggered by | Your code/flow | Record DML (auto) |
| Data | Custom fields you define | Full record changes |
| Use for | Custom notifications | Sync Salesforce to external |
| Subscriber | Trigger, Flow, LWC | Trigger, Flow |

---

## 5️⃣ Revision Notes

```
PLATFORM EVENTS
───────────────
• Pub/Sub messaging in Salesforce
• Object API name ends in __e
• Publisher: EventBus.publish() or insert
• Subscriber: Apex trigger, Flow, or LWC empApi

PUBLISH BEHAVIORS
─────────────────
Publish Immediately → fires even if TX rolls back
Publish After Commit → fires only on TX success

USE WHEN
────────
• Decouple components
• Real-time UI updates (LWC empApi)
• Async operation status tracking
• Cross-system integration
• Log events without blocking main TX

YOUR PROJECT
────────────
13 Platform Events including:
• Job_Event__e — async job status
• Medical_Review_Export_Event__e — PDF generation
• CSR_Change__e — case change notifications
• IVPLog__e — application logging
• PlatformEventsFactory.cls — Factory pattern for event wrappers
• casePollingManager subscribes to change events via LMS
```
