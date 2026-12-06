# Forge — Engineering Project Board

The GitHub Projects v2 board should be created at organization scope and linked to this repository. This document is the canonical board configuration until the live board is created.

## Board name
**Forge — Engineering Roadmap**

## Status field
Use a single-select field named `Status` with these values, in this order:
1. Backlog
2. Ready
3. In Progress
4. In Review
5. Done

New issues enter Backlog. Move an issue to Ready only when its scope and acceptance criteria are clear. Done means acceptance criteria are met—not merely that code was written.

## Custom fields
- **Priority:** P0, P1, P2, P3
- **Type:** Product, Research, Architecture, Feature, Testing, Documentation, Bug
- **Module:** Foundation, HTTP, MVC, Persistence, CLI, Production, Release
- **Milestone:** M0, M1, M2, M3, M4, M5, M6

Issue titles currently encode milestone and work type for discoverability. The custom fields should become the structured source after the board exists.

## Recommended views
- **Roadmap:** grouped by Milestone, sorted by Priority.
- **Current work:** filtered to Ready, In Progress, and In Review.
- **Research & decisions:** filtered to Research and Architecture.
- **Release scope:** grouped by Milestone with M6 visible.

## Milestone definitions
- M0 — Product & Architecture
- M1 — HTTP Foundation
- M2 — MVC Foundation
- M3 — Persistence
- M4 — CLI & Code Generation
- M5 — Production Capabilities
- M6 — Release Engineering

## Initial issue mapping
- M0: issues #1–#7
- M1: issues #8–#15

## Workflow rules
- Every issue needs a goal, scope, acceptance criteria, and dependencies.
- Research issues must include sources and separate facts from recommendations.
- Architecture issues should result in an ADR or an explicit update to an existing ADR.
- Implementation must not begin before its architecture/research dependency is accepted.
- Do not mark a milestone complete until its exit criteria in the roadmap are met.

## Board creation note
The connected GitHub integration currently exposes repository and issue operations but no Projects v2 board creation or field-management action. Create the board in GitHub's Projects UI using this specification, then link it to `forge-go/forge`.