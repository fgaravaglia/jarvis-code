# Jarvis.Code Token Playbook

For humans. The agent does NOT load this file by default (it is not referenced in the Docs table of AGENTS.md).
Goal: spend context on the task, not on the repo.

## 1. Principles

- Context is a budget: every line loaded is paid again on each turn.
- Scope beats volume: name the file, the symbol and the layer.
- Small steps beat big prompts: one deliverable per turn, one verification per deliverable.
- Reset when the topic changes: a fresh session is cheaper than a long, noisy one.

## 2. Prompt patterns

| Avoid | Prefer |
| --- | --- |
| "Analyze the entire project" | "Analyze the User module in the Domain layer" |
| "Explain this function" (no context) | "Explain `AuthService.Login()` in `src/Application/AuthService.cs`" |
| "Fix the bug" | "Test `X` fails with `Y`. Fix it touching only `Z`" |
| "Refactor everything" | "Extract method in `OrderService.Create()`, keep behavior, tests green" |

## 3. Decomposition example

Instead of:
> "Implement complete JWT authentication with signup, login, logout, refresh token, password reset, email verification"

Use a chain, one session or turn each:

1. "Plan: JWT authentication. Scope: login + refresh only." (Plan mode, approve)
2. "Design `User` and `RefreshToken` in the Domain layer."
3. "Implement `AuthService` for login, with tests."
4. "Add `AuthController` login endpoint and its authorization policy."
5. "Add refresh token rotation."
Signup, reset and verification: separate plans.

## 4. Session hygiene

- Start a new session per task, not per day.
- After ~20 turns or a mode switch, write a handoff and restart.
- Do not paste whole files when a path is enough: the agent can read it.
- Do not paste logs: paste the failing lines and the command that produced them.

### Handoff template

```
Goal: [one line]
Done: [bullets, file paths]
Decisions: [bullets, with reason]
Open: [questions or blockers]
Next step: [one concrete action]
Files in play: [paths]
```

Paste it as the first message of the new session.

## 5. What costs tokens without you noticing

- Always-loaded files (AGENTS.md, skills metadata): keep them short, move detail to docs loaded on demand.
- Broad searches and directory listings.
- Long tool outputs (test runs, build logs): ask for summary or failing lines only.
- Repeated corrections: fix the rule in AGENTS.md once instead of correcting each time.
- Duplicated rules across files: one source of truth.

## 5b. Rules for AGENTS.md maintenance

- Add a rule only if the agent got it wrong at least twice.
- One line per rule, no examples unless the rule is ambiguous without one.
- Move detail to `docs/`, reference by relative path.
- Review quarterly and delete rules the agent already follows by default.

## 6. Measure, don't guess

Run the same task before and after each change and record:

| Date | Change | Task | Tokens in | Tokens out | Turns | Result OK? |
| --- | --- | --- | --- | --- | --- | --- |
| | baseline | e.g. "Explain `AuthService`" | | | | |
| | AGENTS.md v2 | same | | | | |

Use the usage or cost display of your tool (Codex / Antigravity) for the numbers. If tokens do not drop, the bottleneck is elsewhere (skills, tool outputs, prompt size).

## 7. Quick checklist before sending a prompt

- [ ] Is the target a file, symbol or module, not "the project"?
- [ ] One deliverable only?
- [ ] Is there a verification (test, build, check)?
- [ ] Right mode: Explain, Plan or Implement?
- [ ] Is the session still relevant, or should I hand off and restart?
