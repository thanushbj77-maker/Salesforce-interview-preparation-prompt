# 📘 Section 11: Apex Testing and Quality — Deep Dive

> **Experience Level:** 4.4–5 Years | **Skips:** Basic testing mentions in Q39

---

## Q1: `@isTest`, `Test.startTest()`, `Test.stopTest()` — Purpose

```apex
// @isTest: marks a class or method as a test
// Test classes and methods DO NOT count toward org's code limit (6MB)
// Tests run in isolated context (no real data unless SeeAllData=true)
// Must be run to get code coverage

@isTest
public class CSRServiceTest {
    
    // Test.startTest(): marks start of "test" execution window
    // - Resets governor limit counters (fresh 100 SOQL, 150 DML for test body)
    // - Required for async operations (@future, Queueable, Batch, Scheduled)
    
    // Test.stopTest(): marks end of test window
    // - Flushes ALL async operations (@future, Queueable executes here)
    // - Required to actually execute and test async code
    
    @isTest
    static void testCSRClone() {
        // SETUP (uses governer limits from setup context)
        Case testCase = TestDataFactory.createCase();
        
        Test.startTest();
        // TEST BODY — fresh governor limits here
        System.enqueueJob(new CSRCloneAsync(testCase.Id));
        // At this point, Queueable has NOT executed yet
        
        Test.stopTest();
        // ← Queueable executes HERE synchronously
        // Now you can assert results
        
        Case updatedCase = [SELECT Id, DIVPBASE__Is_Cloned__c FROM Case WHERE Id = :testCase.Id];
        System.assertEquals(true, updatedCase.DIVPBASE__Is_Cloned__c, 
            'Case should be marked as cloned after async execution');
    }
}
```

---

## Q2: Why Tests Must Create Their Own Test Data

```
Tests run in ISOLATION:
  @isTest(SeeAllData=false) is the DEFAULT
  Test methods cannot see real org data (by default)
  
WHY THIS IS IMPORTANT:
  1. PREDICTABILITY: Tests don't depend on org data that could change
  2. REPEATABILITY: Tests produce same result in any org (sandbox, prod)
  3. SAFETY: Tests don't accidentally modify production data
  4. CI/CD: Tests can run against a fresh scratch org with zero data
  5. GOVERNOR LIMITS: Creates minimum data needed = faster tests

SeeAllData=true (avoid!):
  @isTest(SeeAllData=true) — sees ALL real org data
  Problems:
  - Test may pass in one org, fail in another (different data)
  - Test may accidentally modify real records
  - Hard to debug failures
  - Slower (queries against real data)

USE SeeAllData=true ONLY FOR:
  Accessing Standard Price Books (Opportunity tests)
  Custom Settings data (use @TestSetup instead)
```

---

## Q3: What Makes an Assertion Meaningful?

```apex
// BAD assertion — just checks it didn't throw:
System.assertNotEquals(null, result);  // Could mean anything

// BAD assertion — no message:
System.assertEquals(1, cases.size());
// When this fails: "Expected 1, got 0" — NO CONTEXT

// GOOD assertion — specific + meaningful message:
System.assertEquals(
    1,                  // expected
    cases.size(),       // actual
    'Expected exactly 1 Case to be created after CSR clone'  // message
);

System.assert(
    case.Status == 'Processing',
    'Case status should be Processing after CSR clone, but was: ' + case.Status
);

// BEST PRACTICES:
// 1. Test ONE behavior per assertion
// 2. Always include a message explaining WHAT SHOULD HAVE HAPPENED
// 3. Assert the SPECIFIC field that matters, not just != null
// 4. Test NEGATIVE cases (what SHOULD NOT happen)
// 5. Assert MULTIPLE aspects of the result

// EXAMPLE:
@isTest
static void testCaseCloneCreatesNewVersion() {
    // ... setup and execute ...
    
    // Assert multiple things:
    System.assertEquals('1.1', newCase.DIVPBASE__Version__c, 'Version should increment to 1.1');
    System.assertEquals(originalCase.Subject, newCase.Subject, 'Subject should be copied from original');
    System.assertEquals(originalCase.Id, newCase.DIVPBASE__Parent_Case__c, 'Parent should link to original');
    System.assertNotEquals(originalCase.Id, newCase.Id, 'Clone should be a NEW record');
}
```

---

## Q4: Test Queueable or Batch Class

```apex
// TESTING QUEUEABLE:
@isTest
static void testCSRCloneAsync() {
    Case testCase = TestDataFactory.createCase('Initial');
    
    Test.startTest();
    CSRCloneAsync job = new CSRCloneAsync(testCase.Id, 'TXN-001', new ApiHeaderDto());
    System.enqueueJob(job);
    Test.stopTest();  // ← Executes the Queueable synchronously
    
    // Assert results AFTER stopTest
    Case cloned = [SELECT Id, DIVPBASE__Is_Clone__c FROM Case WHERE ... ];
    System.assertEquals(true, cloned.DIVPBASE__Is_Clone__c);
}

// TESTING BATCH:
@isTest
static void testCSRCaseCopyBatch() {
    // Create test data
    List<CSRCopyCaseParameterWrapper> params = TestDataFactory.createCopyParams(10);
    
    Test.startTest();
    CSRCaseCopyBatch batchJob = new CSRCaseCopyBatch(params);
    Database.executeBatch(batchJob, 1);  // Batch size 1 for test control
    Test.stopTest();  // ← Executes ALL execute() calls + finish()
    
    // Assert after stopTest
    Integer copiedCases = [SELECT COUNT() FROM Case WHERE DIVPBASE__Is_Copy__c = true];
    System.assertEquals(10, copiedCases, 'Should have copied 10 cases');
}

// LIMITATION:
// In tests, only 1 Queueable chain level executes (System.enqueueJob in execute() 
// is NOT executed in test context)
// Test the first Queueable, then test the second Queueable separately
```

---

## Q5: Test HTTP Callout — `HttpCalloutMock`

```apex
// Step 1: Create a Mock class
@isTest
public class MulesoftCalloutMock implements HttpCalloutMock {
    private Integer statusCode;
    private String responseBody;
    
    public MulesoftCalloutMock(Integer code, String body) {
        this.statusCode = code;
        this.responseBody = body;
    }
    
    public HTTPResponse respond(HTTPRequest request) {
        // Validate request if needed:
        System.assertEquals('POST', request.getMethod());
        System.assert(request.getEndpoint().contains('csr-create-version'));
        
        HTTPResponse response = new HTTPResponse();
        response.setStatusCode(this.statusCode);
        response.setBody(this.responseBody);
        return response;
    }
}

// Step 2: Use in test with Test.setMock()
@isTest
static void testMulesoftCallout_Success() {
    String mockResponse = '{"status": "SUCCESS", "caseId": "0015e00000xxxxx"}';
    Test.setMock(HttpCalloutMock.class, new MulesoftCalloutMock(200, mockResponse));
    
    Test.startTest();
    ComputeIntegrationService.processCSRData('{"case": "data"}', 'dev1');
    Test.stopTest();
    
    // Assert the job was queued or logged correctly
}

@isTest
static void testMulesoftCallout_Failure() {
    Test.setMock(HttpCalloutMock.class, new MulesoftCalloutMock(500, '{"error": "Server Error"}'));
    
    Test.startTest();
    try {
        ComputeIntegrationService.processCSRData('{"case": "data"}', 'dev1');
        System.assert(false, 'Should have thrown an exception for 500 response');
    } catch (Exception e) {
        System.assert(e.getMessage().contains('failed'), 'Should have failure message');
    }
    Test.stopTest();
}
```

---

## Q6: Test Code Depending on Current User / Permission Context

```apex
// System.runAs(user) — run code as a specific user
@isTest
static void testReadOnlyUserCannotEdit() {
    // Create user with read-only permission set
    User readOnlyUser = TestDataFactory.createUser('IVP_CSR_Readonly');
    
    Case testCase = TestDataFactory.createCase();
    
    System.runAs(readOnlyUser) {
        // Code inside runs as readOnlyUser
        try {
            testCase.Status = 'Closed';
            update testCase;
            System.assert(false, 'Read-only user should not be able to update');
        } catch (DmlException e) {
            System.assert(e.getMessage().contains('insufficient access'), 
                'Should get access denied error');
        }
    }
}

@isTest
static void testMedicalReviewerCanSeeUnblindedData() {
    User reviewer = TestDataFactory.createUser('CP_Medical_Review_Permission_Set');
    
    System.runAs(reviewer) {
        // Test that medical reviewer can see specific fields
        List<Case> cases = [SELECT Id, DIVPBASE__Unblinded_Drug__c FROM Case];
        System.assertNotEquals(null, cases[0].DIVPBASE__Unblinded_Drug__c,
            'Medical reviewer should see unblinded data');
    }
}

// TEST CUSTOM PERMISSIONS:
Boolean hasPermission = FeatureManagement.checkPermission('PERM_PURGE_CSR');
// In test: assign custom permission to test user, then verify behavior
```

---

## Q7: Test Data Factories — Pattern

```apex
// TestDataFactory.cls — creates test data consistently
@isTest
public class TestDataFactory {
    
    // Create a minimal valid Case
    public static Case createCase() {
        return createCase('Initial');
    }
    
    public static Case createCase(String caseType) {
        Account acc = createAccount();
        Case c = new Case(
            AccountId = acc.Id,
            Subject = 'Test CSR ' + DateTime.now().getTime(),
            DIVPBASE__Case_Type__c = caseType,
            Status = 'Draft',
            Origin = 'Web'
        );
        insert c;
        return c;
    }
    
    // Create in bulk for bulkification tests
    public static List<Case> createCases(Integer count) {
        List<Case> cases = new List<Case>();
        Account acc = createAccount();
        for (Integer i = 0; i < count; i++) {
            cases.add(new Case(
                AccountId = acc.Id,
                Subject = 'Test Case ' + i,
                Status = 'Draft'
            ));
        }
        insert cases;
        return cases;
    }
    
    // Create user with specific permission set
    public static User createUser(String permSetName) {
        Profile p = [SELECT Id FROM Profile WHERE Name = 'Standard User'];
        User u = new User(
            LastName = 'Test', 
            Email = 'test' + DateTime.now().getTime() + '@test.com',
            Username = 'test' + DateTime.now().getTime() + '@test.com',
            Alias = 'tst',
            ProfileId = p.Id,
            TimeZoneSidKey = 'America/New_York',
            LocaleSidKey = 'en_US',
            EmailEncodingKey = 'UTF-8',
            LanguageLocaleKey = 'en_US'
        );
        insert u;
        
        PermissionSet ps = [SELECT Id FROM PermissionSet WHERE Name = :permSetName];
        insert new PermissionSetAssignment(AssigneeId = u.Id, PermissionSetId = ps.Id);
        
        return u;
    }
}
```

---

## Q8: Why Code Coverage ≠ Test Quality

```
100% coverage ≠ good tests

COVERAGE just means: "these lines were EXECUTED during test"
It says NOTHING about whether the results were VERIFIED

BAD (high coverage, no value):
  @isTest
  static void badTest() {
      CSRService.createCase(new Case());
      // No assertions — just calling the method
      // Gets coverage but proves nothing
  }

GOOD (meaningful):
  @isTest
  static void goodTest() {
      Case c = TestDataFactory.createCase();
      CSRService.processCase(c.Id);
      
      Case result = [SELECT Id, Status FROM Case WHERE Id = :c.Id];
      System.assertEquals('Processing', result.Status, 'Status should change to Processing');
      System.assertEquals(1, [SELECT COUNT() FROM Task WHERE WhatId = :c.Id],
          'Follow-up task should be created');
  }

TEST QUALITY MEASURES:
  • Covers positive scenarios (happy path)
  • Covers negative scenarios (errors, edge cases)
  • Covers bulk scenarios (200 records)
  • Meaningful assertions with descriptive messages
  • Tests governor limit behavior
  • Tests security (runAs)
  • Independent (doesn't rely on other tests or org data)
```

---

## Q9: Test Partial-Success DML

```apex
@isTest
static void testPartialSuccessDML() {
    List<Case> cases = new List<Case>();
    
    // Create 2 valid + 1 invalid case
    cases.add(new Case(Subject = 'Valid Case 1', Status = 'New', Origin = 'Web'));
    cases.add(new Case(Subject = 'Valid Case 2', Status = 'New', Origin = 'Web'));
    cases.add(new Case(Subject = null));  // Invalid — missing required fields
    
    Test.startTest();
    List<Database.SaveResult> results = Database.insert(cases, false);  // partial=true
    Test.stopTest();
    
    // Verify: 2 succeeded, 1 failed
    Integer successCount = 0;
    Integer failCount = 0;
    for (Database.SaveResult result : results) {
        if (result.isSuccess()) successCount++;
        else failCount++;
    }
    
    System.assertEquals(2, successCount, 'Two valid cases should succeed');
    System.assertEquals(1, failCount, 'One invalid case should fail');
    System.assertNotEquals(null, results[2].getErrors()[0].getMessage(),
        'Third result should have an error message');
}
```

---

## Revision Notes

```
TESTING KEY POINTS
──────────────────
Test.startTest(): resets governor limits, marks async start
Test.stopTest(): executes ALL pending async (@future, Queueable, Batch, Scheduled)

Always assert AFTER stopTest for async tests

HTTPCALLOUTMOCK
───────────────
implements HttpCalloutMock { respond(HttpRequest) → HttpResponse }
Test.setMock(HttpCalloutMock.class, new MyMock())
Test success (200) + failure (500) + timeout scenarios

System.runAs(user)
──────────────────
Run code as specific user to test permission context
Test: read-only user can't edit, reviewer sees unblinded data

TEST DATA FACTORY
──────────────────
Centralized TestDataFactory.cls
createCase(), createCases(200), createUser(permSetName)
createCSRHierarchy() for complex case setups

COVERAGE vs QUALITY
──────────────────
75% required for Production deploy
90%+ recommended
But: assertions matter more than coverage percentage
Test positive + negative + bulk + security scenarios

@TestSetup
───────────────
Runs once before all test methods in class
Data is rolled back after each test method (fresh for each test)
Faster than creating data in each @isTest method

YOUR PROJECT
────────────
CSRMergeFollowupAPITest, CSRVersionCreateAPITest — integration tests
RestUtilityTest — callout mock tests
CaseAutomationTriggerHandlerTest — trigger tests
BusinessUnitChangeValidationTest — complex business logic tests
MetadataServiceTest — metadata API tests
```
