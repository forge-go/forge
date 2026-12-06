# Forge — Engineering Project Board

The live GitHub Projects v2 board should be linked to `forge-go/forge`. This file is its configuration specification until the board is created.

## Board name

**Forge — Engineering Roadmap**

## Status field

Single-select `Status`, ordered:
1. Backlog
2. Ready
3. In Progress
4. In Review
5. Done

New issues enter Backlog. Ready means dependencies and scope are clear. In Progress means active work has started. In Review means a PR is open. Done means acceptance criteria are met and the associated change is merged (or a research/documentation deliverable is accepted).

## Required custom fields

| Field | Values / format | Purpose |
|---|---|---|
| Milestone | M0–M6 | Delivery grouping |
| Priority | P0, P1, P2, P3 | Ordering |
| Type | Product, Research, Architecture, Feature, Testing, Documentation, Bug, Release | Work kind |
| Module | Foundation, HTTP, MVC, Persistence, CLI, Production, Release | Technical area |
| Estimate (hours) | Number | Effort, not elapsed duration |
| Target start | Date | Planned start |
| Target date | Date | Planned completion |
| Depends on | Issue links | Blocking relationships |

Use milestone and date fields as structured project data; title prefixes are only a fallback for discoverability.

## Milestone schedule

| Milestone | Start | Target end | Planned effort |
|---|---|---|---:|
| M0 Product & Architecture | 2026-12-07 | 2026-12-27 | 23h |
| M1 HTTP Foundation | 2026-12-28 | 2027-01-31 | 38h |
| M2 MVC & Conventions | 2027-02-01 | 2027-02-28 | 34h |
| M3 Persistence | 2027-03-01 | 2027-04-04 | 44h |
| M4 CLI & Code Generation | 2027-04-05 | 2027-05-02 | 34h |
| M5 Production Capabilities | 2027-05-03 | 2027-06-06 | 42h |
| M6 Release Engineering | 2027-06-07 | 2027-07-04 | 34h |

See [delivery plan](delivery-plan.md) for scope, sequence, exit criteria, and reforecast rules.

## Recommended views

- **Roadmap:** grouped by Milestone, sorted by target date and priority.
- **Current work:** Ready, In Progress, In Review.
- **Research & decisions:** Type is Research or Architecture.
- **Release scope:** M6 plus all unresolved release blockers.
- **Capacity:** group by target week; sum Estimate (hours).

## Workflow rules

- Every issue has goal, scope, acceptance criteria, estimate, target date, and dependencies.
- Research issues include primary sources and separate facts from recommendations.
- Architecture issues result in an ADR or explicit update to one.
- Implementation does not start until required decisions are accepted.
- Tests and documentation are first-class tickets where substantial.
- Every implementation PR targets `main` and references its issue.
- Do not mark a milestone Done until exit criteria are demonstrated.
- Reforecast dates at milestone boundaries.

## Board creation limitation

The connected GitHub integration currently exposes repository, issue, branch, and PR operations, but not Projects v2 creation/field/status management or GitHub milestone creation. The board and official milestone objects therefore still need to be created in GitHub's UI. Issue descriptions and this plan can still carry the schedule until then.
