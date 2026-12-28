# Payment Transaction API: Requirements Specification

**Version:** 1.0 (draft for review)  
**Status:** Proposed, not implemented  
**Context:** Fictional, independently designed reference system for an AI-assisted test-design experiment  
**Owner:** Daniel Georgescu (portfolio project)

## 1. Purpose and boundaries

Define a deliberately small payment API whose behavior is precise enough to support independently authored human test scenarios and later AI-generated scenarios. This is a **simulation**: no real money, payment processor, customer information, or banking connection is involved. All identifiers, accounts, and amounts are synthetic.

The first iteration supports creating a payment and retrieving its status. It does not support refunds, cancellation, settlement, currency conversion, or a real ledger.

## 2. Actors and assumptions

- A client submits requests using a valid bearer token associated with a synthetic account.
- The service owns synthetic account balances and payment records.
- Monetary values are represented as **integer minor units** (for example, 1250 means 12.50 in a currency with two decimal places), never binary floating point.
- Version 1 supports only `USD` and two-decimal minor units.
- All API responses use JSON. Timestamps use UTC ISO 8601 format.
- The initial implementation may be synchronous and local; no external payment provider is required.

## 3. API contract

### 3.1 Create payment

`POST /payments`

Headers:

- `Authorization: Bearer <token>` (required)
- `Content-Type: application/json` (required)
- `Idempotency-Key: <client-generated key>` (required; 8–128 printable ASCII characters)

Request body:

```json
{
  "sourceAccountId": "acct_demo_001",
  "destinationAccountId": "acct_demo_002",
  "amountMinor": 1250,
  "currency": "USD",
  "reference": "demo-invoice-42"
}
```

Fields:

| Field | Required | Rules |
| --- | --- | --- |
| `sourceAccountId` | Yes | Nonempty synthetic account identifier owned by the authenticated client |
| `destinationAccountId` | Yes | Nonempty existing synthetic account identifier, different from source |
| `amountMinor` | Yes | JSON integer from 1 to 1,000,000 inclusive |
| `currency` | Yes | Exactly `USD` in v1 |
| `reference` | No | String, maximum 100 characters |

On a successful new request, respond `201 Created` with:

```json
{
  "paymentId": "pay_demo_001",
  "status": "COMPLETED",
  "sourceAccountId": "acct_demo_001",
  "destinationAccountId": "acct_demo_002",
  "amountMinor": 1250,
  "currency": "USD",
  "createdAt": "2026-01-01T12:00:00Z"
}
```

The sample values are illustrative, not observed system output.

### 3.2 Retrieve payment

`GET /payments/{paymentId}`

Header: `Authorization: Bearer <token>` (required)

For a payment accessible to the caller, respond `200 OK` with the same response schema as above. A nonexistent or inaccessible identifier returns `404 Not Found` to avoid disclosing another account's records.

### 3.3 Error format

All documented failures use:

```json
{
  "error": {
    "code": "INVALID_AMOUNT",
    "message": "amountMinor must be between 1 and 1000000",
    "requestId": "req_demo_001"
  }
}
```

`message` is human-readable and must not contain credentials or internal stack traces. `requestId` is an opaque correlation identifier.

## 4. Functional requirements

| ID | Priority | Requirement |
| --- | --- | --- |
| PAY-001 | High | An authenticated client can create a payment from an account it owns to a different existing synthetic account. |
| PAY-002 | High | A valid request with sufficient source balance atomically debits the source, credits the destination, and records one `COMPLETED` payment. |
| PAY-003 | High | If the source balance is insufficient, the request fails without changing balances or creating a completed payment. |
| PAY-004 | High | Amount must be a JSON integer within the inclusive range 1–1,000,000 minor units; booleans, strings, decimals, zero and negative amounts are invalid. |
| PAY-005 | High | Currency must equal `USD`; unsupported or missing currency is rejected. |
| PAY-006 | High | Source and destination accounts must exist and must differ. |
| PAY-007 | High | An authenticated client can retrieve its accessible payment by ID; unknown or inaccessible IDs yield 404. |
| PAY-008 | High | The same authenticated client, idempotency key and semantically identical request must not create a second payment; repeat requests return the original payment with HTTP 200. |
| PAY-009 | High | Reusing an idempotency key with a different request payload for the same client returns 409 without creating a payment. |
| PAY-010 | High | Concurrent requests using the same client and idempotency key result in at most one payment and one balance transfer. |
| PAY-011 | High | Missing, invalid or expired bearer credentials return 401; a valid caller attempting to pay from an account it does not own returns 403. |
| PAY-012 | Medium | Invalid requests produce documented JSON error objects with a stable error code and request ID. |
| PAY-013 | Medium | Successful payment creation and retrieval include the fields shown in the response schema and UTC timestamps. |
| PAY-014 | High | No partial debit/credit may remain if a transaction fails before commit. |

## 5. Error and status mapping

| Condition | HTTP status | Error code |
| --- | --- | --- |
| New successful payment | 201 | Not applicable |
| Idempotent replay of same request | 200 | Not applicable |
| Successful retrieval | 200 | Not applicable |
| Invalid body, missing required field, invalid amount or currency | 400 | `VALIDATION_ERROR` (or specific `INVALID_AMOUNT`) |
| Missing/invalid/expired authentication | 401 | `UNAUTHENTICATED` |
| Source account not owned by caller | 403 | `FORBIDDEN` |
| Unknown or inaccessible payment ID | 404 | `PAYMENT_NOT_FOUND` |
| Unknown source or destination account | 404 | `ACCOUNT_NOT_FOUND` |
| Insufficient source balance | 422 | `INSUFFICIENT_FUNDS` |
| Conflicting idempotency-key reuse | 409 | `IDEMPOTENCY_CONFLICT` |
| Unexpected internal failure | 500 | `INTERNAL_ERROR` |

## 6. Non-functional and operational requirements

| ID | Priority | Requirement |
| --- | --- | --- |
| NFR-001 | High | The system must prevent unauthorized access to payment records and avoid logging bearer tokens or sensitive request headers. |
| NFR-002 | High | Payment state and balances remain consistent under concurrent requests; the implementation must support deterministic verification of this property. |
| NFR-003 | Medium | For local demonstration, at least 95% of valid create and retrieve requests should complete within 500 ms at a controlled load of 10 requests/second for 60 seconds, excluding startup. This is a proposed portfolio target, not a measured result. |
| NFR-004 | Medium | Responses contain an opaque request ID that can be correlated with sanitized logs. |
| NFR-005 | High | Test fixtures must reset or isolate accounts, balances, payments and idempotency records between runs. |
| NFR-006 | Medium | An implementation must document how simulated failures are injected and how no-partial-transfer behavior is verified. |

## 7. Idempotency and state model

- Scope idempotency keys by authenticated client identity.
- Retain completed key-to-request mappings for the duration of a test run; a production retention policy is out of scope.
- Compare normalized request fields for replay decisions; optional omitted `reference` and empty `reference` are **not** considered equivalent in v1.
- `COMPLETED` is the only persisted successful payment status in v1. Failed validation or business-rule requests return errors and do not create a payment record.
- If a simulated failure occurs before the atomic commit, the transaction must leave both balances unchanged. A retry after such a failure is treated as a fresh attempt unless a completed idempotency record exists.

## 8. Test data and experiment controls

Use synthetic accounts with documented starting balances. Record each experiment's specification version, human baseline scenarios, AI prompt and raw response, reviewer dispositions, time spent, and final traceability. **Do not generate the human baseline with AI**; the baseline must be written independently before AI output is viewed.

## 9. Open questions for architectural review

These are deliberately outside v1 unless explicitly approved:

1. Should payment processing become asynchronous with `PENDING` and `FAILED` states?
2. What production retention period would apply to idempotency keys?
3. Should partial outages return 503 and `Retry-After` rather than 500?
4. Should authorization cover destination account restrictions or payment limits by user role?
5. Should rate limiting and fraud checks be introduced in a later iteration?

Document decisions before changing the contract. Do not silently add expected behavior to test scenarios.

## 10. Acceptance and next step

**Status:** Draft for Daniel's review. After approval, freeze as version 1.0 for the first human-vs-AI test-design experiment. Next, Daniel independently drafts `baseline-payment-test-cases.md` using these requirement IDs. Only after that baseline is recorded should an AI-generated scenario set be created.
