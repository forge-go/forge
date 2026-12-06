# Framework Landscape Research

**Status:** Research plan — findings not yet validated  
**Last reviewed:** 2026-12-06

## Purpose

Determine what Forge can credibly improve compared with existing Go frameworks and assembling an application from standard Go packages. Do not claim differentiation until this research is complete.

## Comparators to study

| Project | Research focus | Starting point |
|---|---|---|
| Buffalo | Integrated Rails-like Go application workflow, generators, conventions, persistence | https://gobuffalo.io/ |
| Beego | Full-stack framework conventions, modules, ORM, tooling | https://beego.wiki/ |
| Gin | HTTP routing, middleware, ecosystem, performance claims | https://gin-gonic.com/ |
| Echo | HTTP framework API, middleware, extensibility | https://echo.labstack.com/ |
| Fiber | Express-inspired API, runtime and compatibility trade-offs | https://gofiber.io/ |
| Go standard library | ServeMux, net/http interfaces, request lifecycle, testing | https://pkg.go.dev/net/http |

## Questions to answer for each comparator

1. What does the project provide out of the box?
2. How are routes declared and conflicts handled?
3. How are controllers/handlers organized and discovered?
4. How are dependencies constructed and replaced?
5. What code generation or CLI workflows exist?
6. What persistence, migration, validation, and authentication choices are built in?
7. How does it integrate with `net/http` and standard Go middleware?
8. What are its maintenance activity, release cadence, compatibility policy, and community signals?
9. What are its strengths and limitations for the target use cases?
10. Which user problem remains unsolved, if any?

## Required evidence format

For every research update, record:

- Source URL and access date.
- Directly observed facts, separated from interpretation.
- Version or release context where relevant.
- Strengths and limitations.
- Implications for Forge.
- Unknowns that need validation.

Prefer official documentation and repositories for implementation facts. Use independent developer feedback to understand experience, but treat anecdotes as anecdotal evidence.

## Initial hypotheses (not findings)

- Forge may differentiate through explicit generated code, dependency ownership, and production lifecycle discipline.
- API-first scaffolding may provide a narrow first workflow to validate.
- A framework that simply combines an existing router, ORM, and CLI may not be sufficiently differentiated.

## Research tasks

- Complete a Buffalo feature and architecture review.
- Compare Beego's conventions and integrated tooling.
- Compare Gin, Echo, Fiber, and `net/http` for routing/middleware ergonomics.
- Inspect release activity and maintenance health.
- Interview or gather feedback from potential users before expanding scope.

## Decision gate

Do not finalize public positioning or claim a unique market gap until the comparator matrix and user validation are complete.
