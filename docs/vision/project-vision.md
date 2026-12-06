# Forge — Project Vision

**Product:** Forge — The Go Application Framework  
**CLI:** `forge`  
**Project status:** Early-stage; product and architecture are being validated  
**Vision status:** Working product direction, not a claim of validated market fit

## 1. Vision

Forge aims to make building production-conscious Go applications more productive without hiding Go's strengths: explicitness, static typing, performance, concurrency, composability, and standard-library compatibility.

Forge takes inspiration from the integrated developer experience of Rails—clear conventions, generators, and a coherent application structure. It does not aim to reproduce Rails internals or impose conventions that conflict with Go.

**Product promise (aspirational):** build less repetitive application plumbing while keeping important behavior visible, typed, testable, and under the application's control.

## 2. The problem we intend to solve

Go provides excellent primitives, but teams building business applications repeatedly make and maintain decisions about:

- Project structure and application bootstrap.
- HTTP routing, middleware, and request lifecycle.
- Transport handlers, application services, and dependency wiring.
- Configuration, validation, error handling, and JSON responses.
- Persistence integration, migrations, and testing conventions.
- Production lifecycle concerns such as timeouts, shutdown, and observability.

This flexibility is valuable, but it can create repeated setup work and inconsistent conventions across projects. Forge should offer a coherent default path for common application workflows without taking away the ability to use ordinary Go packages and standard-library interfaces.

**This is the problem hypothesis.** We still need to validate its severity and the preferred solution with developers who build Go services.

## 3. Initial target users

### Primary audience

Go developers and small backend teams building HTTP APIs and business applications who want a consistent application structure and less repetitive setup, but do not want a large opaque runtime or to give up Go's standard-library ecosystem.

### Secondary audiences

- Backend developers moving from Rails or Node.js into Go who value an integrated, convention-led workflow.
- Teams standardizing several Go services and wanting consistent project structure, testing patterns, and lifecycle behavior.
- Contributors interested in a modular, idiomatic Go application framework.

### Not the initial target

- Teams whose main requirement is the smallest possible HTTP router or a specialized high-throughput networking stack.
- Developers who prefer assembling every application layer themselves and see no value in framework conventions.
- Full-stack web teams seeking a Rails-equivalent monolith with every feature included from day one.

These boundaries are provisional and should change if user research contradicts them.

## 4. Primary workflow to optimize

The first workflow is deliberately narrow:

1. A developer runs `forge new inventory-api`.
2. The CLI creates a conventional, understandable Go project.
3. The developer starts the application and sees a working health endpoint.
4. The developer adds a resource and receives inspectable handler/controller and route-registration code.
5. The developer implements business behavior in an application service.
6. The developer runs focused HTTP and service tests without requiring a live server.
7. The developer can replace infrastructure dependencies without rewriting transport handlers.
8. The resulting application can be deployed using normal Go build and operational tooling.

This workflow is a product target, not an implemented capability. The CLI and generator experience will be built only after the core conventions and boundaries are understood.

## 5. Smallest useful MVP

The initial MVP should prove that Forge can scaffold and run a maintainable API application—not attempt to be a complete application platform.

### In scope for the first useful slice

- A CLI project scaffold with a small, documented directory structure.
- Explicit application construction and dependency wiring.
- An application that integrates as a standard `net/http` handler.
- Method-aware HTTP routing, path parameters, and deterministic conflict handling.
- Composable middleware with documented ordering.
- Explicit controller/handler registration, with generated registration code as the intended convention.
- A clear transport-to-service boundary.
- Consistent JSON response and error conventions.
- Request-boundary validation conventions.
- Test examples and helpers based on Go's standard testing and `httptest` packages.
- Graceful HTTP server shutdown and clear resource ownership.

### Deliberately deferred

- A built-in ORM or universal query language.
- A mandatory database choice or persistence abstraction before adapter research.
- Authentication/authorization framework features beyond documenting that authorization is application-owned and explicit.
- Background jobs, schedulers, caching, Redis, Kafka, and other messaging integrations.
- Admin UI, frontend rendering, asset pipeline, or a full-stack templating system.
- Runtime package scanning, dynamic loading, or implicit dependency discovery.

These capabilities may be considered later when a concrete user need and suitable design are established.

## 6. Product principles

1. **Go-first, not Rails-shaped Go:** use Go language conventions and standard interfaces.
2. **Explicit over magical:** generated code is visible; dependencies and route registration are inspectable.
3. **Conventions with escape hatches:** make common workflows easy while preserving explicit overrides.
4. **Production-conscious defaults:** lifecycle, errors, security, observability, and testing are design concerns from the start.
5. **Composable and replaceable:** infrastructure integrations are adapters, not irreversible framework assumptions.
6. **Incremental adoption:** preserve compatibility with `net/http` and ordinary Go libraries.
7. **Evidence-led scope:** compare existing frameworks and validate developer needs before claiming differentiation.
8. **Safe generation:** generated output is deterministic, reviewable, and never silently overwrites user-owned code.

## 7. Differentiation: hypotheses, not claims

Forge operates in an established ecosystem. Buffalo already pursues a Rails-like integrated Go developer experience; Gin, Echo, Fiber, Beego, and the standard library cover important parts of the application stack.

The following are therefore hypotheses to test—not claims of uniqueness:

- Explicit, inspectable generated Go code may provide a useful balance between conventions and control.
- A narrowly focused API-first workflow may be easier to adopt than a broad full-stack framework.
- Strong dependency ownership, lifecycle behavior, and testability may improve the experience of building production services.
- A replaceable persistence boundary may support different data stores without forcing a database choice into the framework core.

We must compare these ideas with existing projects and ask target developers whether they solve a meaningful problem before using them as public differentiators.

## 8. Early success criteria

The first reference application should let us evaluate whether:

- A new user can scaffold, run, and understand a small API without undocumented steps.
- Common resource workflows require less repetitive setup than a documented standard-library baseline.
- Generated code is deterministic, reviewable, and safe to regenerate.
- Application behavior remains testable without external infrastructure where appropriate.
- Users can integrate standard `net/http` handlers and ordinary Go libraries.
- Dependencies and resource lifecycles are clear.
- Developers can explain which workflow Forge improves and why they would choose it over the standard library or an existing framework.

Where practical, record time-to-first-endpoint, number of manual setup steps, generated-code changes, test setup complexity, and qualitative developer feedback. Establish a baseline before making performance or productivity claims.

## 9. Validation plan and evidence gaps

The product problem and differentiation are not yet validated. The following work is required:

1. Complete the framework comparison, especially Buffalo, and document overlapping capabilities.
2. Compare a small Forge reference workflow with a plain `net/http` implementation.
3. Speak with Go API developers about repeated setup pain, desired conventions, and objections to frameworks.
4. Test a small scaffold and resource-generation prototype with developers before expanding the CLI.
5. Record findings, counterexamples, and changes to the product hypothesis.

Do not describe Forge as faster, more productive, more idiomatic, or uniquely differentiated until evidence supports the specific claim.

## 10. Open product decisions

- Which conventions are valuable enough to standardize, and which should remain application choices?
- What is the smallest safe and useful generator workflow?
- Should the first persistence example use PostgreSQL, MongoDB, or a deliberately database-free reference app?
- What level of full-stack support, if any, is justified after the API workflow is validated?
- Which measurable user outcome would make developers choose Forge over existing alternatives?

These questions must be resolved through the relevant research and architecture issues, not by silently expanding this vision.

## 11. Related project documents

- [Go-first design principles](design-principles.md)
- [Architecture overview](../architecture/overview.md)
- [Core architecture ADR](../architecture/adr/0001-core-architecture.md)
- [Framework landscape research](../research/framework-landscape.md)
- [Development roadmap](../roadmap/development-roadmap.md)
