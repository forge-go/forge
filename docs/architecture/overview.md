# Forge Architecture Overview

**Status:** Preliminary architecture baseline. This document describes the current design direction, not an implemented system. Handler API and application-style details are proposed in [ADR-0002](adr/0002-handler-api-and-application-styles.md), not yet accepted as a stable public API.

## 1. Purpose and architectural intent

Forge is an application framework layered on Go's standard library. It should provide integrated application conventions while remaining compatible with ordinary Go handlers, middleware, libraries, and tooling.

The architectural goal is one small HTTP foundation with multiple application organization choices. Developers may use functional handlers, struct-based controllers, or feature-oriented organization. MVC is a supported convention, not a mandatory architecture.

This overview establishes system boundaries, candidate components, intended dependency direction, and key runtime flows. It is not a final package/API specification.

## 2. System context

Forge sits between application code and Go's HTTP/runtime ecosystem. It composes application-owned behavior with replaceable infrastructure while leaving deployment and external services under explicit application/operator control.

```mermaid
flowchart LR
    Dev[Application developer] -->|routes, handlers, services| App[Forge application]
    Client[HTTP client] -->|HTTP request| Runtime[Go net/http runtime]
    Runtime --> App
    App -->|uses| Domain[Application use cases]
    Domain -->|ports / interfaces| Adapters[Infrastructure adapters]
    Adapters -->|protocols| External[(Database / external services)]
    CLI[Forge CLI] -->|generates explicit Go source| App
    Ops[Operator] -->|configuration, deploy, shutdown| Runtime
```

This is a context view, not a package diagram or deployment topology.

## 3. Candidate component architecture

Package names remain candidates. The diagram shows responsibilities and boundaries, not a commitment to create every package.

```mermaid
flowchart TB
    subgraph Framework["Forge framework boundary"]
      App["Application composition / lifecycle"]
      Router["Router and route registry"]
      Middleware["Shared middleware pipeline"]
      Context["Request-scoped Forge Context"]
      ErrorBoundary["Native handler error boundary"]
      CLI["CLI and generators"]
    end

    subgraph Application["Application-owned code"]
      Functional["Functional handlers"]
      Controllers["Struct-based controllers"]
      UseCases["Application services / use cases"]
      Contracts["Application-owned contracts"]
    end

    subgraph Interop["Standard Go interoperability"]
      StandardHandler["http.Handler / http.HandlerFunc"]
      NetHTTP["http.Request + http.ResponseWriter"]
    end

    subgraph Infrastructure["Replaceable infrastructure"]
      Adapters["Persistence / external adapters"]
      Store[("Database / external system")]
    end

    NetHTTP --> App
    App --> Router
    Router --> Middleware
    Middleware --> Adapter
    Adapter --> Dispatch{"Handler kind"}
    Dispatch -->|native Forge handler| ErrorBoundary
    ErrorBoundary --> Functional
    ErrorBoundary --> Controllers
    Dispatch -->|standard Go handler| StandardHandler
    Context -->|request-scoped input| Functional
    Context -->|request-scoped input| Controllers
    StandardHandler --> NetHTTP
    Functional --> UseCases
    Controllers --> UseCases
    UseCases --> Contracts
    Adapters -. "implements contracts" .-> Contracts
    Adapters --> Store
    CLI -. "generates source; no runtime discovery" .-> Router
```

**Boundary rules**
- Forge uses Go's `net/http` server and handler contracts as its runtime foundation.
- Native Forge handlers may use a request-scoped concrete `*forge.Context` and return an error; this is proposed in ADR-0002.
- Standard `http.Handler` handlers remain usable through a documented adapter boundary.
- Both handler styles should share route registration and middleware composition; their error contracts are not identical.
- Controllers/handlers translate transport input/output. Application use cases own business workflows.
- Application contracts should not depend on a concrete database driver.
- Infrastructure adapters implement meaningful application-facing contracts.
- CLI generation produces ordinary, reviewable Go source. Runtime package scanning and dynamic controller loading are not part of the accepted baseline.
- The exact package placement of application services remains open.

## 4. Handler styles and application organization

Forge should not equate the framework with MVC. The same route registration and HTTP pipeline should support:

| Style | Example shape | Suitable use |
|---|---|---|
| Functional | `func(*forge.Context) error` | Small APIs, webhooks, simple endpoints |
| Struct-based controller | Method with the same handler signature | Related endpoints with constructor-injected dependencies |
| Feature-oriented | Feature package registers its own routes | Larger applications organized by business capability |
| Standard Go handler | `http.Handler` / `http.HandlerFunc` | Existing middleware, libraries, and legacy handlers |

A feature-oriented layout is an organization convention, not a separate runtime. A feature can choose functional handlers or controller structs internally.

MVC/resource generators may provide a Rails-like workflow, but applications must not be required to create controllers, services, or repositories when they do not need them.

## 5. Normal HTTP request sequence

This sequence is conceptual. The exact router, middleware, adapter, and error APIs remain open until the corresponding research and design work is complete.

```mermaid
sequenceDiagram
    autonumber
    actor Client as HTTP client
    participant Server as net/http Server
    participant Router as Forge router
    participant MW as Shared middleware
    participant Adapter as Handler adapter
    participant Handler as Native or standard handler
    participant UseCase as Application use case
    participant Port as Application contract
    participant Infra as Infrastructure adapter

    Client->>Server: HTTP request
    Server->>Router: ServeHTTP(w, r)
    Router->>Router: Match method and path
    Router->>MW: Enter middleware pipeline
    MW->>Adapter: Invoke registered handler
    Adapter->>Handler: Dispatch native Forge or http.Handler
    opt Native Forge handler
      Handler->>UseCase: Call with r.Context()
      UseCase->>Port: Execute contract
      Port->>Infra: Adapter implementation
      Infra-->>UseCase: Result or application error
      UseCase-->>Handler: Outcome
      Handler-->>Adapter: Return error or nil
      Adapter->>Adapter: Apply centralized error policy if needed
    end
    opt Standard net/http handler
      Handler->>Handler: Write response using ResponseWriter
    end
    Adapter-->>MW: Return
    MW-->>Server: Complete response
    Server-->>Client: HTTP response
```

Important distinction: `http.Handler.ServeHTTP` has no error return. A standard handler writes its response through `http.ResponseWriter`; Forge's returned-error handling applies only to native Forge handlers unless an application explicitly adapts errors itself.

## 6. Request decision and failure flow

The following is a behavior checklist, not a finalized status-code mapping.

```mermaid
flowchart TD
    Start([Request received]) --> Match{Route matches?}
    Match -- No --> NotFound[Not-found response]
    Match -- Yes --> MW[Run shared middleware]
    MW --> Allowed{Request allowed?}
    Allowed -- No --> Reject[Middleware writes or rejects]
    Allowed -- Yes --> Kind{Handler kind}
    Kind -- Forge --> Native[Invoke native Forge handler]
    Kind -- net/http --> Standard[Invoke standard handler]
    Native --> Returned{Returned error?}
    Returned -- No --> Done[Response complete]
    Returned -- Yes --> Committed{Response already committed?}
    Committed -- No --> Map[Central error policy]
    Committed -- Yes --> Report[Log/report; do not write a second response]
    Standard --> StandardOwns[Standard handler owns response writing]
    NotFound --> End([Request complete])
    Reject --> End
    Map --> End
    Report --> End
    Done --> End
    StandardOwns --> End
```

The exact error taxonomy, mapping precedence, panic policy, response-commit tracking, and logging fields require a dedicated design. Internal infrastructure details must not leak in client responses.

## 7. Startup and shutdown lifecycle

Application composition must make ownership and cleanup explicit.

```mermaid
sequenceDiagram
    autonumber
    actor Operator
    participant Main as Application entry point
    participant App as Forge application
    participant Deps as Application dependencies
    participant Server as net/http Server

    Operator->>Main: Start process
    Main->>Deps: Construct infrastructure and services
    Deps-->>Main: Dependencies or initialization error
    Main->>App: Construct app and register handlers
    App->>Server: Expose handler to configured server
    Main->>Server: Listen and serve
    Operator->>Main: Shutdown signal
    Main->>Server: Graceful Shutdown(ctx)
    Server-->>Main: Stop accepting / drain requests
    Main->>Deps: Close application-owned resources
    Deps-->>Main: Cleanup result
```

This target lifecycle intentionally places dependency construction and ownership in application code. Forge should define server lifecycle helpers without silently taking ownership of arbitrary application resources.

## 8. Dependency direction and invariants

The intended direction is inward toward application behavior and stable contracts.

1. Use `net/http` as the HTTP runtime foundation.
2. Keep native Forge handlers and standard HTTP handlers interoperable.
3. Keep request-scoped data out of shared mutable application state.
4. Keep route registration deterministic and inspectable.
5. Do not use runtime package scanning or dynamic controller loading.
6. Construct dependencies explicitly in the application.
7. Keep application use cases independent of concrete database drivers.
8. Propagate request cancellation through standard `context.Context`.
9. Treat MVC as optional; functional handlers remain first-class.
10. Keep generated source deterministic and never silently overwrite user-owned files.

## 9. Persistence remains open

MongoDB and PostgreSQL remain candidate integrations. Neither is selected as the permanent or exclusive persistence model. Research should determine whether a small adapter boundary is sufficient and what typed query ergonomics are realistic in Go.

## 10. Operational and security requirements

- Explicit startup and shutdown, including ownership and cleanup.
- Graceful HTTP server shutdown with bounded timeouts.
- Request cancellation propagation.
- Structured error handling with safe client-facing messages.
- Testable configuration and documented precedence.
- Health/readiness semantics when infrastructure dependencies are introduced.
- Race-safe shared application components.
- Explicit authorization; route generation must never imply authorization.
- Validate untrusted input at boundaries.
- Avoid logging secrets or sensitive request data.
- Preserve relevant ResponseWriter capabilities when wrapping standard handlers.

## 11. Verification strategy

- Contract tests for native Forge and standard HTTP handlers.
- Unit tests for route matching, middleware composition, error mapping, and use cases.
- HTTP integration tests using standard Go test primitives.
- Failure-path tests for route misses, invalid input, dependency errors, cancellation, and shutdown.
- Response-writer compatibility tests for optional interfaces and streaming.
- Race tests for shared components and concurrent requests.
- Scaffold golden tests and clean-checkout build/test of generated projects.
- Benchmarks for routing and adapters before performance claims.

## 12. Decisions, open questions, and conclusion

**Accepted baseline:** [ADR-0001](adr/0001-core-architecture.md) covers explicit generated registration, explicit dependency ownership, and resource conventions with explicit routes.

**Proposed direction:** [ADR-0002](adr/0002-handler-api-and-application-styles.md) proposes a concrete request-scoped context, dual handler support, optional MVC, centralized errors for native handlers, and minimal convention-ready scaffolding.

**Still open:** router implementation, exact handler adapter contract, middleware ordering, response-writer behavior, error taxonomy, server lifecycle details, package boundaries, persistence, migrations, and observability extension points.

**Conclusion:** Forge should be a thin, explicit composition layer over Go's standard HTTP and application primitives. It should offer useful conventions without imposing one application architecture. All proposed APIs and diagrams remain subject to research, review, and acceptance before implementation.

## Related documents

- [ADR-0001: Core architecture](adr/0001-core-architecture.md)
- [ADR-0002: Handler API and application styles (proposed)](adr/0002-handler-api-and-application-styles.md)
- [Framework architecture direction review](../research/architecture-direction-review.md)
- [Framework landscape research](../research/framework-landscape.md)
- [Go-first design principles](../vision/design-principles.md)
- [Documentation standard](documentation-standard.md)
- [30-week delivery plan](../roadmap/delivery-plan.md)
