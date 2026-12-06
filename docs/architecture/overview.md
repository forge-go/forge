# Forge Architecture Overview

**Status:** Preliminary architecture baseline. This document describes the current design direction, not an implemented system. Details remain subject to focused research and ADRs.

## 1. Purpose and architectural intent

Forge is an application framework layered on Go's standard library. It should provide integrated application conventions while remaining compatible with ordinary Go handlers, middleware, libraries, and tooling.

This overview establishes the system boundary, candidate components, intended dependency direction, and key runtime flows. It is not a final package/API specification. The documentation requirements for future designs are defined in [the documentation standard](documentation-standard.md).

## 2. System context

Forge sits between an application developer's code and Go's HTTP/runtime ecosystem. It should compose application-owned behavior with replaceable infrastructure while leaving deployment and external services under explicit application/operator control.

```mermaid
flowchart LR
    Dev[Application developer] -->|defines routes, handlers, services| App[Forge application]
    Client[HTTP client] -->|HTTP request| Runtime[Go net/http runtime]
    Runtime --> App
    App -->|uses| Domain[Application use cases]
    Domain -->|ports / interfaces| Adapters[Infrastructure adapters]
    Adapters -->|protocols| External[(Database / external services)]
    ForgeCLI[Forge CLI] -->|generates explicit Go source| App
    Ops[Operator] -->|configuration, deploy, shutdown| Runtime
```

This is a context view: it shows responsibilities and external relationships, not concrete package names or a finalized deployment topology.

## 3. Candidate component architecture

The following component view describes the intended separation of responsibilities. Package names are candidates and must be validated by M0/M1 work; the diagram must not be read as a commitment to create every package.

```mermaid
flowchart TB
    subgraph Framework["Forge framework boundary"]
      App["Application composition / lifecycle"]
      Router["Router and route registry"]
      MW["Middleware pipeline"]
      Controller["Controller dispatch / generated registration"]
      Config["Configuration"]
      CLI["CLI and generators"]
    end

    subgraph Application["Application-owned code"]
      Handler["Handlers / controllers"]
      UseCase["Application services / use cases"]
      Contracts["Ports and application contracts"]
    end

    subgraph Infrastructure["Replaceable infrastructure"]
      Adapter["Persistence / external adapters"]
      Store[("Database or external system")]
    end

    NetHTTP["net/http server and handlers"] --> App
    App --> Router
    Router --> MW
    MW --> Controller
    Controller --> Handler
    Handler --> UseCase
    UseCase --> Contracts
    Adapter -. "implements contracts" .-> Contracts
    Adapter --> Store
    Config --> App
    CLI -. "generates source; not runtime discovery" .-> Controller
```

**Boundary rules**
- Framework composition owns registration and lifecycle; it must not hide infrastructure construction inside request handlers.
- Controllers/handlers translate transport input and output. Application use cases own business workflows.
- Application contracts should not depend on a concrete database driver.
- Infrastructure adapters implement meaningful application-facing contracts.
- CLI generation produces ordinary, reviewable Go source. Runtime package scanning and dynamic controller loading are not part of the accepted baseline.
- The exact package placement of application services remains open; Forge should not force a framework package where ordinary application-owned Go code is better.

## 4. Normal HTTP request sequence

This sequence is conceptual and shows the intended request path. Exact router, middleware, controller, and service APIs remain open until their corresponding research and design issues are completed.

```mermaid
sequenceDiagram
    autonumber
    actor Client as HTTP client
    participant Server as net/http Server
    participant App as Forge App
    participant Router as Router
    participant MW as Middleware chain
    participant Handler as Controller / Handler
    participant UseCase as Application use case
    participant Port as Persistence port
    participant Adapter as Infrastructure adapter
    participant DB as Data store

    Client->>Server: HTTP request
    Server->>App: ServeHTTP(w, r)
    App->>Router: Match method + path
    Router-->>App: Route and handler
    App->>MW: Execute request pipeline
    MW->>Handler: Invoke next handler
    Handler->>UseCase: Execute use case(input)
    UseCase->>Port: Load / save through contract
    Port->>Adapter: Adapter implementation
    Adapter->>DB: Database operation
    DB-->>Adapter: Result
    Adapter-->>UseCase: Domain result / error
    UseCase-->>Handler: Outcome
    Handler-->>MW: HTTP response
    MW-->>App: Final response
    App-->>Server: Return
    Server-->>Client: HTTP status + body
```

The persistence port/adapter interaction is illustrative only. Persistence technology and exact adapter boundary have deliberately not been selected.

## 5. Request decision and failure flow

The request path must define predictable behavior for route misses, validation failures, application errors, and infrastructure failures. The following flow is a behavior checklist, not a finalized status-code mapping.

```mermaid
flowchart TD
    Start([Request received]) --> Match{Route matches?}
    Match -- No --> NotFound[Return not-found response]
    Match -- Yes --> Middleware[Run middleware]
    Middleware --> Allowed{Request allowed?}
    Allowed -- No --> Reject[Return middleware rejection]
    Allowed -- Yes --> Validate[Validate transport input]
    Validate --> Valid{Input valid?}
    Valid -- No --> BadInput[Return validation error]
    Valid -- Yes --> Execute[Run application use case]
    Execute --> Outcome{Use case outcome}
    Outcome -- Success --> Response[Map result to HTTP response]
    Outcome -- Domain error --> DomainErr[Map known application error]
    Outcome -- Dependency failure --> InfraErr[Map safe infrastructure error]
    Outcome -- Cancellation / timeout --> Cancel[Stop work and propagate cancellation]
    NotFound --> End([Response complete])
    Reject --> End
    BadInput --> End
    Response --> End
    DomainErr --> End
    InfraErr --> End
    Cancel --> End
```

The exact error taxonomy, status mapping, retry policy, and logging fields require a dedicated design before implementation. Internal infrastructure details must not leak in client responses.

## 6. Startup and shutdown lifecycle

Application composition must make ownership and cleanup explicit. The intended lifecycle is:

```mermaid
sequenceDiagram
    autonumber
    actor Operator
    participant Main as Application entry point
    participant Forge as Forge application
    participant Deps as Infrastructure dependencies
    participant HTTP as HTTP server

    Operator->>Main: Start process
    Main->>Forge: Construct with explicit dependencies
    Forge->>Deps: Initialize owned dependencies
    Deps-->>Forge: Ready or initialization error
    Forge->>HTTP: Configure handler and server limits
    Main->>HTTP: Listen and serve
    Note over Main,HTTP: Serve until shutdown signal or fatal server error
    Operator->>Main: Shutdown signal
    Main->>HTTP: Request graceful shutdown
    HTTP-->>Main: Stop accepting requests / drain in-flight work
    Main->>Forge: Close application
    Forge->>Deps: Close owned resources
    Deps-->>Forge: Cleanup result
    Forge-->>Main: Shutdown result
```

This lifecycle is a target behavior. Ownership details, timeout budgets, startup rollback, and shutdown error policy must be specified in the application/server lifecycle design.

## 7. Candidate package boundaries

These are candidates to validate, not a commitment to create every package immediately:

- `app`: application composition and lifecycle.
- `http` or `router`: route registration and HTTP dispatch.
- `middleware`: composable HTTP middleware.
- `controller`: transport-level handlers and generated registration.
- `service`: application use cases (likely application-owned rather than a mandatory framework package).
- `config`: configuration loading and precedence.
- `validate`: request-boundary validation.
- `database` / adapters: persistence integration, only after the boundary is researched.
- `cmd/forge`: CLI entry point and generators.

Package names and public/private boundaries must be reviewed before implementation.

## 8. Dependency direction and invariants

The intended direction is inward toward application behavior and stable interfaces. HTTP transport and external infrastructure should depend on application contracts where practical; core application logic should not depend directly on a specific database or server implementation.

Architectural invariants to preserve:
1. The framework integrates through standard `net/http` interfaces.
2. Route registration and generated code are deterministic and inspectable.
3. No runtime package scanning or dynamic controller loading.
4. Dependency construction and resource ownership are explicit.
5. Application behavior can be tested without a live external database.
6. Concrete infrastructure can be replaced without rewriting application use cases.
7. Shared application state must be safe for concurrent requests.
8. Cancellation and bounded shutdown must propagate through owned work.

Avoid premature abstractions: introduce interfaces at meaningful boundaries, not for every concrete type.

## 9. Persistence remains open

MongoDB and PostgreSQL are both candidate integrations. Neither is selected as the permanent or exclusive persistence model. Research should determine whether a small adapter boundary is sufficient and what typed query ergonomics are realistic in Go.

No database-specific component in the diagrams above should be interpreted as an accepted technology choice.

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

## 11. Verification strategy

As implementation begins, verify the architecture at multiple levels:
- Unit tests for route matching, middleware composition, error mapping, and use cases.
- HTTP integration tests using standard Go test primitives.
- End-to-end tests that exercise a reference resource through routing, middleware, application logic, and a replaceable adapter.
- Failure-path tests for route misses, invalid input, dependency errors, cancellation, and shutdown.
- Race tests for shared components and concurrent requests.
- Benchmarks for routing and other hot paths before performance claims are made.

## 12. Decisions, open questions, and conclusion

**Accepted baseline:** the three decisions in [ADR-0001](adr/0001-core-architecture.md): explicit generated registration, sensible defaults with explicit dependency overrides, and resource conventions alongside explicit routes.

**Still open:** router implementation, exact package/API boundaries, middleware contract, server lifecycle details, error taxonomy, persistence model/adapter, migration strategy, and observability extension points.

**Conclusion:** Forge should be a thin, explicit composition layer over Go's standard HTTP and application primitives. The architecture prioritizes understandable control flow, replaceable infrastructure, generated source that developers can inspect, and clear lifecycle ownership. The diagrams describe a proposed architecture; each unresolved boundary must be researched, specified, and recorded in an ADR before implementation is treated as settled.

## 13. Next architecture work

1. Research the Go HTTP request lifecycle and router alternatives.
2. Define package boundaries and dependency rules.
3. Specify the router contract and route conflict behavior.
4. Define application/server lifecycle ownership, including startup rollback and shutdown budgets.
5. Define middleware ordering and error propagation.
6. Record new decisions as numbered ADRs and update these diagrams when decisions change.

## Related documents

- [Documentation and design-communication standard](documentation-standard.md)
- [Go-first design principles](../vision/design-principles.md)
- [ADR-0001: Core architecture](adr/0001-core-architecture.md)
- [Development roadmap](../roadmap/development-roadmap.md)
- [30-week delivery plan](../roadmap/delivery-plan.md)
