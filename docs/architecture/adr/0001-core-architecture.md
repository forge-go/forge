# ADR-0001: Core Architecture

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision owners:** Forge maintainers
- **Scope:** Initial framework architecture

## Context

Forge aims to provide Rails-inspired application productivity while remaining idiomatic Go. The framework must avoid opaque runtime behavior, preserve standard-library compatibility, and support testable, production-conscious applications.

Three foundational design choices were reviewed: controller discovery, dependency management, and routing.

## Decision 1: Explicit generated controller registration

Use CLI-generated explicit registration code.

- Do not scan packages at runtime to discover controllers.
- Do not dynamically load controller modules.
- Generated registration must be deterministic, inspectable, and repeatable.
- Generators must distinguish generated files from user-owned files and must not overwrite user code silently.

**Why:** Go applications are statically compiled. Explicit registration is easier to inspect, test, debug, and reason about than runtime discovery.

## Decision 2: Sensible defaults with explicit dependency overrides

Provide useful defaults while keeping construction and ownership explicit.

- Wire dependencies during application initialization.
- Use constructors and narrow interfaces at meaningful boundaries.
- Allow applications and tests to replace adapters.
- Keep infrastructure initialization out of controllers.
- Define who owns resource cleanup and shutdown.

**Why:** This balances developer productivity with testability and operational clarity. It avoids hidden connections and service locators.

## Decision 3: Resource conventions plus explicit routes

Support both convention-based resource routes and explicit custom routes.

- Generated resource routes must be predictable and inspectable.
- Applications must be able to declare custom routes.
- Registration order and precedence must be deterministic.
- Conflicts must be detected and reported.
- Sensitive actions must not be exposed automatically without an explicit application decision.

**Why:** Conventions reduce boilerplate, while explicit routes preserve control for real application requirements.

## Cross-cutting constraints

- Integrate through Go's `net/http` interfaces.
- Keep reflection limited and justified.
- Make startup and shutdown explicit; support graceful shutdown.
- Keep shared application state concurrency-safe.
- Make configuration precedence clear.
- Prefer secure defaults and explicit authorization.
- Keep infrastructure replaceable through adapters.
- Measure performance before optimizing.

## Consequences

### Positive

- Runtime behavior remains understandable to Go developers.
- Generated code can be reviewed and version-controlled.
- Dependencies can be replaced in tests.
- Common resource patterns can be concise without removing custom routing.

### Costs and trade-offs

- Generated registration creates code that must be maintained and regenerated.
- Generator safety and conflict handling become important product features.
- Explicit wiring may require more initial code than a reflection-heavy framework.
- Supporting both route conventions and explicit declarations requires a clear conflict model.

## Not decided by this ADR

- Router data structure or matching algorithm.
- Exact package names and public API.
- Persistence abstraction, ORM, or query API.
- Whether MongoDB or PostgreSQL is the first adapter.
- Authentication, jobs, caching, or messaging architecture.

These require separate research and ADRs rather than being inferred from this decision.

## Review triggers

Revisit this ADR only if evidence demonstrates that the chosen approach materially harms usability, safety, or maintainability. Any revision must document alternatives, migration consequences, and compatibility impact.
