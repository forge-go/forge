# Forge — Project Vision

**Status:** Working vision, approved as the direction for the initial architecture phase  
**Project:** Forge — The Go Application Framework  
**CLI:** `forge`

## Vision

Forge aims to make building production-grade Go applications more productive without hiding Go's strengths: explicitness, static typing, performance, concurrency, composability, and standard-library compatibility.

The inspiration is the integrated developer experience of Rails—not a goal to reproduce Rails internally or copy its conventions blindly. Forge should provide a coherent application structure, useful conventions, generators, and integrated building blocks while keeping generated and runtime behavior understandable to Go developers.

## Problem to solve

Go gives teams strong primitives, but application teams repeatedly assemble project structure, routing, middleware, validation, persistence integration, configuration, testing patterns, and operational lifecycle. Forge should reduce repetitive setup and make the common path coherent while leaving teams in control of important decisions.

## Intended users

- Go developers building APIs and business applications.
- Developers moving from Rails, Node.js, or other application frameworks to Go.
- Teams that want conventions and productivity without an opaque runtime.
- Contributors interested in a modular, idiomatic Go framework.

## Product principles

1. **Go-first, not Rails-shaped Go:** use Go language conventions and standard interfaces.
2. **Explicit over magical:** generated code should be visible; dependencies and route registration should be inspectable.
3. **Productivity through conventions:** make common workflows easy, but allow explicit overrides.
4. **Production-conscious defaults:** lifecycle, errors, security, observability, and testing are design concerns from the start.
5. **Composable and replaceable:** infrastructure integrations should be adapters, not irreversible framework assumptions.
6. **Incremental adoption:** preserve compatibility with `net/http` and ordinary Go libraries.
7. **Evidence-led scope:** compare existing frameworks and validate developer needs before claiming differentiation.

## Initial product direction

The first usable slice should support a small API application with:

- A CLI project scaffold.
- A clear application bootstrap.
- HTTP routing and middleware.
- Explicit controller registration and a service layer.
- JSON responses and request validation conventions.
- A testable application lifecycle.

Persistence, migrations, authentication, background jobs, caching, and messaging are subsequent capabilities. Their boundaries should be researched before implementation.

## Non-goals for the initial release

- Replacing Go's standard HTTP stack.
- Runtime package scanning or hidden controller discovery.
- A universal ORM or query language before a concrete need is demonstrated.
- Shipping every production subsystem in the first milestone.
- Claiming superiority over existing frameworks without comparative evidence.

## Differentiation hypotheses to validate

These are hypotheses, not proven market claims:

- Generated, inspectable Go code may provide a better balance of convention and explicitness.
- A coherent API-first workflow may be a useful starting point.
- Strong lifecycle, testability, and production engineering may distinguish the framework's implementation quality.
- Persistence adapters may allow MongoDB and PostgreSQL use cases without hard-wiring either database into the core.

## Success criteria for the early project

- A new developer can scaffold and run a working API quickly.
- Generated code is deterministic, reviewable, and safe to regenerate.
- Core packages remain independently testable.
- Applications can use standard `net/http` handlers and middleware.
- Architecture decisions and trade-offs are documented.
- A small reference application can demonstrate the complete workflow.
- Early users can explain what Forge improves compared with using standard Go libraries or an existing framework.

## Open questions

- Which first persistence adapter best validates the framework: PostgreSQL, MongoDB, or both in separate increments?
- What is the smallest useful convention set?
- Which existing framework workflows are genuinely painful for target users?
- What evidence would justify a broader full-stack scope?

See [the roadmap](../roadmap/development-roadmap.md), [design principles](design-principles.md), and [architecture overview](../architecture/overview.md).
