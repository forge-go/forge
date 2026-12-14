# Research and evidence

This section explains **what Forge is investigating before committing to more architecture or implementation**.

## Read in this order

1. [Rails philosophy](rails-philosophy.md) — Rails conventions, official evidence, Go suitability, and links to Forge decisions.
2. [Framework landscape](framework-landscape.md) — comparators, research questions, preliminary findings, evidence rules, and remaining gaps.
3. [Buffalo framework analysis](buffalo-analysis.md) — integrated application workflow, conventions, controllers/actions, generators, and Forge implications.
4. [Architecture direction review](architecture-direction-review.md) — how framework observations inform the proposed handler API, application styles, dependency ownership, and scaffold direction.
5. [ADR-0002: Handler API and application styles](../architecture/adr/0002-handler-api-and-application-styles.md) — the proposed decision, alternatives, risks, and verification plan.

## Current research questions

- What does Rails teach us about conventions and integrated developer experience?
- What do Buffalo and Beego already provide as integrated Go application frameworks?
- Where do Gin, Echo, Fiber, and `net/http` differ in routing, middleware, handler ergonomics, and compatibility?
- What are the maintenance, release, compatibility, and community signals for each project?
- Which developer problems remain after using these existing tools?
- Can Forge support a convenient native handler API and standard HTTP handlers without compromising net/http semantics?

## Evidence rules

Research documents must separate directly observed facts from interpretation and Forge recommendations. Prefer official documentation and source repositories for implementation facts. Record source URLs, access dates, and version context. Treat user anecdotes as useful signals, not universal evidence.

Initial differentiation ideas are hypotheses until the comparison and user validation are complete. Research informs ADRs; it does not silently change accepted decisions.

## Current work

- [Issue #2 — Rails architecture and conventions research](https://github.com/forge-go/forge/issues/2)
- [Issue #3 — Buffalo and Go framework comparison](https://github.com/forge-go/forge/issues/3)

**After research:** findings should update design principles, relevant ADRs, architecture diagrams, and implementation tickets where warranted. Issue #3 remains open until its full acceptance criteria—including maintenance review—are satisfied.
