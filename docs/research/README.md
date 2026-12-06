# Research and evidence

This section explains **what Forge is investigating before committing to more architecture or implementation**.

## Start with the research plan

1. [Framework landscape](framework-landscape.md) — comparators, research questions, evidence rules, initial hypotheses, and decision gate.

## Current research questions

- What does Rails teach us about conventions and integrated developer experience?
- What do Buffalo and Beego already provide as integrated Go application frameworks?
- Where do Gin, Echo, Fiber, and `net/http` differ in routing, middleware, and compatibility?
- What are the maintenance, release, compatibility, and community signals for each project?
- Which developer problems remain after using these existing tools?

## Evidence rules

Research documents must separate directly observed facts from interpretation and Forge recommendations. Prefer official documentation and source repositories for implementation facts. Record source URLs, access dates, and version context. Treat user anecdotes as useful signals, not universal evidence.

Initial differentiation ideas are hypotheses until the comparison and user validation are complete. Research informs ADRs; it does not silently change accepted decisions.

## Current work

- [Issue #2 — Rails architecture and conventions research](https://github.com/forge-go/forge/issues/2)
- [Issue #3 — Buffalo and Go framework comparison](https://github.com/forge-go/forge/issues/3)

**After research:** findings should update the design principles, relevant ADRs, and architecture documents where warranted.
