# AI-Generated Payment API Test Scenarios

**Status:** AI-generated candidate suite, not reviewed or executed  
**Reference:** Approved fictional `payment-api-requirements.md` v1.0 (PAY-001..PAY-014; NFR-001..NFR-006)  
**Generated:** 2026-12-29  
**Method:** Generated from the requirements available in the conversation, without reading or using Daniel's independently committed human baseline.  
**Tool:** Microsoft Copilot (model/version not independently recorded)  
**Evidence classification:** AI proposal; outcomes and coverage are not validated test results.

## Scope and conventions

- Synthetic accounts and tokens only; no real payments.
- Each test uses fresh state or documented fixture reset unless intentionally testing replay.
- All requests include a valid token, JSON content type, valid account pair, USD, sufficient balance and unique idempotency key **unless the scenario changes one of these**.
- For stateful assertions, verify both balances and payment record count through controlled test fixtures or internal test hooks, not necessarily through the two public endpoints.
- The expected results below are derived from the fictional requirements. Where behavior is not defined precisely, the case is flagged for clarification rather than treated as a confirmed assertion.

## Candidate test inventory

| ID | Requirement(s) | Type | Priority | Scenario / setup | Expected result |
| --- | --- | --- | --- | --- | --- |
| `AI-TC-001` | PAY-001,PAY-002,PAY-013 | Positive | High | Valid token; owned source with balance >= 1250; distinct existing destination; unique key; amountMinor=1250 USD | POST /payments returns 201, COMPLETED payment with required fields and UTC createdAt; source -1250 and destination +1250; exactly one record |
| `AI-TC-002` | PAY-007,PAY-013 | Positive | High | Previously created payment; owner token | GET /payments/{id} returns 200 and fields matching creation record |
| `AI-TC-003` | PAY-007 | Negative | High | Unknown payment ID; valid token | GET returns 404 PAYMENT_NOT_FOUND |
| `AI-TC-004` | PAY-007,NFR-001 | Security | High | Payment belongs to another client; valid token | GET returns 404 without exposing record |
| `AI-TC-005` | PAY-004 | Boundary | High | amountMinor=1; sufficient balance | POST succeeds with 201 and exact one-minor-unit transfer |
| `AI-TC-006` | PAY-004 | Boundary | High | amountMinor=1000000; sufficient balance | POST succeeds with 201 and exact transfer |
| `AI-TC-007` | PAY-004,PAY-012 | Boundary | High | amountMinor=0 or -1, distinct keys | Each POST returns 400 with validation error; no transfer |
| `AI-TC-008` | PAY-004,PAY-012 | Boundary | High | amountMinor=1000001 | POST returns 400; no transfer |
| `AI-TC-009` | PAY-004,PAY-012 | Negative | High | amountMinor as 1.5, "1250", true, null, or omitted | Each POST returns 400; no transfer |
| `AI-TC-010` | PAY-005 | Positive | High | currency=USD | POST accepts supported currency when other fields valid |
| `AI-TC-011` | PAY-005,PAY-012 | Negative | High | currency=EUR, usd, null, or omitted | Each POST returns 400; no transfer |
| `AI-TC-012` | PAY-006 | Negative | High | sourceAccountId equals destinationAccountId | POST rejected with 400 validation error; no transfer |
| `AI-TC-013` | PAY-006 | Negative | High | Nonexistent source or destination account | POST returns 404 ACCOUNT_NOT_FOUND; no transfer |
| `AI-TC-014` | PAY-003 | Negative | High | Owned source balance lower than requested amount | POST returns 422 INSUFFICIENT_FUNDS; no balance change or completed payment |
| `AI-TC-015` | PAY-008 | Idempotency | High | Same client, same key, identical payload submitted sequentially | First 201, replay 200; same payment ID; one transfer only |
| `AI-TC-016` | PAY-009 | Idempotency | High | Same client and key; change amountMinor or destination on replay | Replay 409 IDEMPOTENCY_CONFLICT; no second transfer |
| `AI-TC-017` | PAY-010,NFR-002 | Concurrency | High | Two simultaneous identical POSTs, same client and key | At most one payment and one transfer; response status of losing in-flight request requires clarification |
| `AI-TC-018` | PAY-002,NFR-002 | Concurrency | High | Two simultaneous distinct-key payments from source whose balance funds only one | At most one completed payment; balances never negative or partially updated; exact rejection status not specified |
| `AI-TC-019` | PAY-011 | Security | High | Authorization header missing, malformed, invalid, or expired | Each request returns 401 UNAUTHENTICATED; no state change |
| `AI-TC-020` | PAY-011 | Security | High | Valid client token; source account owned by another client | POST returns 403 FORBIDDEN; no transfer |
| `AI-TC-021` | PAY-012,NFR-004 | Contract | Medium | Invalid request with known validation failure | JSON error contains stable code, human-readable message, opaque requestId; no stack trace |
| `AI-TC-022` | PAY-013 | Contract | Medium | Successful create and retrieve | Response includes paymentId,status,sourceAccountId,destinationAccountId,amountMinor,currency,createdAt; UTC ISO 8601 |
| `AI-TC-023` | PAY-014,NFR-006 | Failure | High | Inject failure after debit is staged but before atomic commit | Neither account balance changes and no completed payment remains |
| `AI-TC-024` | PAY-014 | Recovery | High | After simulated pre-commit failure, retry request | Retry is treated as fresh if no completed idempotency record exists; final result depends on failure removal |
| `AI-TC-025` | NFR-001 | Security | High | Execute authenticated operations and inspect sanitized logs | Bearer tokens and sensitive auth headers absent from logs |
| `AI-TC-026` | NFR-003 | Performance | Medium | Controlled local service; 10 requests/sec for 60 sec after startup | At least 95% of valid create and retrieve requests complete within 500 ms; measure actual latency |
| `AI-TC-027` | NFR-005 | Isolation | High | Run same test suite twice with reset fixtures | Account balances, payment IDs and idempotency records isolated/reset; no cross-run interference |
| `AI-TC-028` | NFR-004 | Observability | Medium | Make request and inspect response and sanitized logs | Opaque requestId can be correlated with corresponding log entry |
| `AI-TC-029` | PAY-001,PAY-012 | Negative | Medium | Missing sourceAccountId or destinationAccountId | POST returns 400 JSON validation error; no transfer |
| `AI-TC-030` | PAY-001,PAY-012 | Boundary | Medium | reference length 100 then 101 characters | 100 accepted; 101 rejected with 400; all other fields valid |
| `AI-TC-031` | PAY-008,PAY-009 | Idempotency | Medium | Same key/client; identical fields but changed reference | If reference differs, 409; omitted versus empty reference are not equivalent |
| `AI-TC-032` | PAY-008 | Idempotency | Medium | Same idempotency key used by two different authenticated clients | Keys scoped per client; no cross-client replay of payment records |
| `AI-TC-033` | PAY-001 | Boundary | Medium | Idempotency-Key 7, 8, 128, 129 printable ASCII characters | 8 and 128 accepted; 7 and 129 rejected; exact error code for invalid header unspecified |
| `AI-TC-034` | PAY-001 | Negative | Medium | Idempotency-Key absent or contains nonprintable characters | Request rejected; exact HTTP status and error code require clarification |
| `AI-TC-035` | PAY-012 | Failure | Medium | Inject unexpected internal exception | 500 INTERNAL_ERROR with sanitized JSON error and requestId; no credential disclosure |

## Requirement traceability (candidate mappings)

The table above proposes coverage across all 14 functional and 6 non-functional requirement IDs. **A mapping is not proof of coverage**: each case still requires review for correctness, completeness, testability and redundant assertions.

## Ambiguities and review questions

1. **Concurrent idempotent calls:** PAY-010 defines at-most-once effects but not whether a concurrent duplicate waits, receives 200, or gets a transient conflict. Do not assert a specific status until clarified.
2. **Distinct-key insufficient balance race:** PAY-002 and NFR-002 imply atomic balance handling; the exact rejected response under contention is not explicit.
3. **Invalid idempotency header:** The header length/character rules are specified, but the exact HTTP status and error code are not.
4. **Validation errors:** The contract permits `VALIDATION_ERROR` or `INVALID_AMOUNT`; agree a stable mapping before strict code assertions.
5. **Simulated failure controls:** A test-only failure-injection mechanism and safe state-inspection interface must be specified before executing rollback tests.
6. **Performance setup:** Define valid create/retrieve mix, dataset, hardware, warm-up, and measurement method before interpreting the 95%/500 ms target.
7. **Error request ID:** NFR-004 says responses contain an ID, while the successful response example omits it. Clarify whether success uses a header, body field, or both.
8. **Reference and payload normalization:** The specification says omitted and empty `reference` differ; clarify whitespace and field-order normalization if needed.
9. **Unknown account vs ownership:** Clarify precedence if a supplied source ID is both unknown and not owned by the caller.

## Suggested review dispositions

For each AI case, record one of **Accept / Revise / Reject / Clarify**, the reason, linked requirement/risk, and whether it overlaps the human baseline. Do this **only after this generated artifact is committed and frozen**. Do not silently edit the original AI output.

## Experiment limitations

- These are proposed scenarios, not executable test code.
- The model did not observe an implementation or execute tests.
- Scenario count does not measure quality or defect-detection effectiveness.
- Generation duration and review effort have not been measured in a controlled comparison.
- Some scenarios require controlled internal state inspection or fault injection.

## Next step

Commit this file unchanged, record its commit SHA, then provide the frozen human baseline for a separate comparison and evaluation document. Preserve both original artifacts.
