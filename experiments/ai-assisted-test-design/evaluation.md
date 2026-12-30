# Payment API: Human vs AI Test Design Evaluation

**Status:** Revised draft for review, not a final coverage certification  
**Specification:** Fictional Payment API v1.0  
**Evidence:** Frozen human baseline (49 scenario entries), frozen AI candidate set (35 entries)  
**Purpose:** Assess design contribution, traceability, validity, overlap, and risks without changing either original artifact.

## 1. Method and limitations

- The human baseline records **49** cases, **360 minutes**, and **13/20** explicitly mapped requirements in its completion record. Many cases have `Not specified in notes` in the requirement field.
- The AI suite has **35 candidate rows** with mappings proposed for all **20** requirement IDs. These are *proposed*, not verified coverage.
- Both sets group inputs differently. Row counts are not comparable measures of quality, effort, or thoroughness.
- Neither suite was executed. AI generation and review time were not measured comparably with the human baseline. No productivity or defect-detection advantage can be inferred.
- The mappings below are **retrospective candidate semantic mappings**. They are review hypotheses, not edits to the frozen human baseline or validated coverage scores.

## 2. Requirement-by-requirement candidate mapping

| Requirement | Human scenario candidates | AI scenario candidates | Human mapping review |
| --- | --- | --- | --- |
| PAY-001 | TC-001,002 | AI-TC-001,029,033,034 | Candidate |
| PAY-002 | TC-001–005 (success only) | AI-TC-001,018 | Partial / clarify |
| PAY-003 | TC-023 (error only) | AI-TC-014 | Partial / clarify |
| PAY-004 | TC-003,004,025–029 | AI-TC-005–009 | Candidate |
| PAY-005 | TC-001,030,031 | AI-TC-010,011 | Candidate |
| PAY-006 | TC-021,022,024 | AI-TC-012,013 | Candidate |
| PAY-007 | TC-037,045 | AI-TC-002–004 | Candidate |
| PAY-008 | TC-005 | AI-TC-015,031,032 | Candidate |
| PAY-009 | TC-034,035* | AI-TC-016,031 | Partial / clarify |
| PAY-010 | TC-048* | AI-TC-017 | Partial / clarify |
| PAY-011 | TC-006–010,038–042; TC-035* | AI-TC-019,020 | Partial / clarify |
| PAY-012 | TC-007,011–033 (various error expectations)* | AI-TC-007–009,011,021,029,035 | Partial / clarify |
| PAY-013 | TC-001–005,037 | AI-TC-001,002,022 | Candidate |
| PAY-014 | TC-036,046* | AI-TC-023,024 | Partial / clarify |
| NFR-001 | TC-047; TC-035* | AI-TC-004,025 | Partial / clarify |
| NFR-002 | TC-048* | AI-TC-017,018 | Partial / clarify |
| NFR-003 | TC-049 | AI-TC-026 | Candidate |
| NFR-004 | Not explicit | AI-TC-021,028 | Not explicit |
| NFR-005 | Not explicit | AI-TC-027 | Not explicit |
| NFR-006 | Not explicit | AI-TC-023 | Not explicit |

`*` indicates a potentially incorrect assertion or mixed objective requiring clarification. A mapped case may cover only part of a requirement. In particular, a successful payment response does not alone prove atomic debit/credit, and a 500 response does not prove rollback.

## 3. Overlap and complementary contributions

| Theme | Human examples | AI examples | Observation |
| --- | --- | --- | --- |
| Payment creation and retrieval | TC-001,002,037,045 | AI-TC-001–003 | Substantial thematic overlap |
| Amount and currency boundaries | TC-003,004,025–031 | AI-TC-005–011 | Human splits more input variations into separate rows |
| Authentication | TC-006–010,038–042 | AI-TC-019 | Human distinguishes POST/GET and header variants; AI groups variants |
| Idempotency | TC-005,014–020,034,035 | AI-TC-015,016,031–034 | Human details malformed keys; AI adds cross-client key-scoping candidate |
| Concurrency | TC-048 | AI-TC-017,018 | AI adds distinct-key insufficient-balance race |
| Reliability and consistency | TC-036,046 | AI-TC-023,024 | AI explicitly proposes rollback and retry assertions |
| Operations | TC-047,049 | AI-TC-025–028 | AI adds fixture isolation and request-ID correlation |

**Human-specific emphases:** individual authorization and Content-Type variants, many idempotency-key length cases, and explicit optional-field type/length tests. Some expected HTTP codes are not specified.

**AI-specific emphases:** atomic balance invariants, cross-client record visibility, concurrent competing payments, controlled failure injection, retry after rollback, test isolation, and log correlation. Some require implementation hooks and clarification.

## 4. Balanced validity review

| Source | Case(s) | Issue | Proposed disposition |
| --- | --- | --- | --- |
| Human | TC-007,039 | Empty Authorization expected 400; PAY-011 points toward 401 for invalid credentials | Revise/clarify |
| Human | TC-024 | Equal source and destination expected 403; PAY-006 is a validation rule | Clarify expected code, likely 400 |
| Human | TC-035 | Cross-client key and foreign source account mix idempotency with authorization; keys are client-scoped | Split objectives, revise |
| Human | TC-048 | Assumes concurrent duplicate requests fail; PAY-010 guarantees at-most-once effects, not exact responses | Revise/clarify |
| Human | TC-049 detailed case | Lists expected HTTP 500 for valid load requests despite NFR-003 performance objective | Correct in reviewed derivative |
| Human | TC-043,044 | Missing route parameter and invalid ID format are not fully specified | Clarify |
| Human | TC-001–005,037 | Hardcoded sample payment IDs and timestamps are illustrative, not contractual fixed values | Revise assertions |
| Human | TC-002 detailed JSON | Trailing comma makes sample invalid JSON | Correct in implementation derivative |
| Human | Multiple | Priorities, cleanup steps, and requirement mappings left as placeholders | Complete review metadata separately |
| AI | AI-TC-017,018 | Concurrent response status and rejection behavior not fully specified | Clarify |
| AI | AI-TC-023,024 | Requires controlled failure injection and internal state verification | Clarify testability |
| AI | AI-TC-033,034 | Invalid idempotency-header response status/code not defined | Clarify |
| AI | AI-TC-021,035 | Error-code selection and request-ID placement need a stable contract | Clarify |
| AI | AI-TC-026 | Performance target requires workload mix, warm-up, environment, and measurement definition | Revise setup |
| AI | AI-TC-001,022 | Response field assertions alone do not prove balance invariants; state inspection needed | Strengthen implementation method |

These are **initial review dispositions**, not final adjudications. Apply the same acceptance criteria to both sources.

## 5. Evaluation framework for the next pass

For each case, record: `Source ID`, `Requirement ID(s)`, `Risk`, `Valid against specification?`, `Accept/Revise/Reject/Clarify`, `Overlap group`, `Evidence/reason`, `Reviewer minutes`.

Coverage must be computed only after deciding whether each scenario genuinely validates the full requirement or a specified subcondition. Report counts with denominators and separate **traceability completeness** from **validated requirement coverage**.

### Questions requiring a contract decision

1. Exact status/error code for invalid Content-Type and idempotency-key headers.
2. Exact handling of empty Authorization and equal source/destination.
3. Concurrent duplicate response behavior versus the at-most-once invariant.
4. Payment ID format, missing path segment routing, and validation precedence.
5. How success responses expose request correlation IDs.
6. How account balances, rollback, and idempotency state can be verified safely.
7. Controlled performance profile and failure-injection mechanism.

## 6. Preliminary architectural interpretation

The human baseline explores protocol and field-level variations in more granular rows. The AI proposal surfaces additional system-level consistency and operational testability concerns. This suggests a **complementary design opportunity**, not that either method is superior. Neither scenario count nor proposed mapping coverage proves test effectiveness.

## 7. Next actions

1. Preserve both frozen original suites unchanged.
2. Review and approve this evaluation draft.
3. Create a separate case-level disposition matrix for all 49 human and 35 AI rows.
4. Resolve contract ambiguities and record decisions in an ADR.
5. Build a prioritized, deduplicated implementation-ready test set.
6. Only after implementation and execution, add observed reliability and defect findings.

**Decision:** Pending case-level validation. No measured AI productivity gain is claimed.
