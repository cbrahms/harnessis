---
name: diagram-patterns
description: "Mermaid diagram pattern library. A collection of proven patterns the diagram-maker agent references when creating diagrams for technical documents. Use for requests such as 'diagram patterns', 'Mermaid templates', or 'architecture diagram patterns'. Note: actual image rendering and operating design tools are out of scope."
---

# Diagram Patterns — Mermaid Diagram Pattern Library

A collection of proven patterns that raise the quality of the diagram-maker agent's diagrams.

## Architecture Diagram Patterns

### Pattern 1: Layered Architecture

```mermaid
graph TD
    subgraph Presentation["Presentation layer"]
        UI[Web UI]
        API_GW[API Gateway]
    end
    subgraph Business["Business layer"]
        SVC1[Service A]
        SVC2[Service B]
    end
    subgraph Data["Data layer"]
        DB[(Database)]
        CACHE[(Cache)]
    end
    UI --> API_GW
    API_GW --> SVC1 & SVC2
    SVC1 --> DB
    SVC2 --> CACHE --> DB
```

**When to use**: Monolithic/layer-separated systems
**Key rules**: Separate layers with subgraphs, TD direction, 3–4 nodes per layer at most

### Pattern 2: Microservice Communication

```mermaid
graph LR
    CLIENT --> GW[API Gateway]
    GW --> AUTH[Auth]
    GW --> USER[Users]
    GW --> ORDER[Orders]
    ORDER --> PAYMENT[Payments]
    ORDER -.->|event| MQ[Message queue]
    MQ -.-> NOTIFY[Notifications]
    style MQ fill:#f9f,stroke:#333
```

**Key rules**: Synchronous = solid line, asynchronous = dashed line, highlight the message queue with color

### Pattern 3: Cloud Infrastructure Topology

```mermaid
graph TD
    subgraph VPC["VPC (10.0.0.0/16)"]
        subgraph Public["Public subnet"]
            ALB[ALB]
            NAT[NAT GW]
        end
        subgraph Private["Private subnet"]
            ECS[ECS]
            RDS[(RDS)]
        end
    end
    INTERNET((Internet)) --> ALB --> ECS --> RDS
```

**Key rules**: Nested subgraphs = network boundaries, circular nodes = external

## Sequence Diagram Patterns

### Pattern 4: API Call (Happy Path + Error)

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as API server
    participant DB as Database
    User->>FE: Request
    FE->>API: POST /resource
    API->>DB: INSERT
    alt Success
        DB-->>API: OK
        API-->>FE: 201
    else Failure
        DB-->>API: Error
        API-->>FE: 500
    end
```

**Key rules**: alt/else branches, requests = solid line, responses = dashed line

### Pattern 5: OAuth 2.0 Authentication Flow

```mermaid
sequenceDiagram
    Client->>Auth: 1. Auth request
    Auth-->>Client: 2. Access + Refresh Token
    Client->>Resource: 3. API request (Bearer)
    Resource->>Auth: 4. Validate token
    Auth-->>Resource: 5. Valid
    Resource-->>Client: 6. Response
    Note over Client,Auth: When the token expires
    Client->>Auth: 7. Refresh
    Auth-->>Client: 8. New token
```

## Flowchart Patterns

### Pattern 6: Decision Flow

```mermaid
flowchart TD
    START([Start]) --> CHECK{Check condition}
    CHECK -->|A| PA[Process A]
    CHECK -->|B| PB[Process B]
    PA & PB --> VALIDATE{Validate}
    VALIDATE -->|Pass| DONE([Done])
    VALIDATE -->|Fail| RETRY{Retry?}
    RETRY -->|Yes| CHECK
    RETRY -->|No| ERROR([Error])
```

**Key rules**: Diamond = decision, rounded rectangle = start/end, loops = cycling arrows

### Pattern 7: CI/CD Pipeline

```mermaid
flowchart LR
    COMMIT --> BUILD --> TEST --> SCAN --> STAGING --> APPROVE{Approval}
    APPROVE -->|Yes| PROD[Deploy]
    APPROVE -->|No| ROLLBACK
    style PROD fill:#2d5
    style ROLLBACK fill:#d52
```

## ER Diagram Patterns

### Pattern 8: Data Model

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    ORDER_ITEM }o--|| PRODUCT : "refers to"
    USER { int id PK; string email UK; string name }
    ORDER { int id PK; int user_id FK; string status }
```

## State Diagram Patterns

### Pattern 9: State Transitions

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> AwaitingPayment: Confirm
    AwaitingPayment --> Paid: Success
    AwaitingPayment --> Cancelled: Failure
    Paid --> Shipping: Dispatch
    Shipping --> Completed: Delivered
    Completed --> [*]
    Cancelled --> [*]
```

## Diagram Quality Checklist

| Item | Standard |
|------|---------|
| Node count | 10 or fewer |
| Labels | 3–5 words |
| Crossing arrows | 0 |
| Legend/caption | Included on every diagram |
| Color | Only for meaningful distinctions, at most 3 colors |
| Subgraph depth | At most 2 levels |

## Anti-Patterns

| Anti-Pattern | Fix |
|-------------|-----|
| Spaghetti (crossing arrows) | Rearrange nodes, split into subgraphs |
| Excessive detail | Keep a consistent level of abstraction |
| Unlabeled arrows | Verb labels on every relationship |
| Inconsistent node shapes | One shape per type |
