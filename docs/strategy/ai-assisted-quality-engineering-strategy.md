# AI-Assisted Quality Engineering Strategy

**Status:** Revised draft for review  
**Reference scenario:** Fictional Payment Transaction API  
**Author:** Daniel Georgescu  
**Scope:** Independent portfolio reference, not an employer policy or a claim of measured AI benefits.

## 1. Executive summary

AI may help analyze requirements, propose tests, draft automation, and triage failures. It can also invent requirements, omit important risks, and produce brittle or unsafe code. AI is an **engineering assistant**, not a test oracle or release authority. Human reviewers remain accountable for correctness, priorities, security, and approval.

**Objective:** Determine whether AI-assisted test design improves useful coverage or efficiency without sacrificing traceability, reliability, maintainability, and confidentiality.

## 2. Goals and non-goals

**Goals**

1. Identify relevant business risks, edge cases, and ambiguity.
2. Evaluate the quality of AI-proposed scenarios against a human baseline.
3. Trace every accepted test to a requirement, risk, or approved exploratory hypothesis.
4. Produce maintainable automation with deterministic data and useful diagnostics.
5. Publish measured observations and limitations, not promotional claims.

**Non-goals**

- Replacing human review, security review, or release accountability.
- Equating more generated test cases with better quality.
- Using employer-owned code, requirements, internal designs, credentials, or customer data.
- Building a production payment system or moving real money.

## 3. Reference use case: Payment Transaction API

Our first experiment uses a **fictional Payment Transaction API** with synthetic data and a small, versioned specification. It is independent of employer systems.

**Initial scope:**

- `POST /payments`: submit a payment request with an idempotency key.
- `GET /payments/{paymentId}`: retrieve a payment and its current status.
- Define request and response schemas, validation errors, allowed payment states, and expected error responses in a separate requirements document.

**Risks to explore:** invalid amounts and currencies, missing fields, duplicate submissions, concurrent requests using the same idempotency key, inconsistent transaction state, authorization boundaries, downstream failures, and timeouts. These are *candidate risks*, not assertions of system behavior. Expected outcomes must be specified and approved before tests are implemented.

The experiment will compare independently authored human baseline scenarios with AI-proposed scenarios and reconcile them into a reviewed test set. For later automation, use a locally controlled API or suitable open-source application. Record any differences between its behavior and our fictional specification.

## 4. Workflow and review gates

| Stage | AI-assisted activity | Human responsibility | Evidence |
| --- | --- | --- | --- |
| Requirements | Suggest ambiguities and questions | Approve API contract, business rules, and risk priorities | Versioned requirements and open questions |
| Baseline | None in initial baseline | Write test scenarios before viewing AI output | Baseline matrix |
| AI proposal | Suggest positive, negative, boundary, concurrency and failure scenarios | Review against actual specified behavior | Prompt, tool/model details if known, raw output |
| Reconciliation | Suggest mappings and duplicates | Accept, reject, revise or flag each candidate | Disposition and traceability matrix |
| Implementation | Draft code and refactoring ideas | Verify assertions, data isolation, security and maintainability | Reviewed code and rationale |
| Execution | Summarize failure evidence | Reproduce and classify failures | Reports, logs, traces |
| Decision | Summarize findings | Decide whether the workflow adds value | Evaluation and decision record |

**Gate:** A generated test is never approved solely because it appears plausible or passes once. Unspecified behavior must be clarified, not invented.

## 5. Evaluation method

1. Freeze a small, versioned Payment API requirement set before comparison.
2. Record a human-authored baseline **before** viewing AI suggestions.
3. Preserve prompts and raw AI outputs without silently editing them.
4. Apply the same specification and a documented time box to each approach.
5. Review all scenarios against requirements and a risk checklist covering validation, states, idempotency, error mapping, authorization, and consistency.
6. Track newly discovered ambiguities separately from valid test cases.

| Metric | Definition | Caution |
| --- | --- | --- |
| Requirement coverage | Testable requirements with a valid mapped scenario / total testable requirements | Does not prove defect detection |
| Risk coverage | High-priority risks addressed by valid scenarios / all identified high-priority risks | Depends on the quality of risk identification |
| Validity rate | AI scenarios supported by the specification / AI scenarios reviewed | Plausible is not necessarily valid |
| Duplicate rate | Redundant AI scenarios / AI scenarios reviewed | Use consistent deduplication rules |
| Unsupported assumption rate | AI scenarios asserting unspecified behavior / AI scenarios reviewed | Separate useful questions from invented assertions |
| Human effort | Recorded minutes prompting, reviewing, correcting, and implementing | Do not estimate retrospectively |
| Automation stability | Repeat runs with expected result / controlled repeat runs | Small samples are not guarantees |

Report counts with denominators and clearly label small experiments as illustrative rather than generalizable.

## 6. Governance and risk controls

- **Confidentiality:** Use synthetic requirements and data. Never send employer assets or secrets to AI tools.
- **Hallucinations:** Validate every expected result against a stated rule or approved assumption.
- **Security:** Review generated dependencies, authentication handling, logging, and unsafe operations.
- **Bias and blind spots:** Compare with a human baseline and risk checklist.
- **Flakiness:** Use deterministic fixtures, isolated state, controlled timing, and repeat execution.
- **Auditability:** Retain prompt versions, raw outputs, dispositions, code reviews, and execution evidence.
- **Scope control:** Prefer a small, demonstrable experiment to a full banking application.

For this personal project, Daniel performs the requirements-owner, engineer, and reviewer functions separately. In a team setting, approval responsibilities should be explicitly assigned. AI has no approval authority.

## 7. Definition of done for the first experiment

- [ ] Payment API requirements, states, and acceptance criteria are versioned.
- [ ] Independent human baseline scenarios are recorded.
- [ ] AI prompt, output, and tool/model details are preserved where available.
- [ ] Every AI scenario has a documented disposition and requirement/risk mapping.
- [ ] Coverage, validity, duplication, assumptions, and effort are calculated from observed data.
- [ ] Findings include limitations and at least one concrete improvement decision.
- [ ] No proprietary or sensitive information is published.

## 8. Next deliverables

1. `experiments/ai-assisted-test-design/payment-api-requirements.md`
2. `experiments/ai-assisted-test-design/baseline-payment-test-cases.md`
3. `experiments/ai-assisted-test-design/ai-generated-payment-test-cases.md`
4. `experiments/ai-assisted-test-design/evaluation.md`
5. `adr/ADR-001-ai-assisted-test-design-review-gates.md`

## 9. Evidence policy

This is a proposed strategy, not a completed experiment. When the experiment is run, link its artifacts and observed results, record changes to the method, and avoid unverified claims of AI productivity improvements.
