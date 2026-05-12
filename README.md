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


## 7. Individual Work: Authentication and Profile Module (Naufal Zafran Fadil)

### Actual implementation scope

| Concern | Class / Layer | Responsibility |
|---|---|---|
| Register new user | Controller + `UserRegistrationRequest` | Accept registration payload and create a default Titipers account |
| Login | Controller + `UserLoginRequest` / `UserLoginResponse` | Authenticate credentials and return token plus user summary |
| View profile | Controller + `UserProfileResponse` | Return public profile data and success metrics |
| Edit profile | `UserServiceImpl` + `UserProfileUpdateRequest` | Update profile fields such as full name, bio, location, and avatar |
| Submit KYC | Controller + `UpgradeRequestSubmissionRequest` | Save a pending Jastiper upgrade request |
| List KYC requests | `UpgradeRequestRetrievalServiceImpl` | Return upgrade requests for admin review |
| Approve / reject KYC | `UpgradeRequestStatusChangeServiceImpl` + `UpgradeRequestStatusChangeRequest` | Apply admin decision and update user role / status |

### Detailed container view

```mermaid
graph TB
    Client["Client / Frontend"]
    Admin["Admin Frontend"]

    subgraph authprofile["Auth & Profile Module"]
        direction TB
        C1["REST Controllers: /api/register, /api/login, /api/profile, /api/upgrade-request/*"]
        S1["UserServiceImpl"]
        S2["UpgradeRequestRetrievalServiceImpl"]
        S3["UpgradeRequestStatusChangeServiceImpl"]
        D1["DTOs: UserRegistrationRequest, UserLoginRequest, UserLoginResponse, UserProfileUpdateRequest, UserProfileResponse"]
        D2["DTOs: UpgradeRequestSubmissionRequest, UpgradeRequestResponse, UpgradeRequestStatusChangeRequest"]
        M1["Models: User, UpgradeRequest, UserRole, UserStatus"]
    end

    DB[("PostgreSQL")]
    Order["Order Module"]
    Wallet["Wallet Module"]

    Client --> C1
    Admin --> C1
    C1 --> D1
    C1 --> D2
    C1 --> S1
    C1 --> S2
    C1 --> S3
    S1 --> M1
    S2 --> M1
    S3 --> M1
    S1 --> DB
    S2 --> DB
    S3 --> DB
    S1 --> Order
    S1 --> Wallet

    style authprofile fill:#1E1B4B,color:#E0E7FF,stroke:#6366F1
    style C1 fill:#F97316,color:#fff,stroke:#EA580C
    style S1 fill:#6366F1,color:#fff,stroke:#4F46E5
    style S2 fill:#0EA5E9,color:#fff,stroke:#0284C7
    style S3 fill:#10B981,color:#fff,stroke:#059669
    style DB fill:#3ECF8E,color:#fff,stroke:#22C55E
```

### Component view

```mermaid
graph TB
    Controller["Auth/Profile Controllers"]
    LoginDTO["Login / Register DTOs"]
    ProfileDTO["Profile DTOs"]
    KycDTO["Upgrade Request DTOs"]
    UserService["UserServiceImpl"]
    KycRead["UpgradeRequestRetrievalServiceImpl"]
    KycWrite["UpgradeRequestStatusChangeServiceImpl"]
    UserRepo["UserRepository"]
    UpgradeRepo["UpgradeRequestRepository"]
    Domain["Domain Models\nUser, UpgradeRequest"]
    AuthN["Authentication + Authorization"]
    DB["Database"]

    Controller --> LoginDTO
    Controller --> ProfileDTO
    Controller --> KycDTO
    Controller --> UserService
    Controller --> KycRead
    Controller --> KycWrite

    UserService --> AuthN
    UserService --> UserRepo
    UserService --> Domain
    KycRead --> UpgradeRepo
    KycRead --> Domain
    KycWrite --> UpgradeRepo
    KycWrite --> UserRepo
    KycWrite --> Domain

    UserRepo --> DB
    UpgradeRepo --> DB

    style AuthN fill:#8B5CF6,color:#fff,stroke:#7C3AED
    style UserService fill:#6366F1,color:#fff,stroke:#4F46E5
    style KycRead fill:#0EA5E9,color:#fff,stroke:#0284C7
    style KycWrite fill:#10B981,color:#fff,stroke:#059669
```

### Implementation flows

#### 1. Registration and login

```mermaid
sequenceDiagram
    participant C as Client
    participant Ctrl as Auth Controller
    participant Svc as UserServiceImpl
    participant Repo as UserRepository
    participant Resp as UserLoginResponse

    C->>Ctrl: POST /api/register
    Ctrl->>Svc: validate UserRegistrationRequest
    Svc->>Repo: persist new User with default Titipers role
    Repo-->>Svc: saved user
    Svc-->>Ctrl: registration result
    Ctrl-->>C: success response

    C->>Ctrl: POST /api/login
    Ctrl->>Svc: authenticate UserLoginRequest
    Svc->>Repo: load user by email
    Repo-->>Svc: user + role + status
    Svc-->>Resp: create token payload
    Resp-->>Ctrl: UserLoginResponse
    Ctrl-->>C: token, role, status, profile summary
```

#### 2. Profile update and public profile retrieval

```mermaid
sequenceDiagram
    participant C as Client
    participant Ctrl as Profile Controller
    participant Svc as UserServiceImpl
    participant Repo as UserRepository
    participant Order as Order Module

    C->>Ctrl: PUT /api/profile
    Ctrl->>Svc: UserProfileUpdateRequest
    Svc->>Repo: update fullName, bio, location, avatarUrl
    Repo-->>Svc: updated user
    Svc-->>Ctrl: UserProfileResponse
    Ctrl-->>C: updated profile

    C->>Ctrl: GET /api/profile/{userId}
    Ctrl->>Svc: fetch profile
    Svc->>Repo: load user data
    Svc->>Order: request success transaction count
    Order-->>Svc: successfulTransactions
    Svc-->>Ctrl: UserProfileResponse
    Ctrl-->>C: public profile view
```

#### 3. Submit KYC upgrade request

```mermaid
sequenceDiagram
    participant U as User
    participant Ctrl as Upgrade Request Controller
    participant Svc as UpgradeRequestRetrievalServiceImpl
    participant Repo as UpgradeRequestRepository

    U->>Ctrl: POST /api/upgrade-request/submit
    Ctrl->>Svc: UpgradeRequestSubmissionRequest
    Svc->>Repo: save request with Pending status
    Repo-->>Svc: request persisted
    Svc-->>Ctrl: UpgradeRequestResponse
    Ctrl-->>U: pending verification response
```

#### 4. Admin review and status transition

```mermaid
sequenceDiagram
    participant A as Admin
    participant Ctrl as Admin Controller
    participant Svc as UpgradeRequestStatusChangeServiceImpl
    participant UR as UserRepository
    participant RR as UpgradeRequestRepository

    A->>Ctrl: GET /api/upgrade-request/get-all
    Ctrl->>Svc: fetch requests
    Svc->>RR: load all pending and historical requests
    RR-->>Svc: request list
    Svc-->>Ctrl: request list
    Ctrl-->>A: dashboard data

    A->>Ctrl: PATCH /api/upgrade-request/status
    Ctrl->>Svc: UpgradeRequestStatusChangeRequest
    Svc->>RR: update request status
    Svc->>UR: promote user or keep status unchanged
    Svc-->>Ctrl: updated status
    Ctrl-->>A: approval or rejection result
```

### Data model detail

| Model | Key Fields | Why It Exists |
|---|---|---|
| `User` | id, email, password, username, fullName, role, status, profile fields | Main identity and authorization record |
| `UpgradeRequest` | id, requester, credential, social media URL, status, timestamps | Tracks KYC / Jastiper upgrade lifecycle |
| `UserRole` | Titipers, Jastiper, Admin | Encodes access level |
| `UserStatus` | Active, Pending, Banned | Encodes moderation and lifecycle state |

### DTO detail

| DTO | Direction | Purpose |
|---|---|---|
| `UserRegistrationRequest` | Inbound | Register a new user |
| `UserLoginRequest` | Inbound | Authenticate a user |
| `UserLoginResponse` | Outbound | Return token and account summary |
| `UserProfileUpdateRequest` | Inbound | Update profile fields |
| `UserProfileResponse` | Outbound | Show public profile plus success metrics |
| `UpgradeRequestSubmissionRequest` | Inbound | Submit KYC request |
| `UpgradeRequestResponse` | Outbound | Return request summary and status |
| `UpgradeRequestStatusChangeRequest` | Inbound | Approve or reject KYC |


## 8. Indiviual Work: Wallet and Transaction Module (Erik Wilbert)
### Container Diagram — Wallet & Transaction in System Context
```mermaid
graph TB
    User["Browser / Mobile Client"]
    Admin["Admin Frontend"]
 
    subgraph Vercel["Vercel"]
        FE["Next.js Frontend"]
    end
 
    subgraph AWS["AWS EC2 — Docker Container"]
        subgraph walletmod["  Wallet & Transaction Module  "]
            WC["WalletController\n/api/wallet"]
            TC["TransactionController\n/api/transaction"]
            WTS["WalletTransactionServiceImpl"]
            WS["WalletServiceImpl"]
            TrS["TransactionServiceImpl"]
            WRepo["WalletRepository"]
            TrRepo["TransactionRepository"]
        end
 
        subgraph authmod["  Auth & Profile Module  "]
            AuthCtrl["Auth Controllers\n/api/auth  /api/profile"]
            UserSvc["UserServiceImpl"]
        end
 
        subgraph ordermod["  Order Module  "]
            OrderSvc["Order Service\n/api/order"]
        end
 
        subgraph catalogmod["  Catalog Module  "]
            CatalogCtrl["Catalog Controllers\n/api/catalog"]
            CatalogSvc["CatalogService"]
            CatalogRepo["CatalogRepository"]
        end
    end
 
    subgraph Supabase["Supabase"]
        DB[("PostgreSQL")]
    end
 
    User --> FE
    Admin --> FE
    FE -->|"HTTPS REST"| WC
    FE -->|"HTTPS REST"| TC
    FE -->|"HTTPS REST"| AuthCtrl
    FE -->|"HTTPS REST"| OrderSvc
    FE -->|"HTTPS REST"| CatalogCtrl
 
    WC --> WTS
    TC --> WTS
    WTS --> WS
    WTS --> TrS
    WS --> WRepo
    TrS --> TrRepo
    WRepo --> DB
    TrRepo --> DB
 
    CatalogCtrl --> CatalogSvc
    CatalogSvc --> CatalogRepo
    CatalogRepo --> DB
 
    AuthCtrl --> UserSvc
    UserSvc --> DB
    OrderSvc --> DB
 
    WTS -.->|"payment / refund"| OrderSvc
    UserSvc -.->|"createWallet on register"| WS
 
    style walletmod fill:#f0f4ff,color:#1e293b,stroke:#94a3b8,stroke-width:1.5px
    style authmod fill:#f0f4ff,color:#1e293b,stroke:#94a3b8,stroke-width:1.5px
    style ordermod fill:#f0f4ff,color:#1e293b,stroke:#94a3b8,stroke-width:1.5px
    style catalogmod fill:#f0f4ff,color:#1e293b,stroke:#94a3b8,stroke-width:1.5px
    style DB fill:#e2e8f0,color:#1e293b,stroke:#64748b
    style Vercel fill:#f8fafc,color:#1e293b,stroke:#cbd5e1
    style AWS fill:#f8fafc,color:#1e293b,stroke:#cbd5e1
    style Supabase fill:#f8fafc,color:#1e293b,stroke:#cbd5e1
```
### Component Diagram — Wallet & Transaction Internal Structure
```mermaid
graph TB
    subgraph controllers["REST Controllers"]
        WC["WalletController\n/api/wallet"]
        TC["TransactionController\n/api/transaction"]
    end
 
    subgraph dtos["DTOs"]
        WReq["WalletRequest\nuserID, amount"]
        TrResp["TransactionResponse\nid, type, amount, status, description"]
    end
 
    subgraph services["Service Layer"]
        WTS["WalletTransactionService\n(Interface)"]
        WTSI["WalletTransactionServiceImpl\norchestrates wallet + transaction ops"]
        WS["WalletService\n(Interface)"]
        WSI["WalletServiceImpl\nbalance CRUD, credit, debit"]
        TrS["TransactionService\n(Interface)"]
        TrSI["TransactionServiceImpl\ncreate, markSuccess, markFailed"]
    end
 
    subgraph domain["Domain Models"]
        Wallet["Wallet\nuserID, balance\ncredit(), debit()"]
        Trx["Transaction\nwalletId, userId, type\namount, status, description, orderId"]
        TrType["«enum» TransactionType\nTOP_UP | WITHDRAW\nREFUND | PAYMENT"]
        TrStatus["«enum» TransactionStatus\nPENDING | SUCCESS | FAILED"]
    end
 
    subgraph repos["Repositories"]
        WRepo["WalletRepository\nfindByUserId\nfindByUserIdForUpdate"]
        TrRepo["TransactionRepository\nfindByWalletId\nfindByIdForUpdate"]
    end
 
    subgraph security["Security"]
        AuthN["Spring Security\n@AuthenticationPrincipal"]
    end
 
    DB[("PostgreSQL")]
 
    WC --> WReq
    WC --> WTSI
    WC --> WSI
    TC --> TrResp
    TC --> WTSI
    TC --> AuthN
 
    WTS --> WTSI
    WTSI --> WSI
    WTSI --> TrSI
    WS --> WSI
    TrS --> TrSI
 
    WSI --> WRepo
    TrSI --> TrRepo
    TrSI --> WSI
 
    WRepo --> Wallet
    TrRepo --> Trx
    Trx --> TrType
    Trx --> TrStatus
 
    WRepo --> DB
    TrRepo --> DB
 
    style controllers fill:#7C3AED,color:#fff,stroke:#6D28D9
    style services fill:#1E3A5F,color:#E0F2FE,stroke:#0EA5E9
    style domain fill:#1A2E1A,color:#D1FAE5,stroke:#10B981
    style repos fill:#3B1F1F,color:#FEE2E2,stroke:#EF4444
    style dtos fill:#1F2937,color:#F3F4F6,stroke:#6B7280
    style security fill:#4A1942,color:#FAE8FF,stroke:#A855F7
    style WTSI fill:#0EA5E9,color:#fff,stroke:#0284C7
    style WSI fill:#6366F1,color:#fff,stroke:#4F46E5
    style TrSI fill:#8B5CF6,color:#fff,stroke:#7C3AED
    style DB fill:#3ECF8E,color:#fff,stroke:#22C55E
```

### Code Diagram — Class Relationships
```mermaid
classDiagram
    class WalletController {
        -WalletService walletService
        -WalletTransactionService walletTransactionService
        +requestTopUp(WalletRequest) ResponseEntity~Transaction~
        +confirmTopUp(transactionId) ResponseEntity~String~
        +withdraw(WalletRequest) ResponseEntity~String~
        +getBalance(userId) ResponseEntity
    }
 
    class TransactionController {
        -WalletTransactionService walletTransactionService
        +getHistory(User, userId) ResponseEntity~List~TransactionResponse~~
    }
 
    class WalletTransactionService {
        <<interface>>
        +requestTopUp(userId, amount) Transaction
        +confirmTopUp(transactionId) void
        +requestWithdraw(userId, amount) void
        +refund(userId, amount) void
        +requestPayment(userId, orderId, amount) Transaction
        +getTransactionHistory(userId) List~Transaction~
    }
 
    class WalletTransactionServiceImpl {
        -WalletService walletService
        -TransactionService transactionService
        +requestTopUp(userId, amount) Transaction
        +confirmTopUp(transactionId) void
        +requestWithdraw(userId, amount) void
        +refund(userId, amount) void
        +requestPayment(userId, orderId, amount) Transaction
        +getTransactionHistory(userId) List~Transaction~
    }
 
    class WalletService {
        <<interface>>
        +createWallet(userId) Wallet
        +credit(userId, amount) void
        +debit(userId, amount) void
        +getBalance(userId) BigDecimal
        +findWallet(userId) Wallet
        +findWalletForUpdate(userId) Wallet
    }
 
    class WalletServiceImpl {
        -WalletRepository walletRepository
        +createWallet(userId) Wallet
        +credit(userId, amount) void
        +debit(userId, amount) void
        +getBalance(userId) BigDecimal
        +findWallet(userId) Wallet
        +findWalletForUpdate(userId) Wallet
    }
 
    class TransactionService {
        <<interface>>
        +getUserTransactions(userId) List~Transaction~
        +getTransactionById(id) Transaction
        +createTransaction(wallet, type, amount, desc) Transaction
        +markSuccess(transactionId) void
        +markFailed(transactionId) void
    }
 
    class TransactionServiceImpl {
        -TransactionRepository transactionRepository
        -WalletService walletService
        +getUserTransactions(userId) List~Transaction~
        +getTransactionById(id) Transaction
        +createTransaction(wallet, type, amount, desc) Transaction
        +markSuccess(transactionId) void
        +markFailed(transactionId) void
    }
 
    class Wallet {
        -UUID id
        -UUID userId
        -BigDecimal balance
        +credit(amount) void
        +debit(amount) void
        +getBalance() BigDecimal
    }
 
    class Transaction {
        -UUID id
        -UUID walletId
        -UUID userId
        -TransactionType type
        -BigDecimal amount
        -TransactionStatus status
        -String description
        -UUID orderId
        +markSuccess() void
        +markFailed() void
    }
 
    class TransactionType {
        <<enumeration>>
        TOP_UP
        WITHDRAW
        REFUND
        PAYMENT
    }
 
    class TransactionStatus {
        <<enumeration>>
        PENDING
        SUCCESS
        FAILED
    }
 
    class WalletRequest {
        -UUID userId
        -BigDecimal amount
    }
 
    class TransactionResponse {
        -UUID id
        -TransactionType type
        -BigDecimal amount
        -TransactionStatus status
        -String description
    }
 
    WalletController --> WalletService
    WalletController --> WalletTransactionService
    TransactionController --> WalletTransactionService
 
    WalletTransactionService <|.. WalletTransactionServiceImpl
    WalletService <|.. WalletServiceImpl
    TransactionService <|.. TransactionServiceImpl
 
    WalletTransactionServiceImpl --> WalletService
    WalletTransactionServiceImpl --> TransactionService
    TransactionServiceImpl --> WalletService
 
    WalletServiceImpl --> Wallet
    TransactionServiceImpl --> Transaction
 
    Transaction --> TransactionType
    Transaction --> TransactionStatus
 
    WalletController ..> WalletRequest
    TransactionController ..> TransactionResponse
```

### Sequence Diagram — Top-Up Flow (Request → Confirm)
```mermaid
sequenceDiagram
    participant C as Client
    participant WCtrl as WalletController
    participant WTS as WalletTransactionServiceImpl
    participant WS as WalletServiceImpl
    participant TrS as TransactionServiceImpl
    participant WRepo as WalletRepository
    participant TrRepo as TransactionRepository
 
    Note over C, TrRepo: Phase 1 — Request Top-Up
    C->>WCtrl: POST /api/wallet/topup/request { userId, amount }
    WCtrl->>WTS: requestTopUp(userId, amount)
    WTS->>WS: findWallet(userId)
    WS->>WRepo: findByUserId(uuid)
    WRepo-->>WS: Wallet
    WS-->>WTS: Wallet
    WTS->>TrS: createTransaction(wallet, TOP_UP, amount, "Top Up Request")
    TrS->>TrRepo: save(Transaction{status=PENDING})
    TrRepo-->>TrS: Transaction
    TrS-->>WTS: Transaction
    WTS-->>WCtrl: Transaction
    WCtrl-->>C: 200 OK — Transaction (PENDING)
 
    Note over C, TrRepo: Phase 2 — Confirm Top-Up (e.g. after payment gateway callback)
    C->>WCtrl: POST /api/wallet/topup/confirm/{transactionId}
    WCtrl->>WTS: confirmTopUp(transactionId)
    WTS->>TrS: getTransactionById(transactionId)
    TrS->>TrRepo: findById(uuid)
    TrRepo-->>TrS: Transaction{status=PENDING}
    TrS-->>WTS: Transaction
    WTS->>WS: credit(userId, amount)
    WS->>WRepo: findByUserId → wallet.credit(amount)
    WRepo-->>WS: updated Wallet
    WTS->>TrS: markSuccess(transactionId)
    TrS->>TrRepo: transaction.markSuccess()
    WTS-->>WCtrl: void
    WCtrl-->>C: 200 OK — "Top up confirmed"
```

### Sequence Diagram — Withdraw & Payment Flow
```mermaid
sequenceDiagram
    participant C as Client
    participant WCtrl as WalletController
    participant WTS as WalletTransactionServiceImpl
    participant WS as WalletServiceImpl
    participant TrS as TransactionServiceImpl
    participant WRepo as WalletRepository
    participant TrRepo as TransactionRepository
 
    Note over C, TrRepo: Withdraw Flow
    C->>WCtrl: POST /api/wallet/withdraw { userId, amount }
    WCtrl->>WTS: requestWithdraw(userId, amount)
    WTS->>WS: findWallet(userId)
    WS->>WRepo: findByUserId(uuid)
    WRepo-->>WS: Wallet
    WS-->>WTS: Wallet
 
    alt Insufficient Balance
        WTS-->>WCtrl: throw InsufficientBalanceException
        WCtrl-->>C: 400 Bad Request
    else Sufficient Balance
        WTS->>TrS: createTransaction(wallet, WITHDRAW, amount, "Withdraw Request")
        TrS->>TrRepo: save(Transaction{PENDING})
        TrRepo-->>TrS: Transaction
        WTS->>WS: debit(userId, amount)
        WS->>WRepo: wallet.debit(amount)
        WTS->>TrS: markSuccess(transactionId)
        TrS->>TrRepo: transaction.markSuccess()
        WTS-->>WCtrl: void
        WCtrl-->>C: 200 OK — "Withdraw success"
    end
 
    Note over C, TrRepo: Payment Flow (called internally by Order Module)
    C->>WTS: requestPayment(userId, orderId, amount)
    WTS->>WS: findWallet(userId)
    WS-->>WTS: Wallet
    WTS->>TrS: createTransaction(wallet, PAYMENT, amount, "Payment for order X")
    TrS->>TrRepo: save(Transaction{PENDING})
    TrRepo-->>TrS: Transaction
    WTS->>WTS: trx.setOrderId(orderId)
    WTS->>WS: debit(userId, amount)
    WTS->>TrS: markSuccess(transactionId)
    WTS-->>C: Transaction{SUCCESS}
```

## 9. Individual Work: Order and War Flow Module (Iqbal Rafi Nuryana)

This section is narrowed to the actual Order implementation that appears in the workspace artifacts:

- `OrderServiceImpl`
- `OrderStateFactory` and `OrderState` implementations (`PendingState`, `PaidState`, `PurchasedState`, `ShippedState`, `CompletedState`, `CancelledState`)
- `OrderCatalogListener`, `OrderPaymentListener`
- `OrderController`
- `CreateOrderRequest`, `OrderResponse`
- `UpdateOrderStatusRequest`, `RatingRequest`
- `Order`, `OrderStatus`
- `OrderServiceImplTest`, State Unit Tests, and Listener Tests

The module is not just simple CRUD operations. It acts as the core state machine for the application, orchestrating the complex order lifecycle across inventory checks, payment processing, and delivery status without tightly coupling the domains.

### Actual implementation scope

| Concern | Class / Layer | Responsibility |
|---|---|---|
| Create new order | Controller + `CreateOrderRequest` | Accept checkout payload, initialize `Order` in `PENDING` state, and trigger async events. |
| View order details | Controller + `OrderResponse` | Return current state, product references, and metadata of a specific transaction. |
| Handle payment result | `OrderPaymentListener` | Listen for `PaymentResultEvent` from the Wallet module to shift order state to `PAID` or `CANCELLED`. |
| Handle stock routing | `OrderCatalogListener` | Listen for `StockResultEvent` from the Catalog module to shift order state to `PURCHASED` or `CANCELLED`. |
| Update manual status | `OrderServiceImpl` + `UpdateOrderStatusRequest` | Transition order to `SHIPPED` or `COMPLETED` based on Jastiper/Titiper actions. |
| Rate completed order | Controller + `RatingRequest` | Allow user to rate the transaction once the state reaches `COMPLETED`. |

### Detailed container view

```mermaid
graph TB
    Client["Client / Frontend"]
    Broker["Event Broker / Bus"]

    subgraph ordermodule["Order Module"]
        direction TB
        C1["REST Controllers\n/api/orders\n/api/orders/{id}\n/api/orders/{id}/status"]
        S1["OrderServiceImpl"]
        F1["OrderStateFactory\n& State Classes"]
        L1["Event Listeners\nOrderCatalogListener\nOrderPaymentListener"]
        D1["DTOs\nCreateOrderRequest\nOrderResponse\nUpdateOrderStatusRequest\nRatingRequest"]
        M1["Models\nOrder\nOrderStatus"]
    end

    DB[("PostgreSQL")]
    Catalog["Catalog Module"]
    Wallet["Wallet Module"]

    Client --> C1
    C1 --> D1
    C1 --> S1
    S1 --> F1
    L1 --> S1
    S1 --> M1
    F1 --> M1
    S1 --> DB
    
    S1 -->|"Publish OrderCreatedEvent"| Broker
    Broker -->|"PaymentResultEvent"| L1
    Broker -->|"StockResultEvent"| L1

    style ordermodule fill:#1E1B4B,color:#E0E7FF,stroke:#6366F1
    style C1 fill:#F97316,color:#fff,stroke:#EA580C
    style S1 fill:#6366F1,color:#fff,stroke:#4F46E5
    style F1 fill:#0EA5E9,color:#fff,stroke:#0284C7
    style L1 fill:#10B981,color:#fff,stroke:#059669
    style DB fill:#3ECF8E,color:#fff,stroke:#22C55E
```

### Component view

```mermaid
graph TB
    Controller["OrderController"]
    OrderDTO["Order DTOs"]
    OrderService["OrderServiceImpl"]
    StateFactory["OrderStateFactory"]
    StateClasses["State Pattern\nPending, Paid, Purchased, etc."]
    OrderRepo["OrderRepository"]
    Domain["Domain Models\nOrder, OrderStatus"]
    CatalogListener["OrderCatalogListener"]
    PaymentListener["OrderPaymentListener"]
    DB["Database"]

    Controller --> OrderDTO
    Controller --> OrderService

    OrderService --> StateFactory
    OrderService --> StateClasses
    OrderService --> OrderRepo
    OrderService --> Domain

    CatalogListener --> OrderService
    PaymentListener --> OrderService

    StateClasses --> Domain
    OrderRepo --> DB

    style StateClasses fill:#8B5CF6,color:#fff,stroke:#7C3AED
    style OrderService fill:#6366F1,color:#fff,stroke:#4F46E5
    style CatalogListener fill:#0EA5E9,color:#fff,stroke:#0284C7
    style PaymentListener fill:#10B981,color:#fff,stroke:#059669
```

### Implementation flows

#### 1. Create Order Initialization

```mermaid
sequenceDiagram
    participant C as Client
    participant Ctrl as Order Controller
    participant Svc as OrderServiceImpl
    participant Repo as OrderRepository
    participant Event as ApplicationEventPublisher

    C->>Ctrl: POST /api/orders
    Ctrl->>Svc: validate CreateOrderRequest
    Svc->>Repo: persist new Order (Status: PENDING)
    Repo-->>Svc: saved order
    Svc->>Event: publish OrderCreatedEvent
    Svc-->>Ctrl: OrderResponse
    Ctrl-->>C: success response (Order ID)
```

#### 2. Async Coordination via Event Listeners

```mermaid
sequenceDiagram
    participant Event as Event Broker
    participant PL as OrderPaymentListener
    participant Svc as OrderServiceImpl
    participant State as PaidState (OrderState)
    participant Repo as OrderRepository

    Event->>PL: PaymentResultEvent (Success)
    PL->>Svc: processPayment(orderId)
    Svc->>Repo: load Order
    Svc->>State: handlePayment(Order context)
    State-->>Svc: shift state to PAID
    Svc->>Repo: save updated Order
```

#### 3. Manual Status Transition

```mermaid
sequenceDiagram
    participant U as Jastiper/Titiper
    participant Ctrl as Order Controller
    participant Svc as OrderServiceImpl
    participant State as PurchasedState / ShippedState
    participant Repo as OrderRepository

    U->>Ctrl: PATCH /api/orders/{id}/status
    Ctrl->>Svc: UpdateOrderStatusRequest
    Svc->>Repo: load Order
    Svc->>State: attempt valid state transition
    State-->>Svc: apply specific lifecycle logic
    Svc->>Repo: save updated Order
    Svc-->>Ctrl: OrderResponse
    Ctrl-->>U: updated order state
```

### Data model detail

| Model | Key Fields | Why It Exists |
|---|---|---|
| `Order` | id, userId, productId, status, rating, timestamps | Main transaction record tracking who bought what and its current lifecycle state |
| `OrderStatus` | PENDING, PAID, PURCHASED, SHIPPED, COMPLETED, CANCELLED | Enumeration of all valid lifecycle states ensuring strict ordering and predictability |

### DTO detail

| DTO | Direction | Purpose |
|---|---|---|
| `CreateOrderRequest` | Inbound | Accept necessary references (product, user) to begin a transaction |
| `OrderResponse` | Outbound | Return safe order details including current status without exposing internals |
| `UpdateOrderStatusRequest` | Inbound | Request a manual status transition (e.g., Shipped or Completed) |
| `RatingRequest` | Inbound | Submit a numeric rating/review for a successfully completed order |


## 10. Individual Work: Inventory and Catalog Module (Humam Al-labib)

This section is narrowed to the actual Inventory/Catalog implementation that appears in the workspace artifacts:

* `InventoryServiceImpl`
* `CatalogRetrievalServiceImpl`
* `CatalogManagementServiceImpl`
* `InventoryCreateRequest`, `InventoryUpdateRequest`
* `InventoryResponse`
* `CatalogSearchRequest`, `CatalogResponse`
* `StockAdjustmentRequest`
* `InventoryItem`, `CatalogItem`, `ItemCategory`, `ItemStatus`
* `InventoryCatalogFinalCoverageTest`

The module is not just "inventory management". It is the operational boundary for product storage, catalog publishing, stock maintenance, product discovery, and inventory consistency across the platform.

### Actual implementation scope

| Concern                   | Class / Layer                                          | Responsibility                                  |
| ------------------------- | ------------------------------------------------------ | ----------------------------------------------- |
| Add new inventory item    | Controller + `InventoryCreateRequest`                  | Accept item payload and create inventory data   |
| Update inventory item     | Controller + `InventoryUpdateRequest`                  | Edit item information, stock, and metadata      |
| View catalog              | Controller + `CatalogResponse`                         | Return published catalog items for users        |
| Search catalog            | `CatalogRetrievalServiceImpl` + `CatalogSearchRequest` | Search products by keyword, category, or seller |
| Manage stock              | `InventoryServiceImpl` + `StockAdjustmentRequest`      | Increase or decrease item stock safely          |
| Publish/unpublish item    | `CatalogManagementServiceImpl`                         | Control catalog visibility and item lifecycle   |
| Retrieve inventory detail | Controller + `InventoryResponse`                       | Return item detail, stock data, and status      |

### Detailed container view

```mermaid
graph TB
    Client["Client / Frontend"]
    Seller["Seller / Jastiper Frontend"]

    subgraph inventorycatalog["Inventory & Catalog Module"]
        direction TB
        C1["REST Controllers\n/api/inventory\n/api/catalog\n/api/stock/*"]
        S1["InventoryServiceImpl"]
        S2["CatalogRetrievalServiceImpl"]
        S3["CatalogManagementServiceImpl"]
        D1["DTOs\nInventoryCreateRequest\nInventoryUpdateRequest\nInventoryResponse"]
        D2["DTOs\nCatalogSearchRequest\nCatalogResponse\nStockAdjustmentRequest"]
        M1["Models\nInventoryItem\nCatalogItem\nItemCategory\nItemStatus"]
    end

    DB[("PostgreSQL")]
    Order["Order Module"]
    Wallet["Wallet Module"]

    Client --> C1
    Seller --> C1
    C1 --> D1
    C1 --> D2
    C1 --> S1
    C1 --> S2
    C1 --> S3
    S1 --> M1
    S2 --> M1
    S3 --> M1
    S1 --> DB
    S2 --> DB
    S3 --> DB
    S1 --> Order
    S1 --> Wallet

    style inventorycatalog fill:#1E1B4B,color:#E0E7FF,stroke:#6366F1
    style C1 fill:#F97316,color:#fff,stroke:#EA580C
    style S1 fill:#6366F1,color:#fff,stroke:#4F46E5
    style S2 fill:#0EA5E9,color:#fff,stroke:#0284C7
    style S3 fill:#10B981,color:#fff,stroke:#059669
    style DB fill:#3ECF8E,color:#fff,stroke:#22C55E
```

### Component view

```mermaid
graph TB
    Controller["Inventory/Catalog Controllers"]
    InventoryDTO["Inventory DTOs"]
    CatalogDTO["Catalog DTOs"]
    StockDTO["Stock DTOs"]
    InventoryService["InventoryServiceImpl"]
    CatalogRead["CatalogRetrievalServiceImpl"]
    CatalogWrite["CatalogManagementServiceImpl"]
    InventoryRepo["InventoryRepository"]
    CatalogRepo["CatalogRepository"]
    Domain["Domain Models\nInventoryItem, CatalogItem"]
    Validation["Validation + Business Rules"]
    DB["Database"]

    Controller --> InventoryDTO
    Controller --> CatalogDTO
    Controller --> StockDTO
    Controller --> InventoryService
    Controller --> CatalogRead
    Controller --> CatalogWrite

    InventoryService --> Validation
    InventoryService --> InventoryRepo
    InventoryService --> Domain
    CatalogRead --> CatalogRepo
    CatalogRead --> Domain
    CatalogWrite --> CatalogRepo
    CatalogWrite --> InventoryRepo
    CatalogWrite --> Domain

    InventoryRepo --> DB
    CatalogRepo --> DB

    style Validation fill:#8B5CF6,color:#fff,stroke:#7C3AED
    style InventoryService fill:#6366F1,color:#fff,stroke:#4F46E5
    style CatalogRead fill:#0EA5E9,color:#fff,stroke:#0284C7
    style CatalogWrite fill:#10B981,color:#fff,stroke:#059669
```

### Implementation flows

#### 1. Add and update inventory item

```mermaid
sequenceDiagram
    participant S as Seller
    participant Ctrl as Inventory Controller
    participant Svc as InventoryServiceImpl
    participant Repo as InventoryRepository
    participant Resp as InventoryResponse

    S->>Ctrl: POST /api/inventory
    Ctrl->>Svc: validate InventoryCreateRequest
    Svc->>Repo: persist new InventoryItem
    Repo-->>Svc: saved item
    Svc-->>Ctrl: inventory result
    Ctrl-->>S: success response

    S->>Ctrl: PUT /api/inventory/{itemId}
    Ctrl->>Svc: InventoryUpdateRequest
    Svc->>Repo: update inventory data
    Repo-->>Svc: updated item
    Svc-->>Resp: create inventory response
    Resp-->>Ctrl: InventoryResponse
    Ctrl-->>S: updated item detail
```

#### 2. Catalog retrieval and product search

```mermaid
sequenceDiagram
    participant C as Client
    participant Ctrl as Catalog Controller
    participant Svc as CatalogRetrievalServiceImpl
    participant Repo as CatalogRepository
    participant Order as Order Module

    C->>Ctrl: GET /api/catalog
    Ctrl->>Svc: fetch catalog items
    Svc->>Repo: load published products
    Repo-->>Svc: item list
    Svc-->>Ctrl: CatalogResponse
    Ctrl-->>C: catalog data

    C->>Ctrl: GET /api/catalog/search
    Ctrl->>Svc: CatalogSearchRequest
    Svc->>Repo: search by keyword/category
    Repo-->>Svc: filtered items
    Svc->>Order: request popularity metrics
    Order-->>Svc: successful order count
    Svc-->>Ctrl: enriched catalog response
    Ctrl-->>C: searchable catalog view
```

#### 3. Stock adjustment workflow

```mermaid
sequenceDiagram
    participant S as Seller
    participant Ctrl as Stock Controller
    participant Svc as InventoryServiceImpl
    participant Repo as InventoryRepository

    S->>Ctrl: PATCH /api/stock/update
    Ctrl->>Svc: StockAdjustmentRequest
    Svc->>Repo: update available stock
    Repo-->>Svc: stock persisted
    Svc-->>Ctrl: InventoryResponse
    Ctrl-->>S: updated stock information
```

#### 4. Catalog publish and status transition

```mermaid
sequenceDiagram
    participant A as Admin/Seller
    participant Ctrl as Catalog Management Controller
    participant Svc as CatalogManagementServiceImpl
    participant IR as InventoryRepository
    participant CR as CatalogRepository

    A->>Ctrl: GET /api/catalog/manage
    Ctrl->>Svc: fetch inventory items
    Svc->>CR: load published and unpublished items
    CR-->>Svc: item list
    Svc-->>Ctrl: management dashboard
    Ctrl-->>A: catalog data

    A->>Ctrl: PATCH /api/catalog/status
    Ctrl->>Svc: update item status
    Svc->>CR: update catalog visibility
    Svc->>IR: synchronize inventory state
    Svc-->>Ctrl: updated status
    Ctrl-->>A: publish/unpublish result
```


## 11. Conclusion
The current architecture is suitable for the current stage of the project because it keeps development, integration, and deployment relatively simple. Using a modular monolith allows the team to implement features more quickly while maintaining consistent communication between modules such as Authentication, Inventory, Order, and Wallet.

However, the architecture may face challenges if the platform grows significantly in terms of users, transactions, and concurrency. Features such as flash-sale or “war” sessions, wallet balance mutation, refund processing, and concurrent checkout operations introduce higher risks of bottlenecks and data inconsistency.

Risk storming is important because it helps identify these architectural risks before they become production problems. By analyzing possible future failure scenarios early, the team can better understand which modules may eventually require stronger isolation, scalability improvements, and more reliable transaction handling.

The proposed future architecture focuses on gradually separating high-risk modules such as Order, Wallet, and Inventory services while introducing caching, asynchronous processing, and better scalability strategies. This approach allows the system to evolve incrementally without introducing unnecessary complexity too early.