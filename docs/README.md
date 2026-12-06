# Forge documentation

Welcome. This guide is the reading map for the project. It is designed to take you from the reason Forge exists to its technical direction, supporting research, and delivery plan—without requiring you to browse folders or guess what to read next.

## Read in this order

| Step | Read | What you will understand |
|---:|---|---|
| 1 | [Project vision](vision/project-vision.md) | The problem Forge is exploring, intended users, product direction, MVP, and non-goals |
| 2 | [Design principles](vision/design-principles.md) | The Go-first constraints that shape product and architecture choices |
| 3 | [Architecture overview](architecture/overview.md) | System context, component boundaries, request flow, lifecycle, and open questions |
| 4 | [ADR-0001: Core architecture](architecture/adr/0001-core-architecture.md) | The foundational decisions already accepted, their rationale, and consequences |
| 5 | [Framework research](research/README.md) | What is being compared, what evidence is required, and which hypotheses remain unproven |
| 6 | [Development roadmap](roadmap/README.md) | Milestones, current work, delivery plan, and project tracking |

If you only have five minutes, read steps 1–4 and return to the research and roadmap when you want to go deeper.

## Browse by topic

### Product direction
Start with [Vision](vision/README.md) for the product problem, intended audience, scope, and design principles.

### Technical design
Use [Architecture](architecture/README.md) for system design, accepted decisions, diagrams, and documentation standards.

### Evidence and comparisons
Use [Research](research/README.md) for framework comparisons, source material, findings, and unresolved hypotheses. Research conclusions should inform—not silently override—ADRs.

### Delivery and participation
Use [Roadmap](roadmap/README.md) to understand sequencing, milestones, capacity assumptions, and how to follow active work.

## How to interpret the documents

Forge is in an early research and architecture phase. The following labels matter:

- **Accepted decision:** a current maintainer decision recorded in an ADR.
- **Proposed direction:** a candidate design that still needs validation.
- **Research hypothesis:** an idea to investigate, not an established fact.
- **Planned capability:** a roadmap intention, not an implemented feature.
- **Open question:** deliberately unresolved; do not infer an answer from a diagram or example.

Architecture diagrams may describe a proposed system. Each design document should state whether its diagrams describe implemented behavior or a future design.

## How documents relate

```mermaid
flowchart TD
    Vision[Project vision] --> Principles[Go-first design principles]
    Principles --> Architecture[Architecture overview]
    Architecture --> ADR[Accepted architecture decisions]
    Research[Framework and user research] --> Principles
    Research --> ADR
    ADR --> Roadmap[Roadmap and delivery]
    Roadmap --> Implementation[Future implementation]
    Implementation --> Feedback[Tests, operational evidence, user feedback]
    Feedback --> Research
```

Research supplies evidence. Principles establish constraints. Architecture explains the proposed system. ADRs record decisions. The roadmap sequences the work. Implementation and feedback may lead to new research and revised decisions.

## Documentation conventions

Substantial design documents follow the [documentation standard](architecture/documentation-standard.md), including appropriate system, component, sequence, flow, data-flow, state, deployment, and end-to-end diagrams.

When a decision changes, update the relevant ADR and the documents that depend on it. Avoid duplicating detailed explanations across several pages; link to the authoritative document instead.

## Current project status

Forge has a documented product direction and an initial architecture baseline. Research and architecture validation are ongoing; there is no production implementation yet.

See the [current roadmap](roadmap/README.md) and [open GitHub issues](https://github.com/forge-go/forge/issues) for active work.
