# Forge Development Roadmap

**Status:** Proposed sequence, now governed by the 30-week delivery plan. Scope and dates are reforecast at milestone boundaries.

See [the detailed 30-week delivery plan](delivery-plan.md) for dates, capacity assumptions, sequencing, exit criteria, and reforecast rules.

## M0 — Product & Architecture (7–27 Dec 2026)

Goal: establish a defensible product scope and documented technical foundation.

- [ ] Define product vision and non-goals (#1 — merged).
- [ ] Research Rails conventions (#2).
- [ ] Analyze Buffalo and existing Go frameworks (#3).
- [ ] Finalize Go-first design principles (#4).
- [ ] Review and ratify ADR-0001 (#5).
- [ ] Define package boundaries and dependency rules (#6).
- [ ] Establish coding, testing, and contribution standards (#7).

**Exit criteria:** product scope is clear; major decisions and open questions are documented; no unsupported differentiation claims remain; package and contribution standards are reviewable.

## M1 — HTTP Foundation (28 Dec 2026–31 Jan 2027)

Goal: build a small, testable HTTP application core.

- [ ] Study `net/http` internals and request lifecycle (#8).
- [ ] Design application bootstrap and composition (#9).
- [ ] Define server lifecycle, timeouts, and graceful shutdown (#10).
- [ ] Research and specify router contract and data structure (#11).
- [ ] Implement method-aware routes and path parameters after router decision (#12).
- [ ] Design middleware composition (#13).
- [ ] Define request context conventions (#14).
- [ ] Add HTTP testing utilities and race tests (#15).

**Exit criteria:** reference app serves tested routes, middleware, and errors through `net/http`; shutdown is graceful and behavior deterministic; race tests pass.

## M2 — MVC & Application Conventions (1–28 Feb 2027)

Goal: provide a clear transport-to-use-case structure and a complete reference API resource.

Planned work: controller-convention research; controller lifecycle and explicit-registration design; service boundary; resource routing; JSON/error/validation helpers; controller and HTTP integration tests; MVC documentation and CRUD walkthrough.

**Exit criteria:** a reference resource works end-to-end with explicit registration, business logic outside transport handlers, predictable error mapping, request validation, and tests.

## M3 — Persistence (1 Mar–4 Apr 2027)

Goal: establish a replaceable persistence boundary and a useful first adapter.

Planned work: PostgreSQL/MongoDB comparison; persistence and transaction boundary ADR; model/query and migration design; first adapter; integration tests; persistence setup and testing documentation.

**Exit criteria:** reference app persists and retrieves data; adapter-specific behavior is explicit; migration and integration-test strategies are documented.

## M4 — CLI & Code Generation (5 Apr–2 May 2027)

Goal: scaffold and extend an application using safe, deterministic code generation.

Planned work: CLI and template research; command and generated-file policy; `forge new`; resource/controller generators; golden and regeneration tests; CLI documentation.

**Exit criteria:** scaffolded project builds and tests; generated output is deterministic; user-owned files are never silently overwritten.

## M5 — Production Capabilities (3 May–6 Jun 2027)

Goal: make operational behavior clear without building an oversized platform.

Planned work: operational baseline and threat-model research; configuration and observability extension-point design; selected health/config/logging integrations; security, race, lifecycle and benchmark checks; deployment and operations documentation.

**Exit criteria:** operational defaults and extension points are documented and tested. Jobs, caching, messaging, and full authentication remain deferred absent evidence.

## M6 — Release Engineering (7 Jun–4 Jul 2027)

Goal: prepare a credible v0.1.0 release candidate.

Planned work: supported Go version and compatibility research; API stability policy; CI and release workflows; full test/security/smoke matrix; installation, quickstart, reference-app and contributor documentation; release candidate.

**Exit criteria:** clean checkout builds and tests; examples and generated project work; supported Go versions and limitations are clear; release notes are prepared.

## Working rules

- Research precedes architectural commitment.
- Every material decision is recorded in an ADR.
- Issues include goal, scope, acceptance criteria, effort estimate, target window, and dependencies.
- Implementation must not begin before its architecture/research dependency is accepted.
- Every PR targets `main`, links its issue, and includes relevant tests/docs.
- A milestone is complete only when its exit criteria are demonstrated, not when its calendar window ends.
- Reforecast after each milestone; move dates instead of quietly reducing quality.
