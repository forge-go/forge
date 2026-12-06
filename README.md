# Forge

**The Go Application Framework**  
*Build less boilerplate. Ship better Go applications.*

Forge is an early-stage, Go-first application framework exploring a more cohesive application-development experience inspired by Rails conventions—while preserving Go's explicitness, static typing, composability, and standard-library compatibility.

> **Status:** Product, research, and architecture validation. Forge is not yet implemented and is not ready for production use. Proposed capabilities and diagrams are clearly marked as such.

## Start here

New to Forge? Follow this path:

1. **[What is Forge?](docs/vision/project-vision.md)** — the problem, intended users, product direction, MVP, and non-goals.
2. **[Design principles](docs/vision/design-principles.md)** — the constraints that guide every technical choice.
3. **[Architecture overview](docs/architecture/overview.md)** — system boundaries, proposed handler styles, request flows, and open questions.
4. **[Core architecture decision (ADR-0001)](docs/architecture/adr/0001-core-architecture.md)** — accepted decisions and their consequences.
5. **[Framework research](docs/research/README.md)** — evidence behind the design and unresolved hypotheses.
6. **[Proposed handler API (ADR-0002)](docs/architecture/adr/0002-handler-api-and-application-styles.md)** — dual handler support, optional MVC, error handling, and scaffold direction under review.
7. **[Development roadmap](docs/roadmap/README.md)** — what is being worked on now and what comes next.

For the complete documentation map, see **[Documentation guide](docs/README.md)**.

## What Forge is exploring

Forge aims to provide a coherent path for building API-first Go applications through:

- Predictable project and application conventions.
- Explicit application composition and dependency ownership.
- Standard-library-compatible HTTP integration.
- Inspectable route and controller registration.
- Safe, deterministic code generation.
- Production-conscious lifecycle and testing practices.
- A convenient native handler API alongside standard Go HTTP handlers.
- Optional MVC conventions rather than a mandatory application architecture.

These are product directions to validate—not claims that the features already exist.

## Current architectural baseline

Accepted baseline in ADR-0001:

- Build on Go's `net/http` interfaces.
- Prefer explicit, generated registration over runtime package scanning.
- Provide sensible defaults with explicit dependency overrides.
- Combine resource conventions with explicit routes and deterministic conflict handling.
- Keep infrastructure replaceable and resource ownership visible.
- Generate ordinary, reviewable Go code; never silently overwrite user-owned files.

Proposed direction under review in ADR-0002:

- Native `func(*forge.Context) error` handlers plus standard `http.Handler` interoperability.
- A concrete request-scoped Forge context.
- Functional handlers, struct-based controllers, and feature-oriented organization on one routing foundation.
- Optional MVC and constructor-based application wiring.
- Centralized error handling for native Forge handler errors.
- Minimal but convention-ready project scaffolding.

See the [architecture overview](docs/architecture/overview.md) and the linked ADRs for status, rationale, open questions, and verification requirements.

## Development status

Forge is following a research-led, 30-week plan. The active first milestone is **M0 — Product & Architecture**.

- [Milestones and delivery sequence](docs/roadmap/development-roadmap.md)
- [Detailed 30-week delivery plan](docs/roadmap/delivery-plan.md)
- [GitHub issues and work tracking](https://github.com/forge-go/forge/issues)

Implementation begins only after the relevant research and architecture decisions are reviewed. The roadmap is a plan, not a promise that future capabilities already exist.

## Contributing

Before proposing a design or implementation:

1. Read the [project vision](docs/vision/project-vision.md).
2. Check the [design principles](docs/vision/design-principles.md).
3. Review the [architecture decisions](docs/architecture/README.md), noting which are accepted and which are proposed.
4. Check [research and open questions](docs/research/README.md).
5. Follow the [documentation and design-communication standard](docs/architecture/documentation-standard.md).

Architecture changes should be discussed and recorded in an ADR before implementation is treated as the new direction.

## Project links

- [GitHub repository](https://github.com/forge-go/forge)
- [Issues](https://github.com/forge-go/forge/issues)
- [Documentation guide](docs/README.md)
