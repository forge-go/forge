# Forge Documentation and Design-Communication Standard

**Status:** Required for architecture, design, and feature documentation  
**Applies to:** Product, architecture, implementation, testing, operations, and contributor documentation

## Purpose

Forge documentation must explain a system well enough that a Go engineer can understand its responsibilities, boundaries, runtime behavior, trade-offs, failure modes, and operational consequences without relying on undocumented assumptions.

Documentation is an engineering deliverable. A page is not complete merely because it lists decisions or describes components.

## Required structure for substantial design documents

Use the sections that apply; do not force irrelevant sections into a small guide.

1. **Purpose and status** — problem being solved, intended audience, document owner/status, and scope.
2. **Context and goals** — user/business need, use cases, goals, non-goals, constraints, assumptions.
3. **System context** — actors, external systems, trust boundaries, and the system's responsibilities.
4. **Architecture** — components, responsibilities, interfaces, ownership, dependency direction, and important invariants.
5. **Runtime behavior** — request/data/control flow, lifecycle, ordering, concurrency, and state transitions.
6. **Failure behavior** — validation errors, timeouts, cancellation, retries, partial failure, cleanup, and recovery where relevant.
7. **Security and operations** — trust boundaries, input validation, authorization, secrets, logging, metrics, health, deployment, and resource limits where relevant.
8. **Alternatives and trade-offs** — options considered, decision rationale, costs, and rejected alternatives.
9. **Testing and verification** — unit, integration, end-to-end, contract, race, benchmark, and operational tests as applicable.
10. **Conclusion and open questions** — recommended direction, what is decided, what remains unresolved, risks, and next actions.
11. **References** — related ADRs, issues, source links, standards, and implementation references.

Mark assumptions and proposals clearly. Never present a candidate package, unvalidated hypothesis, or future capability as implemented fact.

## Diagram selection guide

Use diagrams when they reduce ambiguity. Choose the smallest set that explains the design completely.

| Diagram | Use when | Must clarify |
|---|---|---|
| System context | Defining product/system boundaries | Users, external systems, responsibilities, trust boundaries |
| Container/component diagram | Explaining architecture or package boundaries | Components, ownership, interfaces, dependency direction |
| Sequence diagram | Explaining time-ordered interactions | Participants, calls, returns, ordering, async work, errors |
| Flow/activity diagram | Explaining branching logic or workflows | Decisions, validation, success/failure paths, termination |
| Data-flow diagram | Explaining data movement/transformation | Sources, stores, transformations, sensitive data boundaries |
| State diagram | Modeling lifecycle or stateful resources | States, events, guards, transitions, invalid transitions |
| Deployment diagram | Explaining runtime topology | Processes, nodes, networks, dependencies, scaling boundaries |
| E2E journey/flow | Explaining a user-visible capability across layers | Entry point through observable outcome, including persistence/external effects |

Use Mermaid diagrams in Markdown so they are version-controlled, diffable, and render on GitHub. Prefer C4-style context/container/component views for system design; use sequence diagrams for interactions and flowcharts for decisions. Do not use a sequence diagram as a substitute for a component architecture diagram.

## End-to-end documentation expectations

For each major user-facing capability, document at least one end-to-end path across the relevant layers. Include:
- entry point and input contract;
- routing/dispatch and middleware;
- controller/handler and application use case;
- domain rules and validation;
- persistence or external adapter interaction;
- response/event/output;
- important error and cancellation paths;
- test coverage that proves the flow.

For Forge framework capabilities, include both the framework-internal flow and a small application-developer example where useful.

## Diagram quality rules

- Give every diagram a title and a short explanation of what it does and does not represent.
- Label important arrows with the operation, data, or protocol.
- Show ownership and boundaries; avoid unexplained boxes and arrows.
- Show failure paths when failure behavior is material.
- Keep names consistent with the document and accepted ADRs.
- Distinguish current behavior, proposed design, and future possibilities.
- Keep diagrams readable on GitHub; split a dense diagram rather than shrinking it.
- Follow diagrams with implications, invariants, and trade-offs in prose.
- Validate Mermaid syntax and ensure diagrams agree with the surrounding text.

## Documentation by change type

- **ADR:** context, decision drivers, alternatives, decision, consequences, migration/review triggers; add context/component/sequence diagrams when they materially explain the decision.
- **System design:** context + component/container architecture, relevant sequences/flows, data/state model, failure modes, security, operations, testing, conclusion.
- **Implementation feature:** public API, component interaction, normal and failure flow, examples, tests, compatibility and migration notes.
- **CLI/code generation:** command flow, generated-file ownership, overwrite/conflict states, deterministic output, recovery path, examples.
- **Persistence/integration:** adapter boundary, data model, transaction/consistency behavior, connection lifecycle, failure handling, setup and integration tests.
- **Operations/runbook:** deployment topology, startup/shutdown sequence, health/readiness, dependency failure, diagnostics, recovery.
- **Learning/research note:** question, sources/evidence, comparison criteria, findings, limitations, conclusion, follow-up decision or issue.

## Definition of done

A substantial architecture or feature document is ready for review only when:
- scope, goals, non-goals, and status are clear;
- components and responsibilities are explained;
- relevant diagrams are present and consistent;
- at least one end-to-end flow is documented when a capability crosses layers;
- important failure and security considerations are addressed;
- alternatives and trade-offs are explicit;
- tests or verification approach are identified;
- conclusions, unresolved questions, and next steps are stated;
- links to related ADRs/issues are included;
- no proposed behavior is described as already implemented.

Small reference pages may be concise, but must link to the design document that explains the underlying architecture.
