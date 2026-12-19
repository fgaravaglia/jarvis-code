---
name: pr-review
description: Review multi-aspetto di una pull request (correttezza, sicurezza, performance, standard .NET, architettura, test). Invocabile con /pr-review o chiedendo in naturale una review della PR.
user-invocable: true
---

# PR Review — Multi-aspetto

Analizza una pull request sotto multipli aspetti, in **sola lettura**: non modificare codice salvo richiesta esplicita.

## Input

- Numero PR, URL o branch. Se mancante, chiedilo.
- Reperisci il diff con `gh pr diff <numero>` oppure `git diff <base>...HEAD`.

## Aspetti di review

1. **Correttezza** — logica, casi limite, gestione errori. Skill `dotnet-developer` se disponibile.
2. **Sicurezza** — validazione input, autorizzazioni, segreti, dipendenze. Skill `security-auditor` se disponibile.
3. **Performance** — allocazioni, query N+1, pattern async. Skill `analyzing-dotnet-performance` se disponibile.
4. **Standard .NET/C#** — stile e convenzioni del repo (docs/01-coding-standards, references del plugin dotnet-development).
5. **Architettura** — rispetto dei confini Onion (docs/02-architectures/onion-architecture.md).
6. **Test** — copertura della nuova logica, coerenza con TDD Red-Green-Refactor.

Le skill del plugin dotnet-development stanno in `.agents/plugins/dotnet-development/skills/`: caricale solo se il tuo harness le espone; altrimenti applica direttamente le checklist di questo skill.

## Output

Tabella findings: | Aspetto | Severità (blocker / maggiore / minore) | File:linea | Problema | Suggerimento |

Poi: sintesi in 3 punti e verdetto — approvabile / approvabile con riserva / da correggere.
