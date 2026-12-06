# Forge

**The Go Application Framework**  
*Build less boilerplate. Ship better Go applications.*

Forge is an early-stage, Go-first application framework exploring a Rails-inspired developer experience while preserving Go's explicitness, static typing, performance, and standard-library compatibility.

> **Project status:** Architecture and research phase. APIs are not stable and the framework is not ready for production use.

## Project direction

Forge aims to provide a coherent way to build API-first Go applications through conventions, generators, explicit dependency wiring, and production-conscious defaults. It is not intended to recreate Rails internals or replace Go's standard HTTP stack.

## Current architecture principles

- Integrate with `net/http`.
- Generate explicit, inspectable controller registration; no runtime package scanning.
- Provide sensible defaults with explicit dependency overrides.
- Support resource conventions and explicit routes with deterministic conflict handling.
- Keep infrastructure replaceable and lifecycle ownership clear.
- Make generated code deterministic and safe to regenerate.

## Documentation

- [Project vision](docs/vision/project-vision.md)
- [Go-first design principles](docs/vision/design-principles.md)
- [Architecture overview](docs/architecture/overview.md)
- [ADR-0001: Core architecture](docs/architecture/adr/0001-core-architecture.md)
- [Framework landscape research](docs/research/framework-landscape.md)
- [Development roadmap](docs/roadmap/development-roadmap.md)

## Roadmap

The project is organized into milestones:

1. **M0 — Product & Architecture:** scope, research, principles, package boundaries, engineering standards.
2. **M1 — HTTP Foundation:** application composition, server lifecycle, routing, middleware, context, testing.
3. **M2 — MVC Foundation:** controllers, services, resource routes, errors, JSON, validation.
4. **M3 — Persistence:** adapter boundaries, typed data access, migrations.
5. **M4 — CLI & Code Generation:** project scaffolding and safe generators.
6. **M5 — Production Capabilities:** auth, jobs, caching, messaging, observability.
7. **M6 — Release Engineering:** docs, examples, compatibility, quality gates, release.

See the [detailed roadmap](docs/roadmap/development-roadmap.md) and [GitHub issues](https://github.com/forge-go/forge/issues).

## Important

Forge is experimental. Expect architecture and APIs to evolve as research and prototypes validate the design. Decisions that affect public architecture are recorded as ADRs.

## Contributing

Contribution guidance is being established during M0. Before proposing a substantial implementation, please review the vision, design principles, and relevant ADRs.
