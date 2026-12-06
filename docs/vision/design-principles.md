# Go-First Design Principles

**Status:** Baseline constraints for architecture and implementation.

## 1. Preserve Go's strengths

- Prefer ordinary Go packages, structs, interfaces, constructors, and errors.
- Use the standard library when it is sufficient.
- Keep public APIs typed and discoverable.
- Avoid framework-specific abstractions where a standard interface already works.

## 2. Explicitness over runtime magic

- No runtime package scanning or dynamic controller loading.
- CLI generators create explicit registration code.
- Dependencies are constructed and wired at application startup.
- Route registration is deterministic and inspectable.
- Reflection is allowed only where it materially improves an API and its trade-offs are documented.

## 3. Conventions with escape hatches

- Provide predictable defaults for common application structures.
- Allow explicit route declarations and dependency overrides.
- Do not expose sensitive routes merely because a resource exists.
- Detect route conflicts rather than relying on undocumented precedence.

## 4. Lifecycle and ownership

- Make resource ownership and shutdown responsibilities clear.
- Avoid hidden database connections or infrastructure initialization inside controllers.
- Support graceful HTTP server shutdown and bounded cleanup.
- Keep request-scoped data out of shared mutable application state.

## 5. Testability

- Core behavior must be testable without external infrastructure.
- Dependencies should be replaceable through constructors or narrow interfaces.
- Provide HTTP testing helpers built on standard Go testing primitives.
- Run race detection in CI for relevant packages.

## 6. Safe code generation

- Generated output must be deterministic and formatted.
- Regeneration must not silently overwrite user-owned code.
- Generated files should be identifiable and documented.
- Generators should report conflicts and provide a safe recovery path.

## 7. Security and production readiness

- Authorization must be explicit; route generation must not imply authorization.
- Validate untrusted input at boundaries.
- Use secure, documented defaults for cookies, headers, timeouts, and secrets when those features are introduced.
- Include health, observability, and graceful-shutdown considerations in production features.

## 8. Measure before optimizing

- Establish correctness and maintainability first.
- Benchmark routing and other hot paths against relevant alternatives.
- Optimize based on repeatable measurements, not assumptions.

## 9. Architecture changes are deliberate

A change to an accepted architectural constraint requires a written proposal describing the motivation, alternatives, migration impact, and consequences. Update the relevant ADR before implementation is treated as the new direction.
