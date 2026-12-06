# Architecture and technical design

This section explains **how Forge is intended to fit together and which technical choices have been made**.

## Read in order

1. [Architecture overview](overview.md) — system context, candidate components, dependency direction, request sequence, failure flow, and lifecycle.
2. [ADR-0001: Core architecture](adr/0001-core-architecture.md) — accepted decisions for explicit registration, dependency ownership, and routes.
3. [Documentation and design-communication standard](documentation-standard.md) — required depth, diagram selection, end-to-end flows, failure behavior, and verification.

## Decision status

The architecture overview is preliminary. Candidate components and diagrams are not final package APIs or evidence of implemented behavior.

ADR-0001 records the accepted baseline. Router implementation, package boundaries, persistence, and other topics remain open until their research and design work is complete.

## Where to go next

- For evidence behind design choices, see [Research](../research/README.md).
- For planned work and sequencing, see [Roadmap](../roadmap/README.md).
