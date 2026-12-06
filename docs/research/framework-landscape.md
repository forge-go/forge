# Framework Landscape Research

**Status:** In progress — preliminary design findings recorded; full comparison and maintenance review incomplete.  
**Last reviewed:** 2026-12-07

## Purpose

Determine what Forge can credibly improve compared with existing Go frameworks and assembling an application from standard Go packages. Do not claim differentiation until this research is complete.

## Comparators and current research status

| Project | What it helps us examine | Current evidence status |
|---|---|---|
| Buffalo | Integrated Rails-like workflow, generators, MVC conventions, persistence and full-stack tooling | Initial feature/structure review; deeper maintenance and trade-off review pending |
| Beego | Full-stack conventions, MVC, routing modes, modular components and tooling | Initial conceptual review; source/version and maintenance verification pending |
| Gin | HTTP routing, middleware, context ergonomics, ecosystem and performance claims | Official routing/middleware docs reviewed; full comparison pending |
| Echo | HTTP handler/context ergonomics, middleware, errors and standard HTTP integration | Context/middleware docs reviewed; full runtime and version review pending |
| Fiber | Express-inspired API, fasthttp runtime, adapters and compatibility trade-offs | v3 adaptor/runtime docs reviewed; maintenance and benchmark review pending |
| Go standard library | `net/http`, request lifecycle, handlers, context, testing and server ownership | Official package documentation reviewed; design implications still being consolidated |

## Preliminary findings (not final conclusions)

### Integrated application frameworks

Buffalo and Beego demonstrate that Go frameworks can provide more than routing: conventions, project structure, generators, controller organization, and integrated capabilities. This is relevant to Forge's Rails-inspired developer-experience goal.

- Buffalo documents a conventional project structure with an `actions` controller area, a `cmd` entry point, and optional database, asset, task, and template directories.
- Beego offers a broader full-stack MVC and modular framework approach. Its automatic routing is a useful example of convenience that can involve discovery/reflection trade-offs.

**Forge implication:** adopt predictable conventions and useful scaffolding, but keep generated output inspectable and optional capabilities modular. Do not infer that Forge has a unique market position from this comparison alone.

### HTTP-focused frameworks

- Gin documents method/path routing, route groups, and middleware at global, group, and per-route levels. Its middleware chain uses `Next` to continue execution.
- Echo exposes a context-based handler API with request/response helpers and middleware. Its current documentation uses a concrete context passed to handlers.
- Fiber v3 uses fasthttp as its underlying runtime and documents an adaptor package for interoperability with `net/http`. Adapted standard handlers retain standard-library semantics and do not gain Fiber context functionality; the adapter has compatibility/performance trade-offs.

**Forge implication:** a convenient framework context is a viable developer-experience choice, but it does not require replacing `net/http`. The runtime choice and handler API choice are separate architectural decisions.

### Go standard library

The `net/http` Handler contract is `ServeHTTP(ResponseWriter, *Request)`. It has no returned error value. A handler completes its response by writing through the ResponseWriter and returning. Request context carries cancellation/deadline signals and should be propagated to downstream operations.

**Forge implication:** if Forge adds a native `func(*forge.Context) error` handler, it must document how that contract differs from `http.Handler`. Standard handlers can be adapted into the router, but they cannot participate in returned-error propagation without an explicit application-defined convention.

## Preliminary design comparison

This table captures the design direction being evaluated, not a complete feature audit or benchmark.

| Concern | Buffalo / Beego | Gin | Echo | Fiber v3 | Standard `net/http` | Forge proposal |
|---|---|---|---|---|---|---|
| Primary scope | Integrated/full-stack application framework | HTTP framework | HTTP framework | Express-inspired HTTP framework | HTTP primitives | API-first application framework |
| Handler ergonomics | Controller/action conventions | `*gin.Context` | `*echo.Context` | `fiber.Ctx` | `http.Handler` | Native `*forge.Context` plus standard handlers |
| Runtime foundation | Framework-specific composition | net/http-based | net/http-based | fasthttp | Standard implementation | net/http |
| Middleware | Integrated | Global/group/route | Middleware ecosystem | Middleware ecosystem | Handler composition | Shared pipeline; contract to be designed |
| MVC requirement | Stronger conventions | Not required | Not required | Not required | None | Optional |
| Project scaffolding | Integrated generators/tooling | Not central to core router | CLI/tooling ecosystem varies | CLI/tooling ecosystem varies | None built in | Minimal convention-ready scaffold proposed |
| Dependency ownership | Framework/application patterns vary | Application-defined | Application-defined | Application-defined | Application-defined | Application-owned explicit wiring |
| Standard handler reuse | Verify per integration | Verify exact adapter/API | Verify exact adapter/API | Explicit adaptor documented | Native | First-class requirement, design/tests pending |

Do not interpret this matrix as a ranking. It identifies the architectural choices Forge must validate.

## Forge's current working direction

The following decisions reflect the design discussions and are proposed for validation. They are not all accepted public API decisions.

1. Keep Go `net/http` as the runtime foundation.
2. Explore a concrete, request-scoped `*forge.Context` for native handlers.
3. Support both native Forge handlers and standard `http.Handler` / `http.HandlerFunc` handlers through one router/middleware foundation.
4. Treat MVC as optional. Support functional handlers, struct-based controllers, and feature-oriented organization.
5. Use constructor injection and application-owned dependency wiring; avoid a runtime dependency container.
6. Return errors from native Forge handlers and centralize their HTTP error mapping. Standard handlers retain their normal response-writing contract.
7. Generate a minimal but convention-ready project with one small vertical slice and optional generators.
8. Keep route registration explicit and generated source deterministic and inspectable.

See [ADR-0002: Handler API and application styles](../architecture/adr/0002-handler-api-and-application-styles.md) for the proposed design, alternatives, risks, and verification requirements.

## What remains incomplete

- Complete the Buffalo and Beego feature/architecture reviews.
- Verify exact current versions and release/maintenance signals for every comparator.
- Review Gin, Echo, and Fiber routing conflict behavior and middleware composition in comparable detail.
- Inspect standard-handler interoperability and ResponseWriter behavior for the proposed dual-handler design.
- Compare validation, error handling, testing, persistence, CLI, and project-generation workflows.
- Gather developer feedback; documentation comparison alone cannot establish an unmet market need.
- Update or reject Forge differentiation hypotheses using the full evidence set.

## Evidence sources

Official documentation and package references accessed 2026-12-07. Version context must be checked again before implementation decisions.

| Project / topic | Source |
|---|---|
| Buffalo documentation | https://gobuffalo.io/documentation/ |
| Buffalo directory structure | https://gobuffalo.io/documentation/getting_started/directory-structure/ |
| Beego official repository and feature overview | https://github.com/beego/beego |
| Beego routing and AutoRouter behavior | https://github.com/beego/beedoc/blob/master/en-US/mvc/controller/router.md |
| Gin routing | https://gin-gonic.com/en/docs/routing/ |
| Gin middleware | https://gin-gonic.com/en/docs/middleware/ |
| Gin request context/cancellation | https://gin-gonic.com/en/docs/server-config/context/ |
| Echo documentation | https://echo.labstack.com/docs |
| Echo context | https://echo.labstack.com/guide/context/ |
| Echo middleware | https://echo.labstack.com/cookbook/middleware/ |
| Fiber v3 adaptor | https://docs.gofiber.io/middleware/adaptor/ |
| Go net/http package | https://pkg.go.dev/net/http |

## Research tasks

- Complete Buffalo feature and architecture review.
- Complete Beego conventions, routing, and modularity review.
- Compare Gin, Echo, Fiber, and `net/http` for routing/middleware ergonomics and compatibility.
- Inspect release activity and maintenance health using repositories and release history.
- Gather feedback from potential users before expanding scope.

## Decision gate

Do not finalize public positioning or claim a unique market gap until the comparator matrix, maintenance review, and user validation are complete. Research findings inform ADRs; they do not silently override accepted decisions.
