# 🚀 GateKeeper – Custom Multi-Tenant API Gateway & API Management Platform

<p align="center">
  <strong>A centralized API Gateway platform built with Java and Spring Boot Microservices.</strong>
</p>

GateKeeper is a custom, multi-tenant API Gateway and API Management platform designed to provide centralized API routing, authentication, authorization, traffic control, configuration management, and analytics.

It follows a microservices architecture with a clear separation between the **Control Plane**, **Data Plane**, and **Analytics Service**.

The platform is designed to help organizations manage multiple backend APIs through a centralized gateway while maintaining tenant isolation, security, and scalability.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Architecture](#-system-architecture)
- [Microservices](#-microservices)
- [Technology Stack](#-technology-stack)
- [Core Features](#-core-features)
- [Request Flow](#-request-flow)
- [Multi-Tenancy](#-multi-tenancy)
- [Database Design](#-database-design)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Configuration](#-configuration)
- [API Endpoints](#-api-endpoints)
- [Security](#-security)
- [Project Roadmap](#-project-roadmap)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

---

## 🎯 Overview

Modern applications often consist of multiple independent backend services. Managing their endpoints, authentication, routing policies, and monitoring separately can increase application complexity.

GateKeeper addresses this problem by introducing a centralized API Gateway that acts as an entry point between clients and backend services.

### Key Objectives

- Centralized API management.
- Dynamic request routing.
- Multi-tenant architecture.
- JWT-based authentication and role-based authorization.
- Redis-based rate limiting and idempotency.
- Kafka-based asynchronous communication.
- API traffic analytics and monitoring.
- Route configuration versioning and auditing.

## 🏗️ System Architecture

GateKeeper consists of three independent Spring Boot microservices.

```text
                       API CLIENTS
                           |
                           |
                    SMART GATEWAY
                     (Data Plane)
                           |
                +----------+----------+
                |          |          |
              Redis      Kafka    Backend APIs
                |          |
                |          |
                |     Analytics Service
                |          |
                |       MongoDB
                |
                |
              Rate Limiting
              Idempotency


                  CONTROL PLANE

                  React Frontend
                        |
                        |
              API Management Service
                        |
                      MySQL
                        |
                      Kafka
                        |
              Configuration Events
                        |
                 Smart Gateway
```

### Control Plane vs Data Plane

| Control Plane | Data Plane |
|---|---|
| API Management Service | Smart Gateway Service |
| Manages organizations | Processes API requests |
| Manages management users | Matches API routes |
| Creates and updates routes | Enforces gateway policies |
| Maintains configuration versions | Forwards requests |
| Maintains audit records | Publishes access events |

---

## ⚙️ Microservices

### 1. API Management Service

**Role: Control Plane**

Responsible for managing the configuration and administration of the GateKeeper platform.

Responsibilities:

- Organization management.
- Management user management.
- JWT-based management authentication.
- Role-based access control.
- API route management.
- Route configuration and policy management.
- Configuration versioning.
- Control Plane auditing.
- Providing active route configurations to Smart Gateway.

**Database:** MySQL

### 2. Smart Gateway Service

**Role: Data Plane**

Responsible for processing incoming API requests and forwarding them to the appropriate backend services.

Responsibilities:

- Dynamic API routing.
- Tenant-based route resolution.
- JWT validation.
- Route-level authorization.
- Redis-based rate limiting.
- POST request idempotency.
- Path rewriting.
- Request header manipulation.
- Request timeout handling.
- Consuming configuration synchronization events.
- Publishing API access events.

**Technologies:** Redis, Kafka, Spring Security and Spring REST Client.

### 3. Analytics Service

**Role: Analytics and Observability**

Responsible for processing gateway traffic events asynchronously.

Responsibilities:

- Consuming Kafka access events.
- Processing API request metadata.
- Tracking request counts.
- Monitoring response times.
- Tracking failed requests.
- Recording rate-limit violations.
- Supporting API usage analytics.

**Database:** MongoDB

---

## 💻 Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Java 21 |
| Backend Framework | Spring Boot 4.1.1 |
| Security | Spring Security, JWT |
| ORM | Spring Data JPA, Hibernate |
| Relational Database | MySQL |
| NoSQL Database | MongoDB |
| Distributed Cache | Redis |
| Message Broker | Apache Kafka |
| API Communication | REST APIs, HTTP |
| Build Tool | Maven |
| Containerization | Docker |
| API Testing | Postman |
| Version Control | Git, GitHub |

---

## ✨ Core Features

### 1. Multi-Tenancy

GateKeeper supports multiple organizations on a shared API Gateway platform.

Example:

```text
GateKeeper
    |
    |--- FoodFast
    |      |
    |      |--- Orders API
    |      |--- Restaurant API
    |
    |--- QuickShop
           |
           |--- Orders API
           |--- Products API
```

Each organization has its own route configurations and management permissions.

### 2. Role-Based Access Control (RBAC)

GateKeeper defines three management roles:

| Role | Responsibility |
|---|---|
| PLATFORM_ADMIN | Manages organizations and platform administration |
| TENANT_ADMIN | Manages routes and policies belonging to their organization |
| GATEWAY_SERVICE | Reads active gateway configurations |

Management API namespaces:

```http
/api/platform/**
/api/tenant/**
/api/gateway/**
```

### 3. JWT Authentication

Management users authenticate through:

```http
POST /api/auth/login
```

After successful authentication, a JWT is generated.

Subsequent protected requests use:

```http
Authorization: Bearer <JWT_TOKEN>
```

The Smart Gateway validates management-issued tokens locally using configured signing key material.

### 4. Dynamic API Routing

Routes are managed through configuration instead of hardcoded routing conditions.

Example:

**Incoming Request:**

```http
GET /foodfast/orders
```

**Gateway Route:**

```text
/foodfast/orders/**
```

**Target Backend:**

```text
http://localhost:8093/orders
```

The Smart Gateway identifies the tenant, matches the route, applies the configured policies, and forwards the request.

### 5. Redis-Based Rate Limiting

Redis maintains shared request counters to enforce configured rate limits.

Example:

```text
Route: /foodfast/orders

Rate Limit: 100 requests/minute
```

Requests exceeding the configured limit are rejected.

### 6. POST Request Idempotency

GateKeeper uses Redis to support idempotency for configured POST routes.

Clients provide an idempotency key:

```http
Idempotency-Key: unique-request-123
```

This helps prevent duplicate processing when clients retry requests.

### 7. Kafka-Based Configuration Synchronization

When route configurations change, the API Management Service publishes configuration-change notifications through Kafka.

```text
API Management Service
          |
          v
     Local Event
          |
          v
     Event Listener
          |
          v
    AFTER_COMMIT
          |
          v
     Kafka Topic
          |
          v
 Smart Gateway Consumer
          |
          v
 Refresh In-Memory Routes
```

MySQL remains the source of truth for route configurations.

### 8. API Traffic Analytics

The Smart Gateway publishes access events to Kafka.

The Analytics Service consumes these events and stores analytics information in MongoDB.

Example tracked information:

- Request count.
- HTTP method.
- Route information.
- Response status.
- Request duration.
- Failed requests.
- Rate-limit violations.

### 9. Configuration Versioning and Auditing

GateKeeper maintains:

- Route configuration history.
- Configuration version numbers.
- Administrative activity records.
- Actor and operation information.
- Success and failure results.

This helps maintain configuration traceability and accountability.

---

## 🔄 Request Flow

A typical request follows this sequence:

1. A client sends an HTTP request to Smart Gateway.
2. Smart Gateway identifies the tenant from the organization slug.
3. The gateway matches the incoming request against its active route configuration.
4. It checks route activation and allowed HTTP methods.
5. It performs the configured authentication and authorization checks.
6. Redis is consulted when rate limiting or idempotency is required.
7. The gateway applies path rewriting and header rules.
8. The request is forwarded to the target backend service.
9. The backend response is returned to the client.
10. Request metadata is published asynchronously to Kafka for analytics.

---

## 🏢 Multi-Tenancy

GateKeeper identifies organizations using unique organization slugs.

Example:

```text
FoodFast:
    /foodfast/orders/**
    /foodfast/restaurants/**

QuickShop:
    /quickshop/orders/**
    /quickshop/products/**
```

Both organizations can have a route named `orders` because route identity is scoped by organization.

```text
UNIQUE (organization_id, route_id)
```

This ensures that one organization's route configuration is isolated from another organization's configuration.

---

## 🗄️ Database Design

### MySQL – API Management Service

Stores structured management and configuration information.

| Table | Purpose |
|---|---|
| organizations | Organization information |
| management_users | Management identities |
| api_routes | API route configurations |
| route_allowed_methods | Allowed HTTP methods |
| route_header_rules | Header policies |
| route_configuration_versions | Configuration history |
| control_plane_audit_records | Administrative audit history |

### Redis – Smart Gateway

Used for:

- Rate-limit counters.
- Idempotency keys.
- Temporary request state.

### MongoDB – Analytics Service

Stores gateway access events and analytics information.

---

## 📁 Project Structure

```text
GateKeeper/
│
├── api-management-service/
│   └── api-management-service/
│       ├── src/
│       └── pom.xml
│
├── smart-gateway-service/
│   └── smart-gateway-service/
│       ├── src/
│       └── pom.xml
│
├── analytics-service/
│   ├── src/
│   └── pom.xml
│
├── compose.yaml
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have installed:

- Java 21 or later compatible with the project.
- Maven.
- MySQL.
- MongoDB.
- Docker Desktop.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/Surajkumarx077/GateKeeper.git
```

```bash
cd GateKeeper
```

### 2. Start Redis and Kafka

The repository includes a Docker Compose configuration for Redis and Kafka.

Run:

```bash
docker compose up -d
```

Check running containers:

```bash
docker compose ps
```

Stop the infrastructure:

```bash
docker compose down
```

### 3. Configure Databases

Make sure MySQL and MongoDB are running.

Create the required MySQL database and configure the database connections in the API Management Service.

Configure the MongoDB connection in the Analytics Service.

Also configure Redis and Kafka connection properties for the relevant services.

### 4. Run API Management Service

Open a terminal:

```bash
cd api-management-service/api-management-service
```

Run:

```bash
mvn spring-boot:run
```

### 5. Run Smart Gateway Service

Open another terminal:

```bash
cd smart-gateway-service/smart-gateway-service
```

Run:

```bash
mvn spring-boot:run
```

### 6. Run Analytics Service

Open another terminal:

```bash
cd analytics-service
```

Run:

```bash
mvn spring-boot:run
```

**Note:** Configure the required database credentials, ports, and connection properties before starting the services. Actual service ports depend on their application configuration.

---

## 🔐 Security

GateKeeper follows separate authentication boundaries for platform management and tenant applications.

Important security principles:

- JWT-based management authentication.
- Role-based access control.
- Tenant-level authorization.
- Organization-specific route isolation.
- Read-only Gateway Service Account.
- Separation of management identities and tenant customers.
- Sensitive credential filtering from analytics events.

Tenant backends remain responsible for business-level customer authentication and authorization.

---

## 📌 API Endpoints

The following are the designed API namespaces and example endpoints.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/login` | Management login |
| POST | `/api/platform/organisations` | Create organization |
| GET | `/api/gateway/routes` | Retrieve active gateway routes |
| GET/POST/PUT/DELETE | `/api/tenant/**` | Tenant route management |
| GET | `/health` | Health check |

Refer to the service implementation for the currently available endpoint contracts.

---

## 🚧 Project Roadmap

GateKeeper is currently under development.

- [x] Create three Spring Boot microservice projects.
- [x] Configure Maven dependencies.
- [x] Add Docker Compose infrastructure for Redis and Kafka.
- [ ] Implement organization management.
- [ ] Implement management authentication.
- [ ] Implement JWT security and RBAC.
- [ ] Implement tenant isolation.
- [ ] Implement API route management.
- [ ] Implement configuration versioning.
- [ ] Implement Control Plane auditing.
- [ ] Implement dynamic request routing.
- [ ] Implement Redis-based rate limiting.
- [ ] Implement POST idempotency.
- [ ] Implement Kafka configuration synchronization.
- [ ] Implement Kafka access-event processing.
- [ ] Implement MongoDB analytics.
- [ ] Implement integration testing.
- [ ] Add React management dashboard.
- [ ] Complete Docker-based deployment.

*The roadmap indicates project progress and intended work; checked items should be kept aligned with the actual repository.*

---

## 🔮 Future Enhancements

Potential improvements include:

- Advanced API monitoring dashboard.
- Distributed tracing.
- High-availability deployment.
- Improved configuration management.
- Automated CI/CD pipelines.
- Enhanced gateway observability.
- Production-ready deployment and security hardening.

---

## 👨‍💻 Author

**Suraj Kumar**

- GitHub: [@Surajkumarx077](https://github.com/Surajkumarx077)
- Project Repository: [GateKeeper](https://github.com/Surajkumarx077/GateKeeper)

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <strong>GateKeeper – One Gateway. Multiple Tenants. Centralized API Management.</strong>
</p>
