# Feature Flow

End-to-end flow for a new feature. One stage per request; don't skip stages.

1. **Requirements** — skill `product-owner`: discovery, user stories (INVEST), Value/Effort priority, story points. Backlog: docs/Requirements.md.
2. **Functional spec** — skill `functional-spec-writer`: expands the requirements into a functional spec (BDD acceptance criteria, edge cases, domain model).
3. **Technical spec / Plan** — skill `technical-spec-writer`, then AGENTS.md Plan mode with docs/templates/plan-template.md. Do NOT implement before approval.
4. **Spec file** — create docs/specs/NNN-slug.md from docs/specs/spec-template.md before implementation; update the docs/specs/README.md index.
5. **Implement (TDD)** — AGENTS.md Implement mode: Red-Green-Refactor, one step at a time, tests green.

Shortcuts:
- Bugfix: skip stages 1-3; spec file only if material.
- Trivial, clearly scoped change: straight to Implement.
