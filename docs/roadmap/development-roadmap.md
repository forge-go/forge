# Forge Development Roadmap

**Status:** Proposed sequence; scope may change based on research and working software.

## M0 — Product and architecture

Goal: establish a defensible product scope and documented technical foundation.

- [ ] Define product vision and non-goals.
- [ ] Research Rails conventions and developer workflow.
- [ ] Analyze Buffalo and existing Go frameworks.
- [ ] Document Go-first design principles.
- [ ] Accept ADR-0001: core architecture.
- [ ] Define package boundaries and dependency rules.
- [ ] Establish coding, testing, and contribution standards.

**Exit criteria:** product scope is clear; major architecture choices and open questions are documented; no unsupported differentiation claims remain.

## M1 — HTTP foundation

Goal: build a small, testable HTTP application core.

- [ ] Study `net/http` internals and request lifecycle.
- [ ] Design application bootstrap and composition.
- [ ] Define server lifecycle, timeouts, and graceful shutdown.
- [ ] Research and specify router contract and data structure.
- [ ] Implement method-aware routes and path parameters.
- [ ] Define route conflict and precedence behavior.
- [ ] Design middleware composition.
- [ ] Define request context conventions.
- [ ] Add HTTP testing utilities and race tests.

**Exit criteria:** a reference app can serve tested routes, middleware, and errors through `net/http`; shutdown is graceful and behavior is deterministic.

## M2 — MVC and application conventions

Goal: provide a clear transport-to-use-case structure.

- [ ] Define controller lifecycle and explicit registration.
- [ ] Define service-layer guidance and examples.
- [ ] Implement resource route conventions.
- [ ] Define error mapping and JSON response helpers.
- [ ] Add request validation boundaries.
- [ ] Document authorization expectations.

**Exit criteria:** a small API resource can be implemented without hidden discovery or implicit authorization.

## M3 — Persistence

Goal: establish a replaceable persistence boundary and a useful first adapter.

- [ ] Research MongoDB and PostgreSQL use cases and boundaries.
- [ ] Decide whether adapters share a narrow interface or remain separate.
- [ ] Define typed model and query conventions.
- [ ] Implement the first adapter only after the decision.
- [ ] Define migration/schema evolution strategy.
- [ ] Add integration test strategy.

**Exit criteria:** reference app persistence is testable and adapter-specific behavior remains explicit.

## M4 — CLI and code generation

- [ ] Define CLI command and compatibility strategy.
- [ ] Implement `forge new`.
- [ ] Implement safe, deterministic generators.
- [ ] Generate route/controller registration.
- [ ] Add dry-run/conflict reporting and regeneration tests.

## M5 — Production capabilities

Potential capabilities, prioritized by demonstrated need:

- Authentication and authorization integration.
- Background jobs and scheduling.
- Caching and Redis.
- Messaging/event integration (including Kafka only if justified).
- Structured logging, metrics, tracing, and health checks.
- Configuration and secrets guidance.

## M6 — Release engineering

- [ ] Documentation and runnable examples.
- [ ] Compatibility and supported Go versions.
- [ ] Unit, integration, race, and benchmark suites.
- [ ] Security review and dependency audit.
- [ ] Contribution process and release policy.
- [ ] First public release candidate.

## Working rules

- Research precedes architectural commitment.
- Every material decision is recorded in an ADR.
- Issues must include acceptance criteria and dependencies.
- Do not mark a milestone complete based on documentation alone if its exit criteria require working software.
- Keep the initial scope narrow; defer features that do not validate the core workflow.
