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

## 4. Future Use Case

The current implementation is suitable for an MVP-scale platform, but the architecture may face challenges if the platform grows significantly in terms of users and transaction volume.

In the future, JSON may evolve into a larger jastip platform that supports:
- high traffic during flash-sale or “war” sessions
- large numbers of concurrent checkout requests
- increasing wallet transactions and refunds
- more complex KYC verification processes
- higher transaction monitoring requirements for Admins

A successful platform introduces new technical challenges because many users may access the same products and wallet services simultaneously. This is especially important for limited-stock products and flash-sale events where hundreds of users may compete for the same item at the same time.

The architecture must eventually handle:
- concurrent stock reservation without overselling
- safe wallet deduction and refund processing
- reliable transaction history recording
- scalable order processing
- faster monitoring and issue tracing by admins

Without architectural improvements, increased traffic may lead to inconsistent stock, duplicate transactions, slower response times, and operational difficulties.

## 5. Risk Storming

Risk storming is applied because the current architecture is still designed as a modular monolith with one backend runtime and one shared database. While this approach is effective for early-stage development, future growth may expose scalability and consistency problems.

The goal of risk storming is to identify which parts of the system are most vulnerable when the platform experiences higher traffic, more transactions, and heavier concurrency.

### Main risks
| Risk                              | Why It Matters                                          | Possible Failure                                |
| --------------------------------- | ------------------------------------------------------- | ----------------------------------------------- |
| Overselling during war sessions   | Many users may checkout the same product simultaneously | Stock becomes negative or inconsistent          |
| Wallet concurrency issues         | Multiple balance updates may happen at the same time    | Duplicate deduction or incorrect balance        |
| Shared backend bottleneck         | All modules run in one Spring Boot application          | One heavy process slows the entire system       |
| Shared database contention        | Order, wallet, and inventory access the same database   | Slow queries and transaction conflicts          |
| Refund inconsistency              | Failed cancellation or partial refund handling          | User balance mismatch                           |
| Manual admin verification scaling | More KYC submissions increase admin workload            | Slower verification and dispute handling        |
| Limited observability             | Logs are still basic and centralized                    | Difficult to trace failures under heavy traffic |


### Why not keep everything as-is
Risk storming helps the team analyze architectural weaknesses before the system grows larger. Instead of focusing only on current functionality, the technique encourages the team to think about future operational problems such as concurrency, scalability, transaction consistency, and system reliability.

This is especially important for JSON because the platform contains several high-risk operations:
- flash-sale stock competition
- wallet balance mutation
- payment and refund processing
- KYC verification
- multi-module transaction flows

By identifying these risks early, the team can design future improvements more carefully instead of waiting until failures occur in production.

## 6. Future Architecture
As the platform grows, several modules may need to be separated to reduce bottlenecks and improve scalability. The current modular monolith architecture is suitable for MVP development, but high-concurrency operations such as checkout, stock reservation, wallet deduction, and refund processing may eventually require stronger isolation.

The future architecture focuses on separating modules that have different scalability and consistency requirements while still keeping the system manageable for the development team.

```mermaid
graph TB
    Client["Web / Mobile Client"]

    Gateway["API Gateway"]

    Auth["Authentication & Profile Service"]
    Inventory["Inventory & Catalog Service"]
    Order["Order Service"]
    Wallet["Wallet & Transactions Service"]

    Cache["Redis Cache / Rate Limiter"]

    DBAuth[("Auth DB")]
    DBInventory[("Inventory DB")]
    DBOrder[("Order DB")]
    DBWallet[("Wallet DB")]

    Queue["Message Queue"]

    Client --> Gateway

    Gateway --> Auth
    Gateway --> Inventory
    Gateway --> Order
    Gateway --> Wallet

    Order --> Inventory
    Order --> Wallet

    Gateway --> Cache
    Order --> Cache

    Order --> Queue
    Wallet --> Queue

    Auth --> DBAuth
    Inventory --> DBInventory
    Order --> DBOrder
    Wallet --> DBWallet

    style Gateway fill:#F97316,color:#fff,stroke:#EA580C
    style Auth fill:#6366F1,color:#fff,stroke:#4F46E5
    style Inventory fill:#06B6D4,color:#fff,stroke:#0891B2
    style Order fill:#EF4444,color:#fff,stroke:#DC2626
    style Wallet fill:#10B981,color:#fff,stroke:#059669
    style Cache fill:#8B5CF6,color:#fff,stroke:#7C3AED
    style Queue fill:#334155,color:#fff,stroke:#0F172A
```

### Future architecture decisions
- separate Authentication & Profile because identity and KYC operations have different security requirements compared to other modules
- separate Wallet & Transactions because balance mutation and refund processing require stronger consistency and auditability
- isolate Order Service because checkout and flash-sale operations generate the highest concurrency pressure
- separate Inventory Service to reduce stock management conflicts during war or flash-sale events
- use Redis cache and rate limiting to reduce excessive requests during flash-sale periods
- use a message queue for asynchronous processing such as transaction logging, notification events, and background processing
- split databases gradually to reduce contention caused by multiple modules accessing the same tables simultaneously

### Why This Architecture Is Better for Future Growth
This future architecture improves scalability and fault isolation without forcing the system into overly complex enterprise microservices too early.

The separation focuses mainly on modules with the highest operational risk:
- stock reservation
- checkout concurrency
- wallet deduction
- refund processing
- transaction recording

By isolating these responsibilities, failures in one module are less likely to affect the entire platform, and the system becomes easier to scale gradually as traffic increases.

### Why Risk Storming Is Applied
Risk storming is applied to analyze potential architectural problems that may appear as the JSON platform grows in scale and complexity. Although the current modular monolith architecture is sufficient for MVP development, future growth can introduce new operational risks that are not visible during small-scale usage.

The technique helps the team identify which parts of the system are most vulnerable under higher traffic, concurrency, and transaction volume. This is especially important because the platform contains several critical operations such as:
- concurrent checkout during flash-sale or war sessions
- wallet balance deduction and refund processing
- stock reservation and inventory updates
- KYC verification and transaction monitoring

Without early risk analysis, these operations may lead to overselling, inconsistent wallet balances, duplicate transactions, or performance bottlenecks when many users access the system simultaneously.

By applying risk storming, the team can proactively evaluate the limitations of the current architecture and plan future improvements before failures occur in production. The results of the discussion also help determine which modules may eventually require stronger isolation, separate databases, caching strategies, asynchronous processing, or better scalability mechanisms.

Therefore, risk storming is not only used to identify technical weaknesses, but also to guide future architectural decisions in a more structured and scalable way.