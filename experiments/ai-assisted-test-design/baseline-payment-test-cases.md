# Payment Transaction API: Human Baseline Test Cases

**Specification:** `payment-api-requirements.md` (approved v1.0)  
**Status:** Test scenarios transcribed from `notes`; session and freeze records pending  
**Author:** Daniel Georgescu  
**Method:** Human-authored independently, before reviewing AI-generated scenarios

> **Experiment integrity:** Complete and save this baseline without using AI to propose, complete, or review scenarios. Record actual effort. Do not modify the frozen baseline after seeing AI output; document later corrections separately in the evaluation.

## 1. Session record

| Field | Entry |
| --- | --- |
| Date started | [2026-12-28] |
| Date completed | [2026-12-29] |
| Specification version / commit | [v1.0 / commit SHA] |
| Author | [Daniel G] |
| Time spent (minutes) | [360 minutes] |
| Tools used (no AI) | [Notepad++] |
| Assumptions / constraints | [Record any] |
| Baseline frozen at commit | [Commit SHA, once complete] |

## 2. Test design approach

**Scope:** 
The test design covers the Payment Transaction API's POST /payments and GET /payments/{paymentId} endpoints.

The scenarios cover:

Successful payment creation and retrieval.
Required and optional request parameters.
Request header and payload validation.
Minimum and maximum payment amounts.
Authentication and authorization errors.
Account existence and insufficient funds.
Idempotency behavior, including repeated requests and conflicting keys.
API error handling.
Sensitive information exposure in logs.
Concurrent payment requests.
API response time under load.

Requirement coverage is limited to the requirements explicitly referenced in the test scenarios  
**Prioritization method:** 
Test cases have not yet been assigned formal priorities.

The scenarios were organized into positive, negative, boundary, security, concurrency, and performance testing categories.

Prioritization will be performed separately based on business impact, likelihood of failure, and potential consequences of defects.  
**Test design techniques used:** 
The following test design techniques were applied:

Equivalence Partitioning: Identifying valid and invalid input classes.
Boundary Value Analysis: Testing payment amount and idempotency key length boundaries.
Positive Testing: Verifying successful payment creation and retrieval.
Negative Testing: Verifying API responses to invalid requests and input data.
Behavioral Testing: Verifying idempotency and repeated request handling.
Concurrency Testing: Verifying behavior when identical requests are submitted simultaneously.
Security Testing: Checking that sensitive information is not exposed in application logs.
Performance Testing: Evaluating response times under a defined request load.  
**Out of scope:** 
No explicit exclusions were documented during the initial test design.
Requirements and behaviors without corresponding scenarios remain untested in this baseline. They should not automatically be considered deliberately excluded.
Additional coverage decisions will be documented separately.

## 3. Test scenario inventory

Add one row per independently designed scenario. Keep requirement IDs and expected outcomes traceable to the approved specification. Duplicate the blank row as needed.

| Test ID | Requirement ID(s) | Scenario / objective | Type | Priority | Preconditions / test data | Expected result | Notes / questions |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC-001 | PAY-001, PAY-002, PAY-004, PAY-005, PAY-006, PAY-013 | Create payment with all parameters | Positive | [High / Medium / Low] | Authorization: Bearer <token>; Content-Type: application/json; Idempotency-Key: 8–128 printable ASCII characters; body: { "sourceAccountId": "acct_demo_001", "destinationAccountId": "acct_demo_002", "amountMinor": 1250, "currency": "USD", "reference": "demo-invoice-42" } | 201; expected response: { "paymentId": "pay_demo_001", "status": "COMPLETED", "sourceAccountId": "acct_demo_001", "destinationAccountId": "acct_demo_002", "amountMinor": 1250, "currency": "USD", "createdAt": "2026-01-01T12:00:00Z" } | [Optional] |
| TC-002 | PAY-001, PAY-002, PAY-004, PAY-005, PAY-006, PAY-013 | Create payment with required parameters only | Positive | [High / Medium / Low] | Authorization: Bearer <token>; Content-Type: application/json; Idempotency-Key: 8–128 printable ASCII characters; body: { "sourceAccountId": "acct_demo_002", "destinationAccountId": "acct_demo_003", "amountMinor": 1200, "currency": "USD", } | 201; expected response: { "paymentId": "pay_demo_002", "status": "COMPLETED", "sourceAccountId": "acct_demo_002", "destinationAccountId": "acct_demo_003", "amountMinor": 1200, "currency": "USD", "createdAt": "2026-01-01T12:00:00Z" } | [Optional] |
| TC-003 | PAY-001, PAY-002, PAY-004, PAY-005, PAY-006, PAY-013 | Create payment with minimum amountMinor = 1 | Boundary | [High / Medium / Low] | Authorization: Bearer <token>; Content-Type: application/json; Idempotency-Key: 8–128 printable ASCII characters; body: { "sourceAccountId": "acct_demo_002", "destinationAccountId": "acct_demo_005", "amountMinor": 1, "currency": "USD", "reference": "demo-invoice-43" } | 201; expected response: { "paymentId": "pay_demo_003", "status": "COMPLETED", "sourceAccountId": "acct_demo_002", "destinationAccountId": "acct_demo_005", "amountMinor": 1, "currency": "USD", "createdAt": "2026-01-01T12:00:00Z" } | [Optional] |
| TC-004 | PAY-001, PAY-002, PAY-004, PAY-005, PAY-006, PAY-013 | Create payment with maximum amountMinor = 1000000 | Boundary | [High / Medium / Low] | Authorization: Bearer <token>; Content-Type: application/json; Idempotency-Key: 8–128 printable ASCII characters; body: { "sourceAccountId": "acct_demo_002", "destinationAccountId": "acct_demo_005", "amountMinor": 1000000, "currency": "USD", "reference": "demo-invoice-43" } | 201; expected response: { "paymentId": "pay_demo_003", "status": "COMPLETED", "sourceAccountId": "acct_demo_002", "destinationAccountId": "acct_demo_005", "amountMinor": 1000000, "currency": "USD", "createdAt": "2026-01-01T12:00:00Z" } | [Optional] |
| TC-005 | PAY-001, PAY-002, PAY-004, PAY-005, PAY-006, PAY-008, PAY-010, PAY-013 | Repeat identical POST request with same Idempotency-Key | Positive | [High / Medium / Low] | Same valid headers, Idempotency-Key, and payload on first and second POST; source acct_demo_001, destination acct_demo_002, amountMinor 1250, currency USD, reference demo-invoice-42 | First: 201; second: 200; same response body and paymentId pay_demo_001, status COMPLETED, createdAt 2026-01-01T12:00:00Z | [Optional] |
| TC-006 | [Not specified in notes] | POST without Authorization header | Negative | [High / Medium / Low] | Authorization omitted; otherwise valid POST | 401 + UNAUTHENTICATED | [Optional] |
| TC-007 | [Not specified in notes] | POST with empty Authorization header | Negative | [High / Medium / Low] | Authorization empty; otherwise valid POST | 400 + VALIDATION_ERROR | [Optional] |
| TC-008 | [Not specified in notes] | POST with non-Bearer authorization scheme | Negative | [High / Medium / Low] | Authorization scheme other than Bearer | 401 + UNAUTHENTICATED | [Optional] |
| TC-009 | [Not specified in notes] | POST with invalid Bearer token | Negative | [High / Medium / Low] | Invalid Bearer token | 401 + UNAUTHENTICATED | [Optional] |
| TC-010 | [Not specified in notes] | POST with token but without Bearer prefix | Negative | [High / Medium / Low] | Valid token, missing Bearer prefix | 401 + UNAUTHENTICATED | [Optional] |
| TC-011 | [Not specified in notes] | POST without Content-Type header | Negative | [High / Medium / Low] | Content-Type omitted | 400 + VALIDATION_ERROR | [Optional] |
| TC-012 | [Not specified in notes] | POST with empty Content-Type | Negative | [High / Medium / Low] | Content-Type empty | 400 + VALIDATION_ERROR | [Optional] |
| TC-013 | [Not specified in notes] | POST with Content-Type other than application/json | Negative | [High / Medium / Low] | Incorrect Content-Type | 400 + VALIDATION_ERROR | [Optional] |
| TC-014 | [Not specified in notes] | POST without Idempotency-Key | Negative | [High / Medium / Low] | Idempotency-Key omitted | 400 + VALIDATION_ERROR | [Optional] |
| TC-015 | [Not specified in notes] | POST with empty Idempotency-Key | Negative | [High / Medium / Low] | Idempotency-Key empty | 400 + VALIDATION_ERROR | [Optional] |
| TC-016 | [Not specified in notes] | POST with 1-character Idempotency-Key | Boundary | [High / Medium / Low] | Idempotency-Key length 1 | 400 + VALIDATION_ERROR | [Optional] |
| TC-017 | [Not specified in notes] | POST with 7-character Idempotency-Key | Boundary | [High / Medium / Low] | Idempotency-Key length 7 | 400 + VALIDATION_ERROR | [Optional] |
| TC-018 | [Not specified in notes] | POST with 129-character Idempotency-Key | Boundary | [High / Medium / Low] | Idempotency-Key length 129 | 400 + VALIDATION_ERROR | [Optional] |
| TC-019 | [Not specified in notes] | POST with 256-character Idempotency-Key | Boundary | [High / Medium / Low] | Idempotency-Key length 256 | 400 + VALIDATION_ERROR | [Optional] |
| TC-020 | [Not specified in notes] | POST with non-printable ASCII in otherwise valid-length key | Boundary | [High / Medium / Low] | Idempotency-Key has valid length but includes non-printable ASCII | 400 + VALIDATION_ERROR | [Optional] |
| TC-021 | [Not specified in notes] | POST with nonexistent sourceAccountId | Negative | [High / Medium / Low] | sourceAccountId does not exist | 404 + ACCOUNT_NOT_FOUND | [Optional] |
| TC-022 | [Not specified in notes] | POST with nonexistent destinationAccountId | Negative | [High / Medium / Low] | destinationAccountId does not exist | 404 + ACCOUNT_NOT_FOUND | [Optional] |
| TC-023 | [Not specified in notes] | POST with insufficient source funds | Negative | [High / Medium / Low] | sourceAccountId has insufficient balance for amountMinor | 422 + INSUFFICIENT_FUNDS | [Optional] |
| TC-024 | [Not specified in notes] | POST with identical source and destination accounts | Negative | [High / Medium / Low] | sourceAccountId = destinationAccountId | 403 + FORBIDDEN | [Optional] |
| TC-025 | [Not specified in notes] | POST with amountMinor = 0 | Boundary | [High / Medium / Low] | amountMinor = 0 | 400 + INVALID_AMOUNT | [Optional] |
| TC-026 | [Not specified in notes] | POST with amountMinor = 1000001 | Boundary | [High / Medium / Low] | amountMinor = 1000001 | 400 + INVALID_AMOUNT | [Optional] |
| TC-027 | [Not specified in notes] | POST with amountMinor = -10 | Boundary | [High / Medium / Low] | amountMinor = -10 | 400 + INVALID_AMOUNT | [Optional] |
| TC-028 | [Not specified in notes] | POST with amountMinor = ten | Boundary | [High / Medium / Low] | amountMinor = ten | 400 + INVALID_AMOUNT | [Optional] |
| TC-029 | [Not specified in notes] | POST with amountMinor = 0.01 | Boundary | [High / Medium / Low] | amountMinor = 0.01 | 400 + INVALID_AMOUNT | [Optional] |
| TC-030 | [Not specified in notes] | POST with currency CAD | Negative | [High / Medium / Low] | currency = CAD | 400 + VALIDATION_ERROR | [Optional] |
| TC-031 | [Not specified in notes] | POST with lowercase currency usd | Negative | [High / Medium / Low] | currency = usd | 400 + VALIDATION_ERROR | [Optional] |
| TC-032 | [Not specified in notes] | POST with 101-character reference | Boundary | [High / Medium / Low] | reference length 101 | 400 + VALIDATION_ERROR | [Optional] |
| TC-033 | [Not specified in notes] | POST with numeric reference 100 | Negative | [High / Medium / Low] | reference = 100 (number) | 400 + VALIDATION_ERROR | [Optional] |
| TC-034 | PAY-009 | POST reused Idempotency-Key with different valid data | Negative | [High / Medium / Low] | Same Idempotency-Key, different valid payload | 409 + IDEMPOTENCY_CONFLICT | [Optional] |
| TC-035 | PAY-009 | POST using another user’s Idempotency-Key and sourceAccountId | Negative | [High / Medium / Low] | Idempotency-Key of one user and sourceAccountId of another user | 409 + IDEMPOTENCY_CONFLICT | [Optional] |
| TC-036 | PAY-014 | POST while service unavailable | Negative | [High / Medium / Low] | POST service unavailable; otherwise correct request | 500 + INTERNAL_ERROR | [Optional] |
| TC-037 | [Not specified in notes] | GET existing payment | Positive | [High / Medium / Low] | Authorization: Bearer <token>; paymentId = pay_demo_001; no request body | 200; paymentId pay_demo_001, status COMPLETED, sourceAccountId acct_demo_001, destinationAccountId acct_demo_002, amountMinor 1250, currency USD, createdAt 2026-01-01T12:00:00Z | [Optional] |
| TC-038 | [Not specified in notes] | GET without Authorization header | Negative | [High / Medium / Low] | Authorization omitted | 401 + UNAUTHENTICATED | [Optional] |
| TC-039 | [Not specified in notes] | GET with empty Authorization header | Negative | [High / Medium / Low] | Authorization empty | 400 + VALIDATION_ERROR | [Optional] |
| TC-040 | [Not specified in notes] | GET with non-Bearer authorization scheme | Negative | [High / Medium / Low] | Scheme other than Bearer | 401 + UNAUTHENTICATED | [Optional] |
| TC-041 | [Not specified in notes] | GET with invalid Bearer token | Negative | [High / Medium / Low] | Invalid Bearer token | 401 + UNAUTHENTICATED | [Optional] |
| TC-042 | [Not specified in notes] | GET with token but without Bearer prefix | Negative | [High / Medium / Low] | Valid token, missing Bearer prefix | 401 + UNAUTHENTICATED | [Optional] |
| TC-043 | [Not specified in notes] | GET without paymentId path parameter | Negative | [High / Medium / Low] | paymentId omitted / empty path parameter | 400 + VALIDATION_ERROR | [Optional] |
| TC-044 | [Not specified in notes] | GET with invalid paymentId format | Negative | [High / Medium / Low] | Invalid paymentId format | 400 + VALIDATION_ERROR | [Optional] |
| TC-045 | [Not specified in notes] | GET with valid-format nonexistent paymentId | Negative | [High / Medium / Low] | Valid paymentId format, not in DB | 404 + PAYMENT_NOT_FOUND | [Optional] |
| TC-046 | PAY-014 | GET while service unavailable | Negative | [High / Medium / Low] | GET service unavailable; otherwise correct request | 500 + INTERNAL_ERROR | [Optional] |
| TC-047 | NFR-001 | Verify sensitive headers and Bearer token are absent from logs after POST and GET | Security | [High / Medium / Low] | After each POST and GET test call, inspect logs | Bearer token and sensitive request headers not visible in logs | [Optional] |
| TC-048 | NFR-002 | Concurrent identical POST payloads | Concurrency | [High / Medium / Low] | Submit the same POST payload concurrently multiple times | Only first processed payload works; remaining calls fail; inspect logs and DB records | [Optional] |
| TC-049 | NFR-003 | POST and GET load performance at 10 requests/second for 60 seconds | Performance | [High / Medium / Low] | 10 requests per second for 60 seconds, excluding startup; valid create and retrieve requests | At least 95% complete within 500 ms | [Optional] |

## 4. Detailed cases (optional)

Use this format if a scenario requires more detail than the inventory table.

### TC-001 Create payment with all parameters

- **Requirement(s):** PAY-001, PAY-002, PAY-004, PAY-005, PAY-006, PAY-013
- **Risk addressed:** [Risk]
- **Preconditions:** Authorization: Bearer <token>; Content-Type: application/json; Idempotency-Key: 8–128 printable ASCII characters; body: { "sourceAccountId": "acct_demo_001", "destinationAccountId": "acct_demo_002", "amountMinor": 1250, "currency": "USD", "reference": "demo-invoice-42" }
- **Request / action:** POST /payments

  ```json
{
		  "sourceAccountId": "acct_demo_001",
		  "destinationAccountId": "acct_demo_002",
		  "amountMinor": 1250,
		  "currency": "USD",
		  "reference": "demo-invoice-42"
		}
  ```
- **Expected HTTP status:** 201
- **Expected response / state changes:** 201; expected response: { "paymentId": "pay_demo_001", "status": "COMPLETED", "sourceAccountId": "acct_demo_001", "destinationAccountId": "acct_demo_002", "amountMinor": 1250, "currency": "USD", "createdAt": "2026-01-01T12:00:00Z" }
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-002 Create payment with required parameters only

- **Requirement(s):** PAY-001, PAY-002, PAY-004, PAY-005, PAY-006, PAY-013
- **Risk addressed:** [Risk]
- **Preconditions:** Authorization: Bearer <token>; Content-Type: application/json; Idempotency-Key: 8–128 printable ASCII characters; body: { "sourceAccountId": "acct_demo_002", "destinationAccountId": "acct_demo_003", "amountMinor": 1200, "currency": "USD", }
- **Request / action:** POST /payments

  ```json
{
		  "sourceAccountId": "acct_demo_002",
		  "destinationAccountId": "acct_demo_003",
		  "amountMinor": 1200,
		  "currency": "USD",
		}
  ```
- **Expected HTTP status:** 201
- **Expected response / state changes:** 201; expected response: { "paymentId": "pay_demo_002", "status": "COMPLETED", "sourceAccountId": "acct_demo_002", "destinationAccountId": "acct_demo_003", "amountMinor": 1200, "currency": "USD", "createdAt": "2026-01-01T12:00:00Z" }
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-003 Create payment with minimum amountMinor = 1

- **Requirement(s):** PAY-001, PAY-002, PAY-004, PAY-005, PAY-006, PAY-013
- **Risk addressed:** [Risk]
- **Preconditions:** Authorization: Bearer <token>; Content-Type: application/json; Idempotency-Key: 8–128 printable ASCII characters; body: { "sourceAccountId": "acct_demo_002", "destinationAccountId": "acct_demo_005", "amountMinor": 1, "currency": "USD", "reference": "demo-invoice-43" }
- **Request / action:** POST /payments

  ```json
{
		  "sourceAccountId": "acct_demo_002",
		  "destinationAccountId": "acct_demo_005",
		  "amountMinor": 1,
		  "currency": "USD",
		  "reference": "demo-invoice-43"
		}
  ```
- **Expected HTTP status:** 201
- **Expected response / state changes:** 201; expected response: { "paymentId": "pay_demo_003", "status": "COMPLETED", "sourceAccountId": "acct_demo_002", "destinationAccountId": "acct_demo_005", "amountMinor": 1, "currency": "USD", "createdAt": "2026-01-01T12:00:00Z" }
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-004 Create payment with maximum amountMinor = 1000000

- **Requirement(s):** PAY-001, PAY-002, PAY-004, PAY-005, PAY-006, PAY-013
- **Risk addressed:** [Risk]
- **Preconditions:** Authorization: Bearer <token>; Content-Type: application/json; Idempotency-Key: 8–128 printable ASCII characters; body: { "sourceAccountId": "acct_demo_002", "destinationAccountId": "acct_demo_005", "amountMinor": 1000000, "currency": "USD", "reference": "demo-invoice-43" }
- **Request / action:** POST /payments

  ```json
{
		  "sourceAccountId": "acct_demo_002",
		  "destinationAccountId": "acct_demo_005",
		  "amountMinor": 1000000,
		  "currency": "USD",
		  "reference": "demo-invoice-43"
		}
  ```
- **Expected HTTP status:** 201
- **Expected response / state changes:** 201; expected response: { "paymentId": "pay_demo_003", "status": "COMPLETED", "sourceAccountId": "acct_demo_002", "destinationAccountId": "acct_demo_005", "amountMinor": 1000000, "currency": "USD", "createdAt": "2026-01-01T12:00:00Z" }
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-005 Repeat identical POST request with same Idempotency-Key

- **Requirement(s):** PAY-001, PAY-002, PAY-004, PAY-005, PAY-006, PAY-008, PAY-010, PAY-013
- **Risk addressed:** [Risk]
- **Preconditions:** Same valid headers, Idempotency-Key, and payload on first and second POST; source acct_demo_001, destination acct_demo_002, amountMinor 1250, currency USD, reference demo-invoice-42
- **Request / action:** POST /payments twice, identical inputs
- **Expected HTTP status:** 201
- **Expected response / state changes:** First: 201; second: 200; same response body and paymentId pay_demo_001, status COMPLETED, createdAt 2026-01-01T12:00:00Z
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-006 POST without Authorization header

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Authorization omitted; otherwise valid POST
- **Request / action:** POST /payments
- **Expected HTTP status:** 401
- **Expected response / state changes:** 401 + UNAUTHENTICATED
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-007 POST with empty Authorization header

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Authorization empty; otherwise valid POST
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-008 POST with non-Bearer authorization scheme

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Authorization scheme other than Bearer
- **Request / action:** POST /payments
- **Expected HTTP status:** 401
- **Expected response / state changes:** 401 + UNAUTHENTICATED
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-009 POST with invalid Bearer token

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Invalid Bearer token
- **Request / action:** POST /payments
- **Expected HTTP status:** 401
- **Expected response / state changes:** 401 + UNAUTHENTICATED
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-010 POST with token but without Bearer prefix

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Valid token, missing Bearer prefix
- **Request / action:** POST /payments
- **Expected HTTP status:** 401
- **Expected response / state changes:** 401 + UNAUTHENTICATED
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-011 POST without Content-Type header

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Content-Type omitted
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-012 POST with empty Content-Type

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Content-Type empty
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-013 POST with Content-Type other than application/json

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Incorrect Content-Type
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-014 POST without Idempotency-Key

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Idempotency-Key omitted
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-015 POST with empty Idempotency-Key

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Idempotency-Key empty
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-016 POST with 1-character Idempotency-Key

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Idempotency-Key length 1
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-017 POST with 7-character Idempotency-Key

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Idempotency-Key length 7
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-018 POST with 129-character Idempotency-Key

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Idempotency-Key length 129
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-019 POST with 256-character Idempotency-Key

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Idempotency-Key length 256
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-020 POST with non-printable ASCII in otherwise valid-length key

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Idempotency-Key has valid length but includes non-printable ASCII
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-021 POST with nonexistent sourceAccountId

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** sourceAccountId does not exist
- **Request / action:** POST /payments
- **Expected HTTP status:** 404
- **Expected response / state changes:** 404 + ACCOUNT_NOT_FOUND
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-022 POST with nonexistent destinationAccountId

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** destinationAccountId does not exist
- **Request / action:** POST /payments
- **Expected HTTP status:** 404
- **Expected response / state changes:** 404 + ACCOUNT_NOT_FOUND
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-023 POST with insufficient source funds

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** sourceAccountId has insufficient balance for amountMinor
- **Request / action:** POST /payments
- **Expected HTTP status:** 422
- **Expected response / state changes:** 422 + INSUFFICIENT_FUNDS
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-024 POST with identical source and destination accounts

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** sourceAccountId = destinationAccountId
- **Request / action:** POST /payments
- **Expected HTTP status:** 403
- **Expected response / state changes:** 403 + FORBIDDEN
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-025 POST with amountMinor = 0

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** amountMinor = 0
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + INVALID_AMOUNT
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-026 POST with amountMinor = 1000001

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** amountMinor = 1000001
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + INVALID_AMOUNT
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-027 POST with amountMinor = -10

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** amountMinor = -10
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + INVALID_AMOUNT
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-028 POST with amountMinor = ten

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** amountMinor = ten
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + INVALID_AMOUNT
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-029 POST with amountMinor = 0.01

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** amountMinor = 0.01
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + INVALID_AMOUNT
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-030 POST with currency CAD

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** currency = CAD
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-031 POST with lowercase currency usd

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** currency = usd
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-032 POST with 101-character reference

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** reference length 101
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-033 POST with numeric reference 100

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** reference = 100 (number)
- **Request / action:** POST /payments
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-034 POST reused Idempotency-Key with different valid data

- **Requirement(s):** PAY-009
- **Risk addressed:** [Risk]
- **Preconditions:** Same Idempotency-Key, different valid payload
- **Request / action:** POST /payments
- **Expected HTTP status:** 409
- **Expected response / state changes:** 409 + IDEMPOTENCY_CONFLICT
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-035 POST using another user’s Idempotency-Key and sourceAccountId

- **Requirement(s):** PAY-009
- **Risk addressed:** [Risk]
- **Preconditions:** Idempotency-Key of one user and sourceAccountId of another user
- **Request / action:** POST /payments
- **Expected HTTP status:** 409
- **Expected response / state changes:** 409 + IDEMPOTENCY_CONFLICT
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-036 POST while service unavailable

- **Requirement(s):** PAY-014
- **Risk addressed:** [Risk]
- **Preconditions:** POST service unavailable; otherwise correct request
- **Request / action:** POST /payments
- **Expected HTTP status:** 500
- **Expected response / state changes:** 500 + INTERNAL_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-037 GET existing payment

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Authorization: Bearer <token>; paymentId = pay_demo_001; no request body
- **Request / action:** GET /payments/{paymentId}
- **Expected HTTP status:** 200
- **Expected response / state changes:** 200; paymentId pay_demo_001, status COMPLETED, sourceAccountId acct_demo_001, destinationAccountId acct_demo_002, amountMinor 1250, currency USD, createdAt 2026-01-01T12:00:00Z
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-038 GET without Authorization header

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Authorization omitted
- **Request / action:** GET /payments/{paymentId}
- **Expected HTTP status:** 401
- **Expected response / state changes:** 401 + UNAUTHENTICATED
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-039 GET with empty Authorization header

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Authorization empty
- **Request / action:** GET /payments/{paymentId}
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-040 GET with non-Bearer authorization scheme

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Scheme other than Bearer
- **Request / action:** GET /payments/{paymentId}
- **Expected HTTP status:** 401
- **Expected response / state changes:** 401 + UNAUTHENTICATED
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-041 GET with invalid Bearer token

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Invalid Bearer token
- **Request / action:** GET /payments/{paymentId}
- **Expected HTTP status:** 401
- **Expected response / state changes:** 401 + UNAUTHENTICATED
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-042 GET with token but without Bearer prefix

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Valid token, missing Bearer prefix
- **Request / action:** GET /payments/{paymentId}
- **Expected HTTP status:** 401
- **Expected response / state changes:** 401 + UNAUTHENTICATED
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-043 GET without paymentId path parameter

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** paymentId omitted / empty path parameter
- **Request / action:** GET /payments/{paymentId}
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-044 GET with invalid paymentId format

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Invalid paymentId format
- **Request / action:** GET /payments/{paymentId}
- **Expected HTTP status:** 400
- **Expected response / state changes:** 400 + VALIDATION_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-045 GET with valid-format nonexistent paymentId

- **Requirement(s):** [IDs not specified in notes]
- **Risk addressed:** [Risk]
- **Preconditions:** Valid paymentId format, not in DB
- **Request / action:** GET /payments/{paymentId}
- **Expected HTTP status:** 404
- **Expected response / state changes:** 404 + PAYMENT_NOT_FOUND
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-046 GET while service unavailable

- **Requirement(s):** PAY-014
- **Risk addressed:** [Risk]
- **Preconditions:** GET service unavailable; otherwise correct request
- **Request / action:** GET /payments/{paymentId}
- **Expected HTTP status:** 500
- **Expected response / state changes:** 500 + INTERNAL_ERROR
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-047 Verify sensitive headers and Bearer token are absent from logs after POST and GET

- **Requirement(s):** NFR-001
- **Risk addressed:** [Risk]
- **Preconditions:** After each POST and GET test call, inspect logs
- **Request / action:** Inspect logs following POST and GET calls
- **Expected HTTP status:** [Status not specified]
- **Expected response / state changes:** Bearer token and sensitive request headers not visible in logs
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-048 Concurrent identical POST payloads

- **Requirement(s):** NFR-002
- **Risk addressed:** [Risk]
- **Preconditions:** Submit the same POST payload concurrently multiple times
- **Request / action:** Concurrent POST /payments requests
- **Expected HTTP status:** [Status not specified]
- **Expected response / state changes:** Only first processed payload works; remaining calls fail; inspect logs and DB records
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

### TC-049 POST and GET load performance at 10 requests/second for 60 seconds

- **Requirement(s):** NFR-003
- **Risk addressed:** [Risk]
- **Preconditions:** 10 requests per second for 60 seconds, excluding startup; valid create and retrieve requests
- **Request / action:** Load test POST /payments and GET /payments/{paymentId}
- **Expected HTTP status:** 500
- **Expected response / state changes:** At least 95% complete within 500 ms
- **Cleanup / isolation:** [Reset steps]
- **Questions:** [Unspecified behavior, if any]

## 5. Requirement coverage checklist

Mark only after independently creating and mapping scenarios. An unchecked requirement is not automatically a gap until reviewed.

### Functional

- [x] PAY-001
- [x] PAY-002
- [ ] PAY-003
- [x] PAY-004
- [x] PAY-005
- [x] PAY-006
- [ ] PAY-007
- [x] PAY-008
- [x] PAY-009
- [x] PAY-010
- [ ] PAY-011
- [ ] PAY-012
- [x] PAY-013
- [x] PAY-014

### Non-functional

- [x] NFR-001
- [x] NFR-002
- [x] NFR-003
- [ ] NFR-004
- [ ] NFR-005
- [ ] NFR-006

## 6. Open questions and specification ambiguities

| Question ID | Related requirement | Question / ambiguity | Impact on testing | Resolution (leave blank until clarified) |
| --- | --- | --- | --- | --- |
| [Q-001] | [ID] | [Your question] | [Impact] | [Pending] |

## 7. Baseline completion record

- **Total scenarios authored:** 49 (individual cases transcribed from `notes`)
- **Total time spent:** [360 Minutes]
- **Requirements with at least one mapped scenario:** 13 / 20 (explicit mappings only)
- **Known gaps / deferred risks:** [List]
- **Frozen baseline commit:** [SHA]
- **Author confirmation:** [I completed this baseline independently before viewing AI-generated scenarios.]

**Next step after freezing:** Run the AI scenario generation using the same approved requirements and preserve the raw output separately. Do not retroactively edit this baseline.
