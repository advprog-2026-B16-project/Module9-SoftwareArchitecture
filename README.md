# JSON Architecture and Risk Storming

## System Architecture
The current JSON architecture is designed as a modular monolith application. The system uses a Next.js frontend and a Spring Boot backend connected through REST APIs, with PostgreSQL on Supabase as the primary database.

At the current project scale, this architecture is suitable because it keeps development and integration relatively simple while still allowing the system to separate responsibilities into several modules such as Authentication, Inventory, Order, Wallet, and Transactions.

The architecture also supports faster feature development because all backend modules still run inside a single Spring Boot application. This reduces operational complexity and simplifies communication between modules compared to a fully distributed microservice architecture.

For deployment, the frontend is hosted on Vercel, while the backend runs inside a Docker container on AWS EC2. The system also uses automated CI/CD pipelines to simplify deployment and integration workflows.

The following sections discuss the system context diagram, container diagram, and deployment diagram of the current architecture.

## 1. System Context

JSON is a jastip platform that connects:

- **Titipers** who want rare, limited, or location-specific items
- **Jastipers** who travel and buy items on behalf of titipers
- **Admins** who verify KYC, moderate abuse, and manage operational disputes

The platform must coordinate identity, catalog, ordering, wallet operations, and trust-sensitive status changes across modules.

```mermaid
graph TB
    Titipers["Titipers / Buyers"]
    Jastipers["Jastipers / Travelers"]
    Admins["Adminstfo"]
    JSON["JSON Platform"]

    Titipers -->|"Browse, order, pay"| JSON
    Jastipers -->|"Sell, fulfill, withdraw"| JSON
    Admins -->|"Review, moderate, verify"| JSON

    style JSON fill:#1E293B,color:#fff,stroke:#0F172A
    style Titipers fill:#0EA5E9,color:#fff,stroke:#0284C7
    style Jastipers fill:#10B981,color:#fff,stroke:#059669
    style Admins fill:#F59E0B,color:#fff,stroke:#D97706
```

| Element | Type | Responsibility |
|---|---|---|
| Titipers | Person | Buy limited or hard-to-find items |
| Jastipers | Person | Purchase and deliver items for buyers |
| Admins | Person | Verify users, resolve issues, and supervise transactions |
| JSON Platform | Software System | Core application that orchestrates trust and transactions |


## 2. Current Container Architecture
```mermaid
graph TB
    User["Web or Mobile Client"]
    Admin["Admin Client"]

    subgraph monolith["Spring Boot JSON Backend - Modular Monolith"]
        direction TB
        AUTH["Authenticat ion and Profile"]
        INVENTORY["Inventory and Catalog"]
        ORDER["Order and War Flow"]
        WALLET["Wallet and Transactions"]
    end

    DB[("PostgreSQL")]
    Tests["Selenium / E2E Test Layer"]

    User -->|"HTTPS / JSON"| monolith
    Admin -->|"HTTPS / JSON"| monolith
    Tests -->|"Automates UI or API checks"| monolith
    monolith --> DB

    style monolith fill:#1E1B4B,color:#E0E7FF,stroke:#6366F1
    style AUTH fill:#6366F1,color:#fff,stroke:#4F46E5
    style INVENTORY fill:#06B6D4,color:#fff,stroke:#0891B2
    style ORDER fill:#F59E0B,color:#fff,stroke:#D97706
    style WALLET fill:#EF4444,color:#fff,stroke:#DC2626
    style DB fill:#3ECF8E,color:#fff,stroke:#22C55E
```

### Current module split

- Authentication and Profile
- Inventory and Catalog
- Order and War Flow
- Wallet and Transactions

### Why this shape works now

- transactional logic stays local to one deployable unit
- integration cost is low for a student project
- shared data access makes feature wiring straightforward
- one backend is easier to test and debug at this stage

## 3. Current Deployment Diagram

The likely deployment shape is still a single application runtime backed by one relational database. This keeps operations simple, but it also means failures and resource contention are shared across all modules.

```mermaid
graph TB
    User["Browser / Mobile Client"]

    subgraph Vercel["Vercel"]
        FE["Next.js Frontend"]
    end

    subgraph AWS["AWS EC2"]
        Docker["Docker Container"]
        BE["Spring Boot Backend"]
    end

    subgraph Supabase["Supabase"]
        DB[("PostgreSQL Database")]
    end

    CICD1["Frontend CI/CD"]
    CICD2["Backend CI/CD"]

    User --> FE

    FE -->|"HTTPS REST API"| BE

    Docker --> BE

    BE --> DB

    CICD1 --> FE
    CICD2 --> Docker

    style FE fill:#000000,color:#fff,stroke:#333
    style BE fill:#6DB33F,color:#fff,stroke:#4E9A2D
    style Docker fill:#2496ED,color:#fff,stroke:#1D63ED
    style DB fill:#3ECF8E,color:#fff,stroke:#22C55E
    style Vercel fill:#111827,color:#fff,stroke:#374151
    style AWS fill:#F59E0B,color:#fff,stroke:#D97706
    style Supabase fill:#10B981,color:#fff,stroke:#059669
```

| Deployment Layer   | Current Technology                 | Benefit                                                             | Risk                                                                         |
| ------------------ | ---------------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Frontend Hosting   | Next.js deployed on Vercel         | Fast deployment, serverless hosting, and easy frontend scaling      | Frontend functionality depends heavily on backend availability               |
| Backend Runtime    | Spring Boot application on AWS EC2 | Flexible backend configuration and infrastructure control           | Single backend runtime can become a bottleneck under heavy traffic           |
| Containerization   | Docker container deployment        | Consistent runtime environment across development and production    | Failure inside one container affects all backend modules                     |
| Database           | Supabase PostgreSQL                | Managed relational database with persistent storage and reliability | Shared database access may create contention during flash-sale or war events |
| Architecture Style | Modular monolith                   | Easier integration and simpler development workflow                 | Tight coupling between modules can reduce scalability and fault isolation    |
| Deployment Process | Automated CI/CD pipeline           | Faster integration and deployment workflow                          | Faulty deployment may directly impact production services                    |
| Observability      | Basic logs and monitoring          | Sufficient for MVP-scale debugging                                  | Difficult to trace failures if traffic and concurrency increase              |
