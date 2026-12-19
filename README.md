# JARVIS.CODE

This repository contains the template to setup your harness with Antigravity, Codex or Claude Code.

## Technology Stack

- **Backend**: dotnet
- **Frontend**: [To Be Defined]
- **Database**: [To Be Defined]
- **Deployment**: [To Be Defined]
- **Infrastructure**: Terraform

## Repository Structure

```txt
Repository/
|-- .agents/                               => AI agent skills and plugins (dotnet-development)
|-- docs/
|   |-- specs/                             => feature specifications, one file per feature (NNN-slug.md)
|   |-- templates/                         => templates (plan, spec)
|   |-- 01-coding-standards/               => coding standards (PowerShell, Terraform)
|   |-- 02-architectures/                  => architecture and logging standards
|   |-- 03-Implementation-strategy/        => per-layer guidelines (domain, application, infrastructure, api)
|   +-- Requirements.md
|-- src/
|   |-- Domain/                            => domain, application and infrastructure projects for the specific domain
|   |-- Infrastructure/                    => cross-cutting reusable libraries
|   |-- WebApi/                            => REST API projects
|   |-- Tests/                             => NUnit test projects (TDD Red-Green-Refactor)
```

it is divided into agent configuration (`.agents`, `AGENTS.md`), documentation (`docs` folder) and source code (`src` folder).

### Src Folder

inside src folder, the code is organized in the following way:

- Domain: it contains the business logic (aka: the domain library), the application layer and infrastructure library for the specific-domain-related concepts, like persistence.
- Infrastructure: it contains all needed libraries related to cross topic and not to business logic.
- WebApi: it contains the source code for REST api to provide a port for the domain.
- Tests: it contains the NUnit test projects. Every feature or bugfix follows TDD: failing test first, minimal implementation, refactor with tests green.
