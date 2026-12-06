# Handler API and Application Styles

- **Status:** Proposed
- **Date:** 2026-12-07
- **Decision owners:** Forge maintainers
- **Scope:** HTTP handler API, context boundary, application organization, and scaffold defaults

## Context

Forge wants to offer a Rails-inspired, convention-led developer experience without requiring every application to adopt MVC. Existing Go frameworks demonstrate useful handler ergonomics, but they differ in HTTP runtime, context API, routing, and integration contracts.

This proposal records the direction explored during M0. It is not an implementation specification and does not claim that the APIs below exist.

## Proposed decision 1: Keep net/http as the runtime foundation

Forge should be built on Go's `net/http` server and handler contracts.

- Preserve ordinary `http.Request`, `http.ResponseWriter`, and `context.Context` semantics.
- Do not replace the HTTP runtime with fasthttp.
- Make standard-library handler interoperability a first-class requirement, not an afterthought.
- Benchmark before making performance claims.

**Rationale:** `net/http` provides standard interfaces and broad compatibility. Fiber demonstrates useful developer ergonomics, but Fiber v3 is based on fasthttp; its adaptor package provides interoperability rather than making Fiber handlers identical to native net/http handlers.

## Proposed decision 2: Offer a native Forge handler plus standard HTTP handlers

The candidate native handler contract is:

```go
type HandlerFunc func(*Context) error
```

A Forge route should accept both:
- Native Forge handlers, including controller methods with the same signature.
- Standard `http.Handler` / `http.HandlerFunc` handlers.

Both should enter the same route and middleware execution model through a documented adapter boundary.

### Compatibility requirements

- Standard handlers receive the original request and response-writer semantics expected by net/http.
- Request cancellation and deadlines remain available through `r.Context()`.
- Route parameters and request-scoped metadata must have documented behavior when crossing the adapter boundary.
- The adapter must not claim that standard handlers return errors; only native Forge handlers participate in Forge's returned-error path.
- Middleware order, panic recovery, response commitment, streaming, flushing, hijacking, and double-write behavior require explicit tests and documentation.
- Avoid unnecessary buffering or copying. Any unavoidable adapter limitation must be documented.

## Proposed decision 3: Use a concrete, request-scoped Forge Context initially

The candidate API uses a concrete `*forge.Context`, wrapping the current request and response writer and exposing narrowly scoped helpers.

Potential methods include:
- `Request() *http.Request`
- `Context() context.Context`
- `Param(name string) string`
- `Query(name string) string`
- `JSON(status int, value any) error`

This is a candidate API, not a finalized method list.

The Context must be request-scoped and must not be retained after the handler returns or used concurrently unless a specific operation is documented as safe. Application services should receive the standard `context.Context`, not depend on `*forge.Context`.

**Open design work:** response commitment tracking, serialization failures, route parameter access, typed request-scoped values, streaming, and interaction with standard handlers.

## Proposed decision 4: Do not mandate MVC

Forge should support multiple application styles on the same HTTP foundation:

1. Functional handlers for small services, webhooks, and simple endpoints.
2. Struct-based controllers with constructor-injected dependencies for related business endpoints.
3. Feature/module-oriented organization for larger applications, where a feature may contain routes, handlers, services, and adapters.

These are application organization choices, not separate routing engines. A function and a controller method should be registerable through the same native handler contract.

MVC/resource generators may provide a Rails-like workflow, but MVC must remain optional. Forge must not require controller structs, service layers, or repositories when they do not add value.

## Proposed decision 5: Keep construction and dependency ownership in the application

Continue the accepted ADR-0001 direction:
- The application constructs repositories, services, controllers, and other dependencies.
- Constructors receive dependencies explicitly.
- Infrastructure implementations are replaceable behind meaningful application-owned contracts.
- Forge does not introduce a runtime dependency container or construct application services by reflection.

A controller instance registered at startup may serve concurrent requests. Controller fields should hold long-lived dependencies, not mutable per-request state. Request data belongs in the request context or local variables.

## Proposed decision 6: Centralize errors from native Forge handlers

Native Forge handlers return errors. Forge should provide a centralized error boundary that maps known application errors to safe HTTP responses.

The following remain open and must be designed before implementation:
- Error taxonomy and mapping precedence.
- Application override hooks.
- Default response format and disclosure policy.
- Logging and correlation identifiers.
- Behavior when a response has already been committed.
- Panic recovery and interaction with middleware.
- Standard `http.Handler` errors cannot be returned through `ServeHTTP`; standard handlers own their response-writing behavior.

Controllers should not duplicate HTTP error mapping for every application error, but the framework must not hide unexpected internal failures from operators.

## Proposed decision 7: Generate a minimal but convention-ready application

The candidate `forge new` experience should create:
- A runnable `cmd/server` entry point.
- A small application composition/wiring file.
- Explicit route registration.
- A health or example endpoint.
- One small vertical-slice example that demonstrates the recommended path without forcing all applications to retain it.
- Tests and concise README instructions.

Keep optional directories and components out until requested. Provide generators for additional controllers, handlers, resources, or features. Generated code must be deterministic, inspectable, and safe to regenerate under ADR-0001.

## Conceptual request architecture

```mermaid
flowchart TB
    Client[HTTP client] --> Server[Go net/http Server]
    Server --> Router[Forge router]
    Router --> Pipeline[Shared middleware pipeline]
    Pipeline --> Dispatch{Handler kind}
    Dispatch -->|Native Forge| ForgeHandler[func(*forge.Context) error]
    Dispatch -->|Standard Go| StandardHandler[http.Handler / http.HandlerFunc]
    ForgeHandler --> ForgeContext[Request-scoped *forge.Context]
    ForgeContext --> UseCase[Application use case]
    StandardHandler --> StandardIO[http.Request + http.ResponseWriter]
    UseCase --> Ports[Application-owned contracts]
    Ports --> Adapters[Replaceable infrastructure adapters]
    Adapters --> External[(Database / external services)]
    ForgeHandler --> ErrorBoundary[Central Forge error boundary]
    ErrorBoundary --> Response[HTTP response]
    StandardIO --> Response
```

This diagram is conceptual. The exact middleware placement, adapter mechanics, and error boundary behavior are still proposed.

## Application-style comparison

| Style | Best fit | Dependency approach | Forge support |
|---|---|---|---|
| Functional handlers | Small APIs, webhooks, simple endpoints | Closure or explicit function composition; avoid hidden globals | First-class |
| Struct-based controllers | Related endpoints with shared long-lived dependencies | Constructor injection | First-class, optional |
| Feature/module organization | Larger applications organized by business capability | Feature-owned constructors and explicit app composition | Convention/generator guidance |
| Standard net/http handlers | Existing libraries, middleware, legacy handlers | Standard Go construction | First-class interoperability |

## Alternatives considered

### Framework-only context handlers

A framework-specific handler API is convenient, but requiring it would make existing `http.Handler` code harder to reuse. Keep it as a native option, not the only option.

### Standard handlers only

Using only `http.Handler` maximizes compatibility but does not provide the higher-level response helpers and returned-error convention being explored for Forge. Supporting both provides an escape hatch, at the cost of adapter complexity.

### Mandatory MVC

Mandatory MVC would make the framework more prescriptive than Go applications require. Keep conventions and generators optional.

### Runtime dependency container

A container could reduce repetitive wiring but would add construction rules, lifecycle behavior, and potential runtime resolution failures. Prefer explicit application composition.

### fasthttp runtime

Fiber demonstrates a different runtime trade-off and offers net/http adapters. Forge's current product constraints prioritize standard-library semantics and compatibility over adopting a different HTTP engine. Revisit only with evidence and a separate ADR.

## Consequences and risks

**Benefits**
- One routing and middleware foundation supports multiple handler styles.
- Existing Go HTTP code can be reused.
- MVC productivity is available without forcing MVC.
- Application dependencies and infrastructure ownership remain visible.
- Native handlers can return errors for centralized handling.

**Costs and risks**
- Dual handler support increases adapter and test complexity.
- Response-writer wrappers can accidentally break optional interfaces such as Flusher or Hijacker.
- Context helpers can obscure standard request lifecycle if designed carelessly.
- A centralized error handler must account for already-committed responses.
- Too many scaffolded files would undermine the minimal-project goal.

## Verification required before acceptance

- Contract tests for native and standard handlers on the same router.
- Tests for route parameters, query access, request cancellation, and deadlines.
- Middleware ordering and short-circuit tests for both handler types.
- ResponseWriter optional-interface compatibility tests (Flush, Hijack, Unwrap/ResponseController where applicable).
- Error mapping, response commitment, panic recovery, and double-write tests.
- Race tests proving request data is not shared through controller fields.
- Scaffold golden tests and a clean-checkout build/test of the generated app.
- A reference application demonstrating functional and controller styles.

## References

Accessed 2026-12-07. See [framework landscape research](../../research/framework-landscape.md) for the comparison plan and evidence status.

- Go `net/http` package: https://pkg.go.dev/net/http
- Gin routing: https://gin-gonic.com/en/docs/routing/
- Gin middleware: https://gin-gonic.com/en/docs/middleware/
- Gin request context and cancellation: https://gin-gonic.com/en/docs/server-config/context/
- Echo context: https://echo.labstack.com/guide/context/
- Echo middleware: https://echo.labstack.com/cookbook/middleware/
- Fiber v3 adaptor: https://docs.gofiber.io/middleware/adaptor/
- Buffalo directory structure: https://gobuffalo.io/documentation/getting_started/directory-structure/
- Buffalo documentation: https://gobuffalo.io/documentation/

## Status and next actions

This ADR is **proposed**, not accepted. It does not authorize implementation of a stable public API.

1. Complete the framework landscape comparison and maintenance review.
2. Research middleware contracts, route groups, and adapter semantics.
3. Specify the router/handler adapter contract and response-writer behavior.
4. Review this proposal against the reference application.
5. Accept, amend, or reject it through maintainer review before M1 implementation.
