# Plan: [Feature Name]

> Plan mode only. Fill every section, keep each line short. Do NOT implement until the user approves explicitly.

## Requirements

- [req 1]
- [req 2]

## Assumptions and open questions

- [assumption or question: ask the user before proceeding if it blocks the plan]

## Domain Model

- Entities: [list]
- Value Objects: [list]
- Aggregates: [list]
- Domain Services: [list]
- Invariants: [rules the model must always enforce]

## Architecture (inside-out)

| Layer | Responsibility | Changes |
| --- | --- | --- |
| Domain | [what] | [new/modified types] |
| Application | [what] | [use cases, interfaces] |
| Infrastructure | [what] | [repositories, adapters] |
| API | [what] | [endpoints, policies] |

## Implementation Steps

Each step: one deliverable + one verification, following TDD Red-Green-Refactor (failing test first, minimal implementation, refactor with tests green).

1. [Step] - test: [failing test] - verify: [check] - size: [S/M/L]
2. [Step] - test: [failing test] - verify: [check] - size: [S/M/L]

## Alternatives considered

- [Option]: [why not chosen]

## Risks and Mitigations

- Risk: [description] -> Mitigation: [solution]

## Files to create/modify

- `[path]`: [change]

## Docs to read before implementing

- [path from the Docs table in AGENTS.md, only what applies]

---
Status: DRAFT | APPROVED by [name] on [date]
