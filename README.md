# JARVIS.CODE

This repository contains the tempalte to setup your harness with Antigravity, COdex or Claude Code.

## Technology Stack

- **Backend**: dotnet
- **Frontend**: [To Be Defined]
- **Database**: [To Be Defined]
- **Deployment**: [To Be Defined]
- **Infrastructure**: Terraform

## Repository Structure

this repository has the following structure:

```txt
Repository/
|-- docs/                                  => it contains the generic documentation of the project like Gemini.md files to configure the AI code developer agents.
|-- iac/                                   => This folder contains all scripts needed to deploy the artifact like REST API to target environment using Terraform.
|-- scripts/                               => this folder contains all required powershell scripts that are useful for the repository.
|-- src/
|   |-- Domain/
|   |   |-- Umbrella.Authentication.Application/
|   |   |   |-- Umbrella.Authentication.Application.csproj
|   |   |-- Umbrella.Authentication.Domain/
|   |   |   |-- Umbrella.Authentication.Domain.csproj
|   |   |-- Umbrella.Authentication.Infrastructure/
|   |   |   |-- Umbrella.Authentication.Infrastructure.csproj
|   |-- Infrastructure/
|   |   |-- Umbrella.Infrastructure
|   |   |   |-- Umbrella.Infrastructure.csproj
|   |-- WebApi/
|   |   |-- Umbrella.Domain.WebApi/
|   |   |   |-- Umbrella.Domain.WebApi.csproj
|   |-- Clients/
|       |-- Umbrella.Domain.WebApi.Client/
|           |-- Umbrella.Domain.WebApi.Client.csproj
```

it is divided into documentation (docs folder), script (scripts folder) and Source code (src folder).

### Src Folder

inside src folder, the code is organized in the following way:

- Domain: it contains the business logic (aka: the domain library), the application layer and infrastructure library for the specific-domain-related concepts, like persistence.
- Infrastructure: it contains all needed libraries related to cross topic and not to business logic.
- WebApi: it contains the source code fro REST api to provide a port for the domain
- Clients: if needed, it contains the clients for Web Api.
