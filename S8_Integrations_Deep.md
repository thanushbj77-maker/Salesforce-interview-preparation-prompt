# 📘 Section 8: Salesforce Integrations and APIs — Deep Dive

> **Experience Level:** 4.4–5 Years | **Skips:** Basic integration covered in Q34–Q35

---

## Q1: Integration Patterns Available Between Salesforce and External Systems

```
1. REQUEST-REPLY (Synchronous)
   SF → External → Response back
   Use: Real-time data lookup, validation
   Example: Get patient drug info from external DB on case creation
   Tools: REST/SOAP callout from Apex

2. FIRE-AND-FORGET (Async, one-way)
   SF → External (no response needed)
   Use: Notifications, logging, events
   Tools: Platform Events, @future, Queueable

3. BATCH DATA SYNC (Large volume)
   SF ↔ External (scheduled)
   Use: Nightly reconciliation, data loads
   Tools: Bulk API, Batch Apex + callouts

4. EVENT-DRIVEN (Pub/Sub)
   SF publishes → External subscribes (or vice versa)
   Use: Real-time integration, microservices
   Tools: Platform Events, Change Data Capture

5. REMOTE CALL IN (Inbound REST/SOAP)
   External → SF REST endpoint
   Use: External systems creating/updating SF records
   Tools: @RestResource, @WebService

6. UI INTEGRATION
   External UI embedded in SF
   Tools: Canvas Apps, Visualforce with iFrame, LWC with iframe

MULESOFT (your project):
  Mulesoft acts as integration hub between SF and:
  - EudraVigilance (EU drug regulatory system)
  - Partner portals
  - Internal reporting systems
  Pattern used: Request-Reply + Fire-and-Forget
```

---

## Q2: REST API vs SOAP API

| Feature | REST API | SOAP API |
|---------|----------|---------|
| Protocol | HTTP | XML/SOAP over HTTP |
| Format | JSON/XML | XML only |
| Verbs | GET/POST/PUT/PATCH/DELETE | SOAP operations |
| Performance | Faster, lighter | Heavier overhead |
| Modern? | ✅ Preferred | Legacy, some legacy systems |
| Streaming | ✅ Possible | ❌ |
| Standard objects | ✅ `/services/data/v60.0/sobjects/` | ✅ |
| Custom Apex | ✅ `@RestResource` | ✅ `@WebService` |
| When to use | New integrations, mobile | Legacy enterprise, SAP, Oracle |

---

## Q3: Bulk API 2.0 vs REST API

| Feature | REST API | Bulk API 2.0 |
|---------|----------|-------------|
| Volume | Moderate | Millions of records |
| Processing | Synchronous | Asynchronous |
| Response time | Immediate | Polling for result |
| Format | JSON | CSV |
| Record limit | 200 per DML call | Unlimited |
| Use for | Real-time, small batches | Data loads, mass updates |
| Concurrency | Parallel | Parallel (serial mode available) |

```
Bulk API 2.0 operations:
  1. Create job (POST /jobs/ingest)
  2. Upload CSV data (PUT /jobs/ingest/{jobId}/batches)
  3. Close/Abort job (PATCH /jobs/ingest/{jobId})
  4. Poll for status (GET /jobs/ingest/{jobId})
  5. Download results (GET /jobs/ingest/{jobId}/successfulResults)
```

---

## Q4: Named Credentials vs External Credentials

```
NAMED CREDENTIALS (traditional):
  → Store URL + authentication in one place
  → Reference in Apex: 'callout:MyNamedCredential/path'
  → Merge authentication + endpoint
  → Supports: Basic auth, OAuth 2.0, No Auth
  
  In Apex:
  request.setEndpoint('callout:Mulesoft_credentials_dev1/api/v1/case');
  
  In your project:
  Mulesoft_credentials_demo1 / dev1 / dit0 / dit1 / poc1
  → 5 environments, each with own Named Credential

EXTERNAL CREDENTIALS (new, Summer '23+):
  → Separates credentials FROM the endpoint definition
  → More granular: different users/permsets can use different credentials
  → Named Principal: org-wide credential
  → Per-User: each SF user has their own external credential
  → Authentication Protocols: more options (OAuth 2.0 JWT, Auth Code, Client Creds)
  
  Structure:
  External Credential (auth config) ← Named Credential references it
  Permission Set → External Credential Principal
  
  WHY EXTERNAL CREDENTIALS ARE BETTER:
  → Per-user OAuth flows (each user authenticates as themselves)
  → Cleaner separation: credential vs endpoint
  → More OAuth grant types supported

INTERVIEW ANSWER:
  "Named Credentials store both the endpoint URL and authentication in one place.
   External Credentials (the newer model) separate the authentication config from
   the endpoint. This allows per-user OAuth flows where each Salesforce user
   authenticates with their own token to the external system — important for
   audit trails in regulated industries like pharma."
```

---

## Q5: Authenticate Salesforce to External REST Service

```apex
// Method 1: Named Credential (RECOMMENDED — no hardcoding)
HttpRequest req = new HttpRequest();
req.setEndpoint('callout:Mulesoft_credentials_dev1/api/v1/case/create');
req.setMethod('POST');
req.setHeader('Content-Type', 'application/json');
req.setBody(JSON.serialize(payload));
HttpResponse res = new Http().send(req);

// Method 2: Manual OAuth (get token first, then use it)
// Step 1: Get OAuth token
HttpRequest tokenReq = new HttpRequest();
tokenReq.setEndpoint('https://auth.mulesoft.com/oauth/token');
tokenReq.setMethod('POST');
tokenReq.setBody('grant_type=client_credentials&client_id=' + clientId + 
                 '&client_secret=' + clientSecret);  // ❌ Don't hardcode!
// Better: get clientId/clientSecret from Custom Settings or Named Credential

// Method 3: JWT Bearer (server-to-server)
// Create signed JWT → exchange for access token → use in API calls

// NEVER hardcode credentials → use Named Credentials or External Credentials
```

---

## Q6: HTTP Callout from Apex — Mechanics

```apex
// From RestUtility.cls in your project:
public RestUtility(String namedCredential, String endpointPath) {
    String endpoint = Test.isRunningTest() 
        ? 'https://callout.' + namedCredential + '.com' + endpointPath
        : 'callout:' + namedCredential + endpointPath;
    
    this.request = new HttpRequest();
    this.request.setEndpoint(endpoint);
    this.request.setTimeout(120000);  // 120 second timeout (max)
}

public HttpResponse makeCallout(String method, String body) {
    this.request.setMethod(method);
    if (body != null) this.request.setBody(body);
    
    Http http = new Http();
    try {
        HttpResponse response = http.send(request);
        return response;
    } catch (CalloutException e) {
        // Network timeout, DNS failure, connection refused
        // Publish IVPHTTP_Log__e for logging
        throw new IntegrationException('Callout failed: ' + e.getMessage());
    }
}
```

---

## Q7: Callout Pending Error — Why and Fix

```
ERROR: "You have uncommitted work pending. Please commit or rollback before calling out."

WHY IT HAPPENS:
  DML operation performed in same transaction BEFORE the callout
  Salesforce can't allow callout + uncommitted DML in same transaction
  (If callout fails, should the DML roll back? Salesforce can't know.)

SOLUTIONS:
  1. Do callout BEFORE DML
  2. Use @future(callout=true) — callout in separate transaction after DML commits
  3. Use Queueable with Database.AllowsCallouts
  4. Use Platform Event: publish event (after commit) → event trigger makes callout

EXAMPLE (Solution 2 — @future):
  public void processCase(Case c) {
      insert c;                                    // DML first
      callExternalSystem(c.Id);                   // @future — after commit
  }
  
  @future(callout=true)
  public static void callExternalSystem(Id caseId) {
      // Runs in separate transaction — no "uncommitted work" issue
  }
```

---

## Q8: Callout From a Trigger-Driven Process

```apex
// You CANNOT make a callout synchronously from a trigger
// Trigger is a DML-triggered context → "uncommitted work" error

// WRONG:
trigger CaseTrigger on Case (after insert) {
    Http http = new Http();
    http.send(req);  // ❌ Callout exception
}

// CORRECT Option 1: @future from trigger
trigger CaseTrigger on Case (after insert) {
    Set<Id> caseIds = Trigger.newMap.keySet();
    CaseIntegrationService.notifyExternal(caseIds);  // @future(callout=true) method
}

// CORRECT Option 2: Queueable from trigger
trigger CaseTrigger on Case (after insert) {
    System.enqueueJob(new CaseNotificationQueueable(Trigger.newMap.keySet()));
}
// implements Queueable, Database.AllowsCallouts

// CORRECT Option 3: Platform Event → Trigger on Platform Event → callout
// Trigger publishes Platform Event → PE trigger runs in separate context
// PE trigger context can make callouts (AllowsCallouts in PE trigger)
```

---

## Q9: Idempotency — Why Important in Integration

```
IDEMPOTENT: calling the same operation multiple times = same result
  POST /create-case called once: Creates 1 case ✅
  POST /create-case called twice (retry): Creates 2 cases ❌ NOT idempotent

WHY IT MATTERS:
  Network timeouts may cause the caller to retry
  If the first call succeeded (but response was lost), retry creates duplicate
  
HOW TO IMPLEMENT:
  Use External ID fields for upsert (not insert)
  
  // Instead of:
  POST /cases  → creates new case
  
  // Use:
  PATCH /cases/external-id/MUL-12345  → upsert by external ID
  
  If MUL-12345 already exists → update (idempotent ✅)
  If MUL-12345 doesn't exist → create

In your project:
  CSRVersionCreateAPI.cls uses csrNumber + intakeNumber as unique identifier
  If the same request comes twice → Mulesoft can safely retry without duplicates
  
  Duplicate Messages in Platform Events:
  Every Platform Event has a Replay ID
  Subscriber can store last processed Replay ID
  On reconnect: resume from last Replay ID → process only new events
```

---

## Q10: Replay ID in Platform Events

```apex
// Every Platform Event has a ReplayId field (auto-assigned, incrementing)
// Consumers can replay from a specific ReplayId (last 72 hours)

// In Apex trigger subscriber:
trigger JobEventTrigger on Job_Event__e (after insert) {
    for (Job_Event__e event : Trigger.new) {
        // event.ReplayId — the event's position in the stream
        processEvent(event);
    }
}
// Apex triggers: Salesforce manages replay (at-least-once delivery)

// In LWC empApi:
subscribe('/event/Job_Event__e', replayId, callback)
// replayId: -1 = new events only, -2 = all stored events, specific ID = from that point
// Stored events: last 72 hours in Salesforce event bus

// DUPLICATE EVENTS (at-least-once):
// Platform Events guarantee at-least-once delivery
// You may receive the same event twice (if connection drops during processing)
// Solution: Track processed ReplayIds in a custom object
//           Check if already processed before acting
```

---

## Q11: Log Integration Failures and Support Reprocessing

```apex
// Your project: IVPHTTP_Log__e Platform Event for HTTP logging
// Captures: request, response, status code, error message

public void logHttpResult(HttpRequest req, HttpResponse res, String errorMsg) {
    IVPHTTP_Log__e logEvent = new IVPHTTP_Log__e(
        Request_Endpoint__c = req.getEndpoint(),
        Request_Body__c = req.getBody(),
        Response_Status__c = res != null ? String.valueOf(res.getStatusCode()) : null,
        Response_Body__c = res != null ? res.getBody() : null,
        Error_Message__c = errorMsg,
        Timestamp__c = DateTime.now()
    );
    EventBus.publish(logEvent);  // Fire-and-forget, doesn't affect main TX
}

// REPROCESSING PATTERN:
// 1. Store failed request in custom object (Integration_Queue__c)
// 2. Scheduled batch queries failed records, retries them
// 3. Exponential backoff: retry after 1min, 5min, 30min, 2hr
// 4. Alert after max retries exceeded

// In your project:
// Job_Log__c — tracks async job execution, errors
// Failed jobs can be re-queued by admin from the UI
// CSRPurgeVersionSchedulable checks for and re-queues failed jobs
```

---

## Q12: Synchronous vs Asynchronous Integration

| Feature | Synchronous | Asynchronous |
|---------|-------------|-------------|
| Response timing | Immediate | Delayed |
| User experience | Wait for response | Continue while processing |
| Timeout risk | Yes (120s max) | No (async processes later) |
| Error handling | Immediate exception | Needs retry/monitoring |
| Use for | Validation, real-time lookup | Bulk, long-running, non-critical |
| In SF | Callout in trigger/controller | @future, Queueable, Batch |

```
Your project uses BOTH:
  Synchronous: CSRVersionCreateAPI.cls — Mulesoft POST, SF processes synchronously, 
               returns success/failure immediately
  Asynchronous: CSRCloneAsync — heavy clone operation, 
                Mulesoft is notified via Job_Event__e Platform Event when done
```

---

## Revision Notes

```
INTEGRATION PATTERNS
─────────────────────
Request-Reply: sync HTTP callout
Fire-and-forget: Platform Events, @future
Batch: Bulk API
Event-driven: Platform Events, CDC
Inbound: @RestResource, @WebService

NAMED vs EXTERNAL CREDENTIALS
───────────────────────────────
Named: URL + auth in one place, 'callout:CredentialName/path'
External: Separates auth from endpoint, per-user OAuth possible

CALLOUT RULES
─────────────
Cannot callout after uncommitted DML → use @future or Queueable
Cannot callout in trigger sync → use @future/Queueable
Timeout: max 120,000ms
Callout limit: 100 per transaction

IDEMPOTENCY
───────────
Same request → same result (no duplicates)
Implement via: External ID + upsert, not insert
CSRVersionCreateAPI: csrNumber + intakeNumber = unique key

PLATFORM EVENT REPLAY
─────────────────────
ReplayId: position in event stream
-1: new events only
-2: all stored events (72 hours)
Specific ID: resume from that point
At-least-once delivery: check for duplicates

YOUR PROJECT
────────────
RestUtility.cls — shared HTTP framework with Named Credentials
5 Named Credentials (Mulesoft: demo/dev/dit0/dit1/poc1)
ComputeIntegrationService — SF → Mulesoft outbound
CSRVersionCreateAPI — Mulesoft → SF inbound
MedicalReviewExportPdfCallout — @future(callout=true)
IVPHTTP_Log__e — HTTP call logging
Job_Event__e — async operation progress
```
