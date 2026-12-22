# Quality Engineering Portfolio Roadmap

The roadmap is incremental, with no fixed deadlines. Each phase should produce independently useful public evidence.

## Phase 1: Professional presence — completed

- Personal GitHub account
- Public profile README aligned with professional experience

## Phase 2: Architecture foundation — active

- Publish repository overview, progress tracker, roadmap, and decision log
- Write a quality engineering strategy using a fictional, clearly described product context
- Publish a framework selection Architecture Decision Record (ADR)
- Document CI/CD quality gates and test reliability practices
- Add engineering standards and contributor guidance

**Exit criteria:** A reviewer can understand the problem, options, decisions, and trade-offs without access to proprietary systems.

## Phase 3: Practical API automation

- Select a public or locally controlled demonstration API
- Build an independent Java + REST Assured automation example
- Add contract/schema validation, negative tests, isolated test data, and Docker where useful
- Add CI execution, reports, and troubleshooting instructions

**Exit criteria:** Another engineer can run the tests and understand the architecture.

## Phase 4: Practical UI automation

- Select a free demo application or locally controlled web app
- Build Playwright + TypeScript scenarios with maintainable fixtures and selectors
- Add traces, failure diagnostics, CI, and an explanation of design choices

**Exit criteria:** Tests are repeatable and the README explains trade-offs and limitations.

## Phase 5: Performance engineering

- Use a locally controlled test target, not uncontrolled load on a third-party demo
- Demonstrate baseline/load scenarios, thresholds, and result interpretation using k6 or JMeter

**Exit criteria:** Results are reproducible and limitations are explicit.

## Phase 6: Portfolio review and LinkedIn integration

- Verify all links, instructions, licenses, and confidentiality boundaries
- Pin strongest repositories and add evidence links to the profile README
- Add GitHub to LinkedIn when substantive work is available

## Prioritization principle

Depth over repository count. A clear architecture decision and a reliable working example are more valuable than several unfinished frameworks.
