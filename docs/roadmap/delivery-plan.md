# Forge — 30-Week Delivery Plan

**Planning baseline:** 8–10 hours per week; plan around 9 hours.  
**Approach:** balanced, research-led, solo-maintainer delivery with review and learning time.  
**Proposed window:** 7 December 2026 – 4 July 2027.  
**Confidence:** directional estimates; reforecast at each milestone boundary.

## Capacity and scheduling rules

- Plan approximately 9 focused hours per week (about 270 hours over 30 weeks).
- Keep roughly 10–15% of capacity for review, rework, learning, and unexpected complexity.
- Ticket estimates are effort, not elapsed duration. Parallel-looking work is still sequenced around one maintainer's available time.
- Do not start implementation while a required research/architecture decision is unresolved.
- Every implementation PR targets `main`, references its issue, includes tests and documentation appropriate to the change, and is merged only after review/checks.
- A milestone is complete only when its exit criteria and reference-application demonstration pass.

## Milestone schedule

| Milestone | Dates | Weeks | Planned effort | Delivery outcome |
|---|---|---:|---:|---|
| M0 Product & Architecture | 7–27 Dec 2026 | 3 | 23h | Reviewed product scope and architecture baseline |
| M1 HTTP Foundation | 28 Dec 2026–31 Jan 2027 | 5 | 38h | Tested, composable HTTP application core |
| M2 MVC & Conventions | 1–28 Feb 2027 | 4 | 34h | One complete API resource using Forge conventions |
| M3 Persistence | 1 Mar–4 Apr 2027 | 5 | 44h | Persisted CRUD reference application and migration approach |
| M4 CLI & Code Generation | 5 Apr–2 May 2027 | 4 | 34h | Scaffold and safe resource/controller generators |
| M5 Production Capabilities | 3 May–6 Jun 2027 | 5 | 42h | Operationally understandable reference application |
| M6 Release Engineering | 7 Jun–4 Jul 2027 | 4 | 34h | v0.1.0 release candidate and contributor-ready docs |

The plan totals approximately 249 hours of ticketed work, leaving about 21 hours of the 270-hour capacity for review, rework, and schedule variance. If actual weekly capacity is lower, move dates rather than silently cutting quality gates.

## M0 — Product & Architecture (7–27 Dec 2026)

**Outcome:** a defensible initial product scope and reviewed technical foundation.

Work packages: #1–#7 plus follow-up research tasks.

- Product vision and MVP scope — #1 (merged).
- Rails conventions research — #2.
- Existing Go framework landscape and differentiation evidence — #3.
- Go-first design principles — #4.
- Core architecture ADR review — #5.
- Package boundaries and dependency rules — #6.
- Coding, testing, and contribution standards — #7.

**Sequence:** finish Rails and Go-framework research first; use findings to review design principles and ADR; then define package boundaries and engineering standards.

**Exit criteria:** target user and API-first MVP are explicit; hypotheses are not presented as proven differentiation; major decisions and unresolved choices are recorded; package dependency rules and contribution standards are reviewable.

## M1 — HTTP Foundation (28 Dec 2026–31 Jan 2027)

**Outcome:** a small, deterministic, testable HTTP application core.

Work packages: #8–#15.

1. Understand `net/http` and the request lifecycle (#8).
2. Design application composition (#9).
3. Specify server ownership, timeouts, cancellation, and shutdown (#10).
4. Research router alternatives and define the contract (#11).
5. Implement routes and path parameters only after the router decision (#12).
6. Specify middleware composition and ordering (#13).
7. Define context and error propagation (#14).
8. Establish HTTP testing helpers and race-test baseline (#15).

**Sequence:** #8 gates #9–#11; #9 informs #10 and #13–#14; #11 and a recorded router decision gate #12; tests accompany implementation rather than being postponed.

**Exit criteria:** reference application serves routes and middleware through `net/http`; matching and conflicts are deterministic; cancellation and graceful shutdown are tested; race tests pass.

## M2 — MVC & Application Conventions (1–28 Feb 2027)

**Outcome:** one API resource implemented end-to-end with explicit transport and application boundaries.

Planned work packages:
- Research: controller conventions in Rails/Buffalo and Go idioms.
- Architecture: controller lifecycle, explicit registration, service boundary, error and validation ownership.
- Implementation: controller registration, resource route conventions, JSON response/error helpers, request validation.
- Testing: controller/service unit tests and end-to-end HTTP tests for a reference resource.
- Documentation: MVC conventions and a runnable CRUD walkthrough.

**Exit criteria:** a reference resource can be added with explicit registration, business logic outside transport handlers, predictable error mapping, validation at the request boundary, and meaningful tests.

## M3 — Persistence (1 Mar–4 Apr 2027)

**Outcome:** a reference CRUD application backed by one deliberately selected persistence adapter.

Planned work packages:
- Research: compare PostgreSQL and MongoDB against concrete reference-app requirements and maintenance/testing costs.
- Architecture: decide adapter boundaries, transaction/resource ownership, model/query approach, and migration strategy through ADRs.
- Implementation: build the first adapter only after decisions are accepted; integrate it with the reference application.
- Testing: adapter integration tests, failure/transaction behavior, test isolation, and race checks where relevant.
- Documentation: persistence setup, migrations, adapter limitations, and testing guide.

**Guardrail:** do not promise one universal abstraction across relational and document databases unless research demonstrates a narrow, useful common contract.

**Exit criteria:** the reference application persists and retrieves data; adapter-specific behavior is explicit; schema evolution and integration testing are documented.

## M4 — CLI & Code Generation (5 Apr–2 May 2027)

**Outcome:** a developer can scaffold an application and generate a resource without losing control of the resulting Go code.

Planned work packages:
- Research: CLI UX, template systems, generator safety, and regeneration patterns.
- Architecture: command structure, template ownership, generated-file policy, dry-run and conflict semantics.
- Implementation: `forge new`, resource/controller generation, deterministic route registration output.
- Testing: golden tests, deterministic regeneration, conflict/overwrite protection, and cross-platform CLI tests.
- Documentation: CLI reference, generator guide, and scaffold walkthrough.

**Exit criteria:** scaffolded app builds and tests; generated output is deterministic; user-owned files are never silently overwritten; conflict behavior is explicit.

## M5 — Production Capabilities (3 May–6 Jun 2027)

**Outcome:** the reference application has clear operational behavior and useful integration points without an oversized built-in platform.

Planned work packages:
- Research: minimum operational baseline, security threat model, configuration/secrets and observability integration patterns.
- Architecture: configuration precedence, structured logging integration, health/readiness semantics, metrics/tracing extension points.
- Implementation: selected configuration and health primitives plus minimal observability integrations where justified.
- Testing: security review, dependency audit, lifecycle tests, race tests, and representative load/benchmark checks.
- Documentation: deployment, configuration, health checks, logging, observability, and security guidance.

**Guardrail:** authentication frameworks, background jobs, caching, Redis, and Kafka remain out of scope unless a concrete reference-app need and separate design review justify them.

**Exit criteria:** operational defaults and extension points are documented and tested; no feature is included solely to make a checklist look complete.

## M6 — Release Engineering (7 Jun–4 Jul 2027)

**Outcome:** a credible v0.1.0 release candidate.

Planned work packages:
- Research: supported Go versions, compatibility policy, semantic versioning, and release checklist.
- Architecture: public API stability expectations and deprecation policy for the pre-1.0 period.
- Implementation: CI build/test/lint workflows, tagged release automation, and reproducible build checks.
- Testing: unit/integration/race test matrix, security/dependency audit, smoke tests of examples and generated projects.
- Documentation: installation, quickstart, reference app, contributor guide, troubleshooting, and release notes.
- Release: cut and validate v0.1.0-rc; resolve blockers before publishing.

**Exit criteria:** clean checkout can build/test; examples and generated app work; supported Go versions are stated; release notes and known limitations are published.

## Weekly operating cadence

- 1–2 hours: learning/research and source review.
- 4–5 hours: focused implementation or architecture work.
- 1 hour: tests, documentation, and PR review.
- 1 hour: roadmap/issue maintenance and contingency.

This is a guideline, not a rigid weekly calendar. During research-heavy weeks, research replaces implementation time.

## Reforecast rules

At the end of each milestone:
1. Review acceptance criteria and demonstration evidence.
2. Compare actual effort with estimates.
3. Record new risks and decisions.
4. Move incomplete work forward explicitly.
5. Recalculate later milestone dates if capacity or scope changed.

Never close a milestone solely because its calendar window ended.


## GitHub work-package index

Milestone tracking issues:
- [M0 Product & Architecture](https://github.com/forge-go/forge/issues/72)
- [M1 HTTP Foundation](https://github.com/forge-go/forge/issues/73)
- [M2 MVC & Conventions](https://github.com/forge-go/forge/issues/17)
- [M3 Persistence](https://github.com/forge-go/forge/issues/18)
- [M4 CLI & Code Generation](https://github.com/forge-go/forge/issues/19)
- [M5 Production Capabilities](https://github.com/forge-go/forge/issues/20)
- [M6 Release Engineering](https://github.com/forge-go/forge/issues/21)

### M0 and M1 existing work packages

M0: [#1](https://github.com/forge-go/forge/issues/1), [#2](https://github.com/forge-go/forge/issues/2), [#3](https://github.com/forge-go/forge/issues/3), [#4](https://github.com/forge-go/forge/issues/4), [#5](https://github.com/forge-go/forge/issues/5), [#6](https://github.com/forge-go/forge/issues/6), [#7](https://github.com/forge-go/forge/issues/7).

M1: [#8](https://github.com/forge-go/forge/issues/8), [#9](https://github.com/forge-go/forge/issues/9), [#10](https://github.com/forge-go/forge/issues/10), [#11](https://github.com/forge-go/forge/issues/11), [#12](https://github.com/forge-go/forge/issues/12), [#13](https://github.com/forge-go/forge/issues/13), [#14](https://github.com/forge-go/forge/issues/14), [#15](https://github.com/forge-go/forge/issues/15).

### M2–M6 decomposed tickets

- M2: [#42](https://github.com/forge-go/forge/issues/42)–[#47](https://github.com/forge-go/forge/issues/47).
- M3: [#48](https://github.com/forge-go/forge/issues/48)–[#53](https://github.com/forge-go/forge/issues/53).
- M4: [#54](https://github.com/forge-go/forge/issues/54)–[#59](https://github.com/forge-go/forge/issues/59).
- M5: [#60](https://github.com/forge-go/forge/issues/60)–[#65](https://github.com/forge-go/forge/issues/65).
- M6: [#66](https://github.com/forge-go/forge/issues/66)–[#71](https://github.com/forge-go/forge/issues/71).

Each child ticket carries its own work type, effort estimate, target window, acceptance criteria, and dependencies. Parent milestone issues link to their child tickets and own the exit criteria.


## Documentation quality gate

All substantial architecture and feature documentation must follow the [Forge Documentation and Design-Communication Standard](../architecture/documentation-standard.md). Documentation is part of the milestone deliverable, not cleanup deferred until release.

For each design or cross-layer feature, include the relevant system context and component views, plus sequence, flow, state, data-flow, deployment, or end-to-end diagrams as appropriate. Explain the diagrams in prose, document important failure paths and trade-offs, identify verification/tests, and conclude with accepted decisions, open questions, and next actions. Use Mermaid in Markdown so diagrams remain reviewable alongside source changes.

At minimum:
- M0 architecture outputs explain system boundaries, candidate components, dependency direction, and unresolved decisions.
- M1 documents request routing, middleware ordering, context/error propagation, and startup/shutdown sequences.
- M2 documents an end-to-end resource request from HTTP entry through controller/use case and back, including validation and error paths.
- M3 documents adapter boundaries, data/transaction flows, migration lifecycle, and persistence failure behavior.
- M4 documents CLI command flows, generated-file ownership, regeneration, conflict/overwrite decisions, and recovery.
- M5 documents configuration precedence, health/readiness behavior, operational topology, and shutdown/diagnostic flows.
- M6 documents CI/release flow, supported-version matrix, installation, and end-to-end verification.

A milestone's documentation acceptance criteria are not met if diagrams are missing where they are necessary to understand the design, if diagrams contradict the text/ADR, or if conclusions and unresolved questions are absent.
