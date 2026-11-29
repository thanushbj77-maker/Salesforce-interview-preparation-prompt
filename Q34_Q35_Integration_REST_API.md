# 🎯 Question 34 & 35: Salesforce Integration with External Systems + REST API

> **Experience Level:** 4.4–4.7 Years | **Project:** `namespace_tivpcore`

---

## 1️⃣ Interview-Ready Answer

### ⚡ Short Answer
> *"Salesforce integrates with external systems in two directions: inbound (external system calls Salesforce) and outbound (Salesforce calls external system). For inbound, Salesforce exposes REST APIs via `@RestResource` classes and SOAP via `@WebService`. For outbound, Apex uses `HttpRequest` with Named Credentials to avoid hardcoding credentials. In our project, Mulesoft is the integration layer — it calls our custom REST APIs (`CSRVersionCreateAPI`, `CSRStatusAPI`) to trigger pharmacovigilance workflows, and Salesforce calls Mulesoft back via `ComputeIntegrationService` using Named Credentials for each environment."*

---

## 2️⃣ REST API Concepts

### Inbound — Exposing Salesforce as REST Service

```apex
// Step 1: Create REST Resource class
@RestResource(urlMapping='/v1.0/csr-create-version/*')
global with sharing class CSRVersionCreateAPI {
    
    @HttpGet
    global static ResponseDTO getCSRVersion() {
        RestRequest req = RestContext.request;
        // Extract URL params, query string
        String csrNumber = req.requestURI.substring(req.requestURI.lastIndexOf('/') + 1);
        return CSRService.getVersion(csrNumber);
    }
    
    @HttpPost
    global static void createCSRVersionAPI(
        String intakeNumber, String csrNumber, String sourceVersion
    ) {
        // Auto-deserialized from JSON body
        // No manual JSON parsing needed!
    }
    
    @HttpPut    // Full update
    @HttpPatch  // Partial update
    @HttpDelete // Delete
    global static void otherMethods() { ... }
}
```

**URL:** `https://yourorg.salesforce.com/services/apexrest/v1.0/csr-create-version/`

### Outbound — Calling External APIs

```apex
// RestUtility.cls — your project's HTTP callout framework
public inherited sharing class RestUtility {
    
    public RestUtility(String namedCredential, String endpointPath) {
        // Uses Named Credential — credentials never hardcoded!
        // 'callout:Mulesoft_credentials_dev1' + endpointPath
    }
    
    public HttpResponse get() { return makeCallout('GET'); }
    public HttpResponse post(String body) { return makeCallout('POST', body); }
    public HttpResponse put(String body) { return makeCallout('PUT', body); }
    
    private HttpResponse makeCallout(String method) {
        Http http = new Http();
        this.request.setMethod(method);
        this.request.setTimeout(120000); // 120 seconds
        HttpResponse response = http.send(request);
        return response;
    }
}
```

---

## 3️⃣ Project Implementation

### Mulesoft ↔ Salesforce Integration Architecture

```
External System (EudraVigilance / Partner Portal)
       ↓
  MULESOFT (Integration Layer)
       ↓                    ↑
  Inbound REST APIs     Outbound Callouts
       ↓                    ↑
  CSRVersionCreateAPI    ComputeIntegrationService
  CSRMergeFollowupAPI    MedicalReviewExportPdfCallout
  CSRStatusAPI           BoxService (file management)
  OwnershipServiceAPI    TranslationLanguageAPI
  UserAssignmentAPI
       ↓
  Salesforce Apex (CSRService, CSRCloneAsync, etc.)
```

### `ComputeIntegrationService` — Salesforce Calling Mulesoft

```apex
// ComputeIntegrationService.cls
public with sharing class ComputeIntegrationService {
    
    private static final String NAMED_CREDENTIAL = 'Mulesoft_credentials';
    
    public static void processCSRData(String csrPayload, String environment) {
        RestUtility callout = new RestUtility(
            NAMED_CREDENTIAL + '_' + environment,  // e.g., Mulesoft_credentials_dev1
            '/api/v1/csr-process'
        );
        callout.addHeader('Content-Type', 'application/json');
        HttpResponse response = callout.post(csrPayload);
        
        if (response.getStatusCode() != 200) {
            throw new CalloutException('Mulesoft call failed: ' + response.getBody());
        }
    }
}
```

### `RestServiceUtility` — Header Validation

```apex
// Validates incoming API headers for security
public static List<SalesforceError> validateHTTPRequestHeader(Map<String,String> headers) {
    // Checks: Authorization header, source system header, API version
    // Returns error list if validation fails
}
```

### Named Credentials — 5 Environments

```
Mulesoft_credentials_demo1 — Demo
Mulesoft_credentials_dev1  — Development
Mulesoft_credentials_dit0  — DIT0 (testing)
Mulesoft_credentials_dit1  — DIT1 (testing)
Mulesoft_credentials_poc1  — POC
```

---

## 4️⃣ Integration Patterns

| Pattern | Use Case |
|---------|---------|
| **Request-Reply** | Sync HTTP: callout and wait for response |
| **Publish-Subscribe** | Platform Events: fire-and-forget |
| **Batch Load** | Bulk API: large data transfer |
| **Polling** | casePollingManager LWC checks for updates |
| **Webhook/Callback** | Mulesoft calls Salesforce REST endpoint when done |

### Error Handling Best Practices

```apex
try {
    HttpResponse response = http.send(request);
    if (response.getStatusCode() >= 400) {
        // Log error
        IVPLog__e logEvent = new IVPLog__e(Message__c = response.getBody());
        EventBus.publish(logEvent);
        // Throw or return error DTO
    }
} catch (CalloutException e) {
    // Network timeout, DNS failure
    // Publish IVPHTTP_Log__e for logging
    EventBus.publish(new IVPHTTP_Log__e(
        Request__c = request.getBody(),
        Error__c = e.getMessage()
    ));
}
```

---

## 5️⃣ Revision Notes

```
SALESFORCE INTEGRATION
───────────────────────
Inbound (external calls SF):
  @RestResource(urlMapping='/path/*')
  global class + @HttpGet/@HttpPost/@HttpPut/@HttpPatch/@HttpDelete
  URL: /services/apexrest/path/
  
Outbound (SF calls external):
  Http http = new Http();
  HttpRequest req = new HttpRequest();
  req.setEndpoint('callout:NamedCredential/path');
  HttpResponse res = http.send(req);

BEST PRACTICES
──────────────
• Named Credentials — NEVER hardcode URLs/credentials
• callout=true — required for @future with callouts
• Database.AllowsCallouts — required for Queueable with callouts
• Timeout: 120,000 ms max (120 seconds)
• Mock callouts in tests: HttpCalloutMock

YOUR PROJECT
────────────
• CSRVersionCreateAPI — inbound POST from Mulesoft
• CSRMergeFollowupAPI, CSRStatusAPI, UserAssignmentAPI — inbound
• ComputeIntegrationService — outbound to Mulesoft
• MedicalReviewExportPdfCallout — @future(callout=true)
• RestUtility.cls — shared callout framework
• 5 Named Credentials for Mulesoft environments
• IVPHTTP_Log__e Platform Event for HTTP logging
```
