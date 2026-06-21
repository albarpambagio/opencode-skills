# Architecture Format

## Structure

```md
# {Project} Architecture

{1-3 sentence overview of what the system does and its shape.}

## System Context

{C4Context diagram showing the system, its users, and external integrations.}

## Module / Component Overview

| Module | Type | Input | Output | {optional: Depends on / Notes} |
|---|---|---|---|---|

## Container / Service View

{C4Container diagram showing internal services, databases, boundaries, and communication protocols.}

## Data Flow

{flowchart TB diagram with proper node shapes — subgraphs for phases, cylinders for databases, diamonds for decisions, pills for start/end. Styled nodes for different module types.}

## Guardrail / Error Flow

{flowchart LR or TB diagram for retry logic, fallback paths, exhaustion handlers. Error nodes styled red, retry diamonds, exhaustion handler pills.}

## Infrastructure / Deployment

{Optional: architecture-beta diagram showing cloud services, deployment environments, network boundaries.}

## Related Documents

- Decisions log: `docs/decisions-log.md` (decisions A1–J3)
- Glossary: `CONTEXT.md`
- ADRs: `docs/adr/`
- Mermaid diagrams skill: `mermaid-diagrams` skill for detailed syntax reference
```

## Rules

- **Only create at end of session** (Phase 3) when enough decisions have accumulated. If the session only resolves a few glossary terms with no architectural shape, skip it.
- **Use C4 diagrams for system context** — `C4Context` shows the system boundary, actors, and external dependencies. Each external system should trace back to a decision in the log.
- **Use C4Container for module/component views** — `C4Container` with `Container_Boundary` blocks groups services by layer. Each container should map 1:1 to a row in the module table.
- **Use flowcharts with proper node shapes** for data flow and guardrail diagrams:
  - `([Start/End])` — pill shape for entry/exit points
  - `[Process]` — rectangle for actions
  - `{Decision?}` — diamond for branching
  - `[(Database)]` — cylinder for data stores
  - `subgraph` — group related phases
  - `style` — color-code by module type (green for deterministic, blue for LLM-based, red for error handlers, yellow for data stores)
- **Architecture-beta diagrams** are optional — use for infrastructure/cloud deployment views when the session produces decisions about deployment topology.
- **Reference decisions by cluster letter + number** to anchor each architectural choice (e.g. "DocumentSegmenter is deterministic — see B2").
- **Keep high-level.** Implementation details (exact signatures, configs, CLI flags) belong in PRDs, not here.
- **Module table** should map 1:1 to the major components — each row should trace back to at least one decision cluster.
- **Guardrail/Error flow** diagrams are optional — only include if fallback or retry logic is a significant architectural property.
- **Update on subsequent sessions** — if Phase 1 finds an existing `architecture.md`, treat it as input and update it with any new decisions.

## Example: System Context (C4Context)

```mermaid
C4Context
    title System Context — {Project Name}

    Person(user, "User", "Description of the user")
    Person(admin, "Administrator", "Description of the admin")

    System(system, "{Project Name}", "What the system does")

    System_Ext(externalApi, "External API", "What it provides")
    System_Ext(emailService, "Email Service", "Sends notifications")

    Rel(user, system, "Uses", "HTTPS")
    Rel(admin, system, "Manages", "HTTPS")
    Rel(system, externalApi, "Fetches data from", "REST")
    Rel(system, emailService, "Sends via", "SMTP")
```

## Example: Container / Service View (C4Container)

```mermaid
C4Container
    title Container Diagram — {Project Name}

    Person(user, "User")

    Container_Boundary(api, "API Layer") {
        Container(gateway, "API Gateway", "Technology", "Routes requests")
        Container(auth, "Auth Service", "Technology", "Authentication")
    }

    Container_Boundary(core, "Core Services") {
        Container(processor, "Processor", "Technology", "Core business logic")
        Container(analyzer, "Analyzer", "Technology", "Analysis engine")
    }

    Container_Boundary(data, "Data Layer") {
        ContainerDb(db, "Database", "PostgreSQL", "Primary data store")
        ContainerDb(cache, "Cache", "Redis", "Session & caching")
    }

    Rel(user, gateway, "Uses", "HTTPS")
    Rel(gateway, auth, "Authenticates", "gRPC")
    Rel(gateway, processor, "Routes to", "REST")
    Rel(processor, analyzer, "Delegates to", "gRPC")
    Rel(processor, db, "Reads/writes", "SQL")
    Rel(processor, cache, "Caches", "Redis Protocol")
```

## Example: Data Flow (flowchart TB)

```mermaid
flowchart TB
    Start([Input received]) --> Validate{Valid?}

    Validate -->|No| Reject[Return error]
    Validate -->|Yes| subgraph Processing
        direction TB
        Step1[Process step 1]:::process
        Step2[Process step 2]:::process
        Step3{Decision point}
    end

    Step1 --> Step2
    Step2 --> Step3

    Step3 -->|Path A| StoreA[(Store A)]:::store
    Step3 -->|Path B| StoreB[(Store B)]:::store

    StoreA --> Emit[Emit event]:::process
    StoreB --> Emit

    Emit --> Notify[Send notification]:::external
    Emit --> End([Complete])

    classDef process fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    classDef store fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef external fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

## Example: Guardrail / Error Flow (flowchart LR)

```mermaid
flowchart LR
    Start([Operation]) --> Attempt[Execute]:::attempt

    Attempt --> Success{Success?}
    Success -->|Yes| Done([Complete])

    Success -->|No| Retry{Retries left?}
    Retry -->|Yes| Wait[Wait & backoff]:::wait
    Wait --> Attempt

    Retry -->|No| Fallback{Has fallback?}
    Fallback -->|Yes| FallbackPath[Use fallback]:::fallback
    FallbackPath --> Done

    Fallback -->|No| Exhausted([Exhausted]):::error

    classDef attempt fill:#e3f2fd,stroke:#1565c0
    classDef wait fill:#fff3e0,stroke:#f57c00
    classDef fallback fill:#e8f5e9,stroke:#2e7d32
    classDef error fill:#ffebee,stroke:#c62828,color:#c62828
```

## Example: Infrastructure Deployment (architecture-beta)

```mermaid
architecture-beta
    group production(cloud)[Production]

    service api(server)[API Server] in production
    service db(database)[Database] in production
    service cache(redis)[Cache] in production

    api:R --> L:db
    api:R --> L:cache
```
