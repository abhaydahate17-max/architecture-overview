# System Architecture Overview

This document provides a comprehensive overview of the system architecture using Mermaid diagrams.

## High-Level Architecture Diagram

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Web["Web Browser"]
        Mobile["Mobile App"]
        Desktop["Desktop Client"]
    end

    subgraph API["API Gateway & Load Balancing"]
        LB["Load Balancer"]
        Gateway["API Gateway"]
    end

    subgraph Services["Microservices"]
        Auth["Authentication Service"]
        User["User Service"]
        Product["Product Service"]
        Order["Order Service"]
        Payment["Payment Service"]
    end

    subgraph Data["Data Layer"]
        UserDB["User Database"]
        ProductDB["Product Database"]
        OrderDB["Order Database"]
        Cache["Redis Cache"]
    end

    subgraph External["External Services"]
        PaymentGW["Payment Gateway"]
        Email["Email Service"]
        Storage["Cloud Storage"]
    end

    subgraph Monitoring["Monitoring & Logging"]
        Logs["Log Aggregation"]
        Metrics["Metrics & Monitoring"]
        Alerts["Alert System"]
    end

    Web --> LB
    Mobile --> LB
    Desktop --> LB
    LB --> Gateway
    
    Gateway --> Auth
    Gateway --> User
    Gateway --> Product
    Gateway --> Order
    Gateway --> Payment

    Auth --> UserDB
    User --> UserDB
    Product --> ProductDB
    Order --> OrderDB
    
    Auth --> Cache
    User --> Cache
    Product --> Cache

    Payment --> PaymentGW
    Order --> Email
    Product --> Storage

    Auth -.-> Logs
    User -.-> Logs
    Product -.-> Logs
    Order -.-> Logs
    Payment -.-> Logs
    
    Services -.-> Metrics
    Metrics --> Alerts

    style Client fill:#e1f5ff
    style API fill:#f3e5f5
    style Services fill:#e8f5e9
    style Data fill:#fff3e0
    style External fill:#fce4ec
    style Monitoring fill:#f1f8e9
```

## Authentication Flow

```mermaid
sequenceDiagram
    participant Client as Client Application
    participant Gateway as API Gateway
    participant Auth as Auth Service
    participant DB as User Database
    participant Cache as Cache

    Client->>Gateway: POST /login (credentials)
    Gateway->>Auth: Forward credentials
    Auth->>DB: Query user
    DB-->>Auth: User data
    Auth->>Auth: Validate password
    Auth->>Auth: Generate JWT token
    Auth->>Cache: Store session
    Cache-->>Auth: Session stored
    Auth-->>Gateway: Return JWT token
    Gateway-->>Client: 200 OK with token

    Client->>Gateway: GET /api/resource (with JWT)
    Gateway->>Gateway: Validate token
    Gateway->>Auth: Verify token signature
    Auth-->>Gateway: Token valid
    Gateway->>Gateway: Check authorization
    Gateway-->>Client: 200 OK with resource data
```

## Database Schema Relationship

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER ||--o{ PAYMENT : makes
    ORDER ||--|{ PRODUCT : contains
    PRODUCT ||--o{ INVENTORY : tracks
    PAYMENT ||--o{ TRANSACTION : records

    USER {
        int user_id PK
        string email UK
        string username UK
        string password_hash
        timestamp created_at
        timestamp updated_at
    }

    ORDER {
        int order_id PK
        int user_id FK
        timestamp order_date
        decimal total_amount
        string status
    }

    PRODUCT {
        int product_id PK
        string name
        text description
        decimal price
        int category_id
    }

    PAYMENT {
        int payment_id PK
        int order_id FK
        int user_id FK
        decimal amount
        string status
    }

    INVENTORY {
        int inventory_id PK
        int product_id FK
        int quantity
        int reserved
    }

    TRANSACTION {
        int transaction_id PK
        int payment_id FK
        string type
        decimal amount
        timestamp timestamp
    }
```

## Deployment Architecture

```mermaid
graph LR
    subgraph Dev["Development"]
        DevGit["Git Repository"]
    end

    subgraph CI["CI/CD Pipeline"]
        Build["Build"]
        Test["Test"]
        Security["Security Scan"]
    end

    subgraph Registry["Container Registry"]
        Images["Docker Images"]
    end

    subgraph Prod["Production Environment"]
        K8s["Kubernetes Cluster"]
        Ingress["Ingress Controller"]
        Services["Services"]
        Pods["Pods"]
    end

    subgraph Infra["Infrastructure"]
        DNS["DNS"]
        CDN["CDN"]
        Backup["Backup Storage"]
    end

    DevGit -->|Push| CI
    CI -->|Build| Build
    Build -->|Test| Test
    Test -->|Scan| Security
    Security -->|Push| Registry
    
    Registry -->|Deploy| K8s
    K8s -->|Routes| Ingress
    Ingress -->|Routes| Services
    Services -->|Manages| Pods

    K8s -.->|Updates| DNS
    Pods -.->|Cache| CDN
    K8s -.->|Backup| Backup

    style Dev fill:#e0e0e0
    style CI fill:#ffecb3
    style Registry fill:#c8e6c9
    style Prod fill:#bbdefb
    style Infra fill:#f8bbd0
```

## System Components Details

### Client Layer
- **Web Browser**: React/Vue/Angular SPA
- **Mobile App**: Native iOS/Android or React Native
- **Desktop Client**: Electron-based application

### API Layer
- **Load Balancer**: Distributes traffic across API Gateway instances
- **API Gateway**: Routes requests, handles rate limiting, authentication

### Microservices
- **Authentication Service**: User login, token generation, validation
- **User Service**: User profile management
- **Product Service**: Product catalog and inventory
- **Order Service**: Order processing and management
- **Payment Service**: Payment processing integration

### Data Layer
- **Primary Databases**: PostgreSQL/MySQL for persistent storage
- **Cache Layer**: Redis for session storage and caching

### External Services
- **Payment Gateway**: Third-party payment processing
- **Email Service**: Transactional emails (confirmations, notifications)
- **Cloud Storage**: S3 or similar for file storage

### Monitoring
- **Log Aggregation**: ELK Stack or similar
- **Metrics**: Prometheus for metrics collection
- **Alerts**: PagerDuty or similar for incident management

---

*Last Updated: 2026-08-28*
