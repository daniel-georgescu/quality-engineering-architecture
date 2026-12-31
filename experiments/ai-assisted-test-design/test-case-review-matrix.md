# Payment API Test Case Review Matrix: Approved Group Decisions

**Status:** Group-level decisions approved; case-level adjudication and implementation selection remain open.  
**Scope:** Fictional Payment API v1.0 and subsequent explicitly agreed contract clarifications.  
**Evidence:** Frozen human baseline (49 entries) and AI-generated suite (35 entries) must remain unchanged.

## 1. Group decision register

| Group | Area | Consolidated objective(s) | Disposition | Decision and constraints |
| --- | --- | --- | --- | --- |
| G01 | Payment creation | PAY-CT-001,002,003 | Include | Black-box response assertions; no balance inspection |
| G02 | Valid amount boundaries | PAY-CT-004,005 | Include | Minimum 1 and maximum 1000000 |
| G03 | Invalid amounts | PAY-CT-006 | Include | Eight parameterized variations |
| G04 | Currency | PAY-CT-007 | Include | Five invalid variations; USD covered by PAY-CT-001 |
| G05 | Accounts and funds | PAY-CT-008,009,010 | Include | Same-account 400 VALIDATION_ERROR; known insufficient-funds fixture needed |
| G06 | Authentication and authorization | PAY-CT-011,012,013 | Include | Empty Authorization 401 UNAUTHENTICATED |
| G07 | Content-Type | PAY-CT-014 | Include | Missing/empty/unsupported: 415 UNSUPPORTED_MEDIA_TYPE |
| G08 | Idempotency key format | PAY-CT-015,016 | Include | 8–128 printable ASCII; invalid 400; transport rejection noted |
| G09 | Idempotency behavior | PAY-CT-017,018,019,020 | Include | Client-scoped; replay 200; conflict 409 |
| G10 | Payment retrieval | PAY-CT-021,022,024 | Include | PAY-CT-023 deferred until identifier format specified |
| G11 | Reference validation | PAY-CT-025,026 | Include | Omitted/empty/1–100 accepted; null/non-string/>100 rejected |
| G12 | Errors and correlation | PAY-CT-027,028 | Include | Error body error.requestId; success X-Request-ID header |
| G13 | Failure and rollback | PAY-CT-029, AI-TC-023,024,035, TC-036,046 | Defer | Requires reproducible failures/internal verification |
| G14 | Concurrency | PAY-CT-030 | Conditional | Same-key response IDs observable; cannot prove internal at-most-once effects; PAY-CT-031 deferred |
| G15 | Sensitive logging | SEC-CT-001 | Defer | Log access unavailable; response secrecy covered G12 |
| G16 | Performance | PERF-CT-001 | Defer | Controlled API needed; 10 rps, 60 s, 95% under 500 ms |
| G17 | Data isolation | DATA-CT-001 | Architecture prerequisite | Independent deterministic fixtures; no extra public endpoints |

## 2. Contract clarifications approved during review

- Identical source and destination accounts: `400 VALIDATION_ERROR`.
- Empty Authorization header on POST and GET: `401 UNAUTHENTICATED`.
- Missing, empty or unsupported Content-Type on POST: `415 UNSUPPORTED_MEDIA_TYPE`.
- Invalid/missing Idempotency-Key: `400 VALIDATION_ERROR` when the request reaches application validation; clients or HTTP servers may reject prohibited control characters earlier.
- Optional `reference`: omitted or empty string is accepted; strings up to 100 characters accepted; `null`, numbers, booleans and strings over 100 characters rejected with `400 VALIDATION_ERROR`.
- Errors contain `error.code`, `error.message`, and `error.requestId`; successful responses include an opaque nonempty `X-Request-ID` header.
- Idempotency keys are scoped per authenticated client; authorization and key-conflict checks are separate objectives.

**Documentation note:** These are agreed amendments to the fictional contract. The frozen v1.0 specification and original test-design artifacts should not be silently rewritten. Record amendments in a versioned addendum or ADR before implementation.

## 3. Test architecture decisions

1. Initial functional tests use only `POST /payments` and `GET /payments/{paymentId}` for behavioral assertions.
2. No extra public endpoints are introduced solely to inspect balances, payment records, logs, or inject faults.
3. A successful API response does not independently prove atomic debit/credit or rollback. Those remain identified coverage gaps.
4. Each test must receive independently provisioned synthetic accounts, credentials, balances and unique identifiers. Tests must be deterministic and safe to rerun or parallelize.
5. Test data preparation is separate from API validation. Provisioning can use authorized database seed scripts, fixtures, or test-environment interfaces, depending on the eventual implementation.
6. **Implementation prerequisite:** An agreed provisioning/reset mechanism must exist before executing stateful tests. Unique idempotency keys alone do not restore account balances.
7. Controlled failure injection, log inspection, and performance testing are deferred until suitable access and a controlled environment exist.

## 4. Consolidated test inventory and implementation status

The group review identified **27 included functional/contract objectives** (`PAY-CT-001` through `PAY-CT-028`, except `PAY-CT-023`), plus **PAY-CT-030** as conditional. This is a planning inventory, not a promise to implement every objective immediately. Some are parameterized and some reuse existing assertions.

- **Included for prioritization:** PAY-CT-001–022, PAY-CT-024–028.
- **Conditional:** PAY-CT-030, pending precise concurrent response expectations and reproducible fixtures.
- **Deferred:** PAY-CT-023, PAY-CT-029, PAY-CT-031, SEC-CT-001, PERF-CT-001.
- **Architecture prerequisite, not a standalone black-box test:** DATA-CT-001.

## 5. Remaining review work

- [ ] Record per-case disposition for all 49 human and 35 AI original entries, with requirement mapping and rationale.
- [ ] Review the mapping for exact overlap versus merely shared testing theme.
- [ ] Publish a versioned Payment API contract addendum for the agreed status codes and field rules.
- [ ] Select approximately 15–20 high-value executable objectives from the consolidated inventory, based on risk and feasibility.
- [ ] Select a controlled API target and define deterministic data provisioning before implementing tests.
- [ ] Preserve explicit deferrals and residual risks in the implementation README.

## 6. Decision quality and evidence

These decisions were made through human review of both original sets. They are not empirical execution results, and no measured AI productivity or defect-detection advantage is claimed. AI suggestions were accepted, revised, or deferred based on contract fit, observability, and implementation cost.
