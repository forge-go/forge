# Forge Architecture Overview

**Status:** Preliminary architecture baseline. Details remain subject to focused research and ADRs.

## Architectural intent

Forge is an application framework layered on Go's standard library. It should provide integrated application conventions while remaining compatible with ordinary Go handlers, middleware, libraries, and tooling.

## Conceptual request flow

```text
HTTP client
    |
net/http server
    |
Forge application (implements http.Handler)
    |
Router / route registration
    |
Middleware pipeline
    |
Controller handler
    |
Application service
    |
Persistence or external adapter
    |
HTTP response
```

This is a conceptual flow, not a finalized package diagram.

## Baseline decisions

- HTTP compatibility: application integration should use `net/http` interfaces.
- Controller discovery: CLI-generated explicit registration; no runtime scanning.
- Dependency management: sensible defaults with explicit overrides and constructor-based wiring.
- Routing: resource conventions plus explicit routes, with deterministic registration and conflict detection.
- Layering: controllers handle transport concerns; services hold application use cases; infrastructure adapters implement external capabilities.
- Lifecycle: application startup and shutdown own infrastructure initialization and cleanup.

## Candidate package boundaries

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

## Dependency direction

The intended direction is inward toward application behavior and stable interfaces. HTTP transport and external infrastructure should depend on application contracts where practical; core application logic should not depend directly on a specific database or server implementation.

Avoid premature abstractions: introduce interfaces at meaningful boundaries, not for every concrete type.

## Persistence remains open

MongoDB and PostgreSQL are both candidate integrations. Neither is selected as the permanent or exclusive persistence model. Research should determine whether a small adapter boundary is sufficient and what typed query ergonomics are realistic in Go.

## Operational requirements

- Explicit startup and shutdown.
- Graceful HTTP server shutdown.
- Bounded timeouts and cleanup.
- Structured error handling.
- Testable configuration.
- Health/readiness semantics when infrastructure dependencies are introduced.
- Race-safe shared application components.

## Next architecture work

1. Research the Go HTTP request lifecycle and router alternatives.
2. Define package boundaries and dependency rules.
3. Specify the router contract and route conflict behavior.
4. Define application/server lifecycle ownership.
5. Record any new decisions as numbered ADRs.
