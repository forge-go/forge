# Go-First Design Principles

**Status:** Baseline constraints for architecture and implementation. Handler API details remain proposed in [ADR-0002](../architecture/adr/0002-handler-api-and-application-styles.md).

## 1. Preserve Go's strengths

- Prefer ordinary Go packages, structs, interfaces, constructors, and errors.
- Use the standard library when it is sufficient.
- Keep public APIs typed and discoverable.
- Avoid framework-specific abstractions where a standard interface already works.
- Keep `net/http` as the HTTP runtime foundation.

## 2. Explicitness over runtime magic

- No runtime package scanning or dynamic controller loading.
- CLI generators create explicit registration code.
- Dependencies are constructed and wired at application startup.
- Route registration is deterministic and inspectable.
- Reflection is allowed only where it materially improves an API and its trade-offs are documented.

## 3. Conventions without architectural constraints

- Provide predictable defaults for common application structures.
- MVC and resource conventions are optional, not mandatory.
- Support functional handlers and struct-based controllers through the same native handler contract, subject to ADR-0002 review.
- Allow feature-oriented organization without requiring a framework-specific module system.
- Allow explicit route declarations and dependency overrides.
- Do not expose sensitive routes merely because a resource exists.
- Detect route conflicts rather than relying on undocumented precedence.

## 4. HTTP interoperability

- Preserve standard `http.Request`, `http.ResponseWriter`, and `context.Context` semantics.
- Make standard `http.Handler` and `http.HandlerFunc` interoperability a core design requirement.
- A framework context may provide convenience helpers, but application services should receive standard `context.Context`.
- Document adapter limitations, response commitment, streaming, and optional ResponseWriter interfaces.
- Do not claim standard handlers participate in returned-error handling; `http.Handler` has no error return.

## 5. Lifecycle and ownership

- Make resource ownership and shutdown responsibilities clear.
- Avoid hidden database connections or infrastructure initialization inside controllers.
- Support graceful HTTP server shutdown and bounded cleanup.
- Keep request-scoped data out of shared mutable application state.
- Treat registered controller instances as potentially concurrent.

## 6. Testability

- Core behavior must be testable without external infrastructure.
- Dependencies should be replaceable through constructors or narrow interfaces.
- Provide HTTP testing helpers built on standard Go testing primitives.
- Run race detection in CI for relevant packages.
- Test native and standard HTTP handlers through the same router/middleware pipeline.

## 7. Safe code generation

- Generated output must be deterministic and formatted.
- Regeneration must not silently overwrite user-owned code.
- Generated files should be identifiable and documented.
- Generators should report conflicts and provide a safe recovery path.
- A new project should be minimal but convention-ready: runnable, understandable, and accompanied by one small example vertical slice.

## 8. Security and production readiness

- Authorization must be explicit; route generation must not imply authorization.
- Validate untrusted input at boundaries.
- Use secure, documented defaults for cookies, headers, timeouts, and secrets when those features are introduced.
- Include health, observability, and graceful-shutdown considerations in production features.

## 9. Measure before optimizing

- Establish correctness and maintainability first.
- Benchmark routing and other hot paths against relevant alternatives.
- Optimize based on repeatable measurements, not assumptions.

## 10. Architecture changes are deliberate

A change to an accepted architectural constraint requires a written proposal describing the motivation, alternatives, migration impact, and consequences. Update the relevant ADR before implementation is treated as the new direction.
