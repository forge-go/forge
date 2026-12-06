# Architecture and technical design

This section explains **how Forge is intended to fit together and which technical choices have been made or proposed**.

## Read in order

1. [Architecture overview](overview.md) — system context, candidate components, handler styles, request sequence, failure flow, and lifecycle.
2. [ADR-0001: Core architecture](adr/0001-core-architecture.md) — accepted decisions for explicit registration, dependency ownership, and routes.
3. [ADR-0002: Handler API and application styles](adr/0002-handler-api-and-application-styles.md) — proposed dual-handler API, concrete context direction, optional MVC, error handling, and scaffold defaults.
4. [Documentation and design-communication standard](documentation-standard.md) — required depth, diagram selection, end-to-end flows, failure behavior, and verification.

Read the [architecture direction review](../research/architecture-direction-review.md) for the evidence and comparisons behind ADR-0002.

## Decision status

ADR-0001 records the accepted baseline. ADR-0002 is **proposed**, not accepted; it must be reviewed against the remaining framework research and verification requirements before implementation is treated as a stable API.

The architecture overview distinguishes accepted constraints from proposed behavior. Diagrams describe the intended design, not an implemented runtime.

## Where to go next

- For evidence behind design choices, see [Research](../research/README.md).
- For planned work and sequencing, see [Roadmap](../roadmap/README.md).
