<div align="center">

<img src="docs/images/hero-banner.jpg" alt="E-Commerce Event-Driven Microservices Hero Banner" width="100%" />

# 🛒 E-Commerce Event-Driven Microservices Platform

**Production-grade distributed commerce architecture engineered with Java 21, Spring Boot, Apache Kafka, React, Keycloak, Polyglot Persistence, and Kubernetes.**

[![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/projects/jdk/21/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-Event_Bus-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white)](https://kafka.apache.org/)
[![React](https://img.shields.io/badge/React-Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Keycloak](https://img.shields.io/badge/Keycloak-26.4_OIDC%2FJWT-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white)](https://www.keycloak.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Minikube_Ingress-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Prometheus](https://img.shields.io/badge/Prometheus-Observability-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)

[Architecture (HLD & LLD)](#-system-design-hld--lld) • [Services](#-microservices-topology) • [Quick Start](#-quick-start) • [Documentation](#-documentation) • [Roadmap](#-engineering-roadmap)

</div>

---

## 🎯 Executive Overview

This repository implements a **full-stack, event-driven e-commerce microservices system** designed around real-world distributed systems principles:

- **Decoupled Asynchronous Messaging:** Services communicate via **Apache Kafka** domain events (`OrderCreatedEvent`, `InventoryReservedEvent`, `InventoryFailedEvent`), avoiding tight synchronous coupling across transactional boundaries.
- **Idempotent Event Consumption:** The Inventory Service persists processed event IDs in **PostgreSQL** to guarantee at-least-once delivery never causes duplicate stock mutations on retries or consumer rebalances.
- **Polyglot Persistence:** **MongoDB** powers flexible order lifecycle documents, **PostgreSQL** enforces ACID inventory & idempotency guarantees, and **Redis** accelerates hot-path reads.
- **Zero-Trust Edge Security:** **Keycloak 26.4** provides OIDC authentication, JWT issuance, and fine-grained RBAC (`USER` / `ADMIN`) enforced at the **Spring Cloud API Gateway** and method-level Spring Security.
- **Cloud-Native Portability:** One-command orchestration for both local **Docker Compose** and **Kubernetes (Minikube + NGINX Ingress)** with **Prometheus** metrics out of the box.

---

## 🏛️ System Design: HLD & LLD

### 1. High-Level Design (HLD)

<div align="center">
  <img src="docs/images/hld-architecture.jpg" alt="High-Level Design Architecture" width="100%" />
</div>

```mermaid
flowchart LR
    Client["React + Vite Frontend"] -->|OIDC Login / JWT| KC["Keycloak 26.4 (OIDC / RBAC)"]
    Client -->|HTTPS / Ingress| GW["Spring Cloud API Gateway"]

    GW -->|/api/orders/**| OS["Order Service"]
    GW -->|/api/inventory/**| IS["Inventory Service"]

    OS -->|Read / Write| MDB[("MongoDB\nOrders")]
    OS -->|Cache| REDIS[("Redis\nDistributed Cache")]

    IS -->|ACID Stock & Idempotency| PG[("PostgreSQL\nInventory + Processed Events")]

    OS <-->|Domain Events| KAFKA(("Apache Kafka\nEvent Backbone"))
    IS <-->|Domain Events| KAFKA

    PROM["Prometheus"] -.->|Scrape /actuator/prometheus| GW
    PROM -.-> OS
    PROM -.-> IS
```

#### HLD Architectural Pillars
| Layer | Technology | Responsibility |
|---|---|---|
| **Presentation** | React, Vite, Keycloak JS | SPA storefront, OIDC login flow, JWT bearer propagation |
| **Edge & Routing** | Spring Cloud Gateway, NGINX Ingress | Single entry point (`ecommerce.local`), path routing, topology hiding |
| **Identity & Access** | Keycloak 26.4 | OIDC identity provider, JWT signing, realm roles (`ADMIN`, `USER`) |
| **Compute** | Java 21, Spring Boot 3.x | Domain-driven `Order Service` & `Inventory Service` + `shared_lib` |
| **Event Backbone** | Apache Kafka + ZooKeeper | Asynchronous event streaming & decoupled saga coordination |
| **Storage & Cache** | MongoDB, PostgreSQL, Redis | Polyglot persistence matched to each service's consistency model |
| **Observability** | Micrometer, Actuator, Prometheus | JVM, HTTP, Kafka, and business metrics scraping |

---

### 2. Low-Level Design (LLD)

<div align="center">
  <img src="docs/images/lld-event-flow.jpg" alt="Low-Level Design Event Flow" width="100%" />
</div>

```mermaid
sequenceDiagram
    autonumber
    actor User as Client (React SPA)
    participant KC as Keycloak (OIDC)
    participant GW as API Gateway
    participant OS as Order Service
    participant Redis as Redis Cache
    participant Mongo as MongoDB
    participant Kafka as Apache Kafka
    participant IS as Inventory Service
    participant PG as PostgreSQL

    User->>KC: Authenticate (OIDC)
    KC-->>User: JWT Access Token (Roles)
    User->>GW: POST /api/orders (Bearer JWT)
    GW->>OS: Forward Request + JWT Claims
    OS->>IS: Pre-check Inventory Availability
    OS->>Mongo: Persist Order (PENDING)
    OS->>Kafka: Publish OrderCreatedEvent (eventId)

    Kafka-->>IS: Consume OrderCreatedEvent
    IS->>PG: Check processed_events(eventId)
    alt Event Already Processed
        PG-->>IS: Duplicate detected -> Ack & Skip
    else New Event
        IS->>PG: Deduct Stock + Insert processed_events (TX)
        IS->>Kafka: Publish InventoryReservedEvent / InventoryFailedEvent
    end

    Kafka-->>OS: Consume Inventory Result
    OS->>Mongo: Update Order Status (CONFIRMED / CANCELLED)
    OS->>Redis: Evict / Refresh Order Cache
```

#### LLD Engineering Guarantees
- **Idempotency Barrier:** Every Kafka consumer checks and records `eventId` inside a PostgreSQL transaction before mutating inventory, preventing double-deductions under Kafka's at-least-once delivery semantics.
- **Role-Based Access Control (RBAC):** Method-level `@PreAuthorize` guards ensure stock mutation endpoints in `Inventory Service` are restricted exclusively to `ADMIN` JWT principals.
- **Cache Coherence:** Redis caches frequently accessed read payloads while order state transitions invalidate/update stale entries.

---

## 🧩 Microservices Topology

| Component | Path | Core Responsibility |
|---|---|---|
| **API Gateway** | `backend/gateway_service` | Centralized ingress, route predicates, and JWT propagation |
| **Order Service** | `backend/order_service` | Order lifecycle (create, update, cancel), MongoDB persistence, Kafka producer/consumer |
| **Inventory Service** | `backend/inventory_service` | Stock management, reservation/restoration, PostgreSQL ACID store, idempotency table |
| **Shared Library** | `backend/shared_lib` | Canonical event contracts, DTOs, and cross-service utilities |
| **Keycloak Import** | `backend/keycloak-import` | Pre-configured realm, clients, and role definitions |
| **React Frontend** | `frontend` | Vite-powered SPA integrated with Keycloak JS adapter |

---

## 📂 Repository Structure

```text
.
├── backend/
│   ├── gateway_service/      # Spring Cloud Gateway
│   ├── order_service/        # Order domain microservice (MongoDB + Redis + Kafka)
│   ├── inventory_service/    # Inventory domain microservice (PostgreSQL + Kafka)
│   ├── shared_lib/           # Shared event schemas & DTOs
│   ├── keycloak-import/      # Realm & RBAC bootstrap config
│   ├── deploy/prometheus/    # Prometheus scrape configuration
│   ├── k8s/                  # Kubernetes manifests & Ingress rules
│   ├── docker-compose.yml
│   └── docker-compose.k8s.yml
├── frontend/                 # React + Vite storefront
├── docs/                     # Deep-dive architecture, security & ops guides
│   └── images/               # Visual architecture & design assets
├── start.sh                  # Unified startup script (Compose / K8s)
└── stop.sh                   # Unified teardown script
```

---

## 🚀 Quick Start

### Option A: Local Docker Compose

**Prerequisites:** Docker & Docker Compose

```bash
# Build and start the entire stack
./start.sh

# Start without rebuilding images
./start.sh --no-build

# Tear down the environment
./stop.sh
```

| Service | Endpoint |
|---|---|
| **Frontend (React)** | `http://localhost:5173` |
| **API Gateway** | `http://localhost:8080` |
| **Prometheus** | `http://localhost:9090` |

> **Note:** Check `backend/docker-compose.yml` for the mapped Keycloak port.

---

### Option B: Kubernetes (Minikube + NGINX Ingress)

**Prerequisites:** Docker, `kubectl`, and Minikube

```bash
# Deploy to Minikube with Ingress
./start.sh k8s

# Useful flags
./start.sh k8s --no-build
./start.sh k8s --no-hosts

# Tear down Kubernetes deployment
./stop.sh k8s
```

Configured Ingress hostnames:
- Storefront: `http://ecommerce.local`
- Identity Provider: `http://keycloak.ecommerce.local`

---

## 📚 Documentation

| Guide | Description |
|---|---|
| [Architecture & Responsibilities](docs/ARCHITECTURE.md) | Service boundaries, polyglot storage, and observability |
| [Security & Keycloak Setup](docs/SECURITY.md) | OIDC flows, JWT claims, and RBAC configuration |
| [Docker Compose Guide](docs/DOCKER-COMPOSE.md) | Local development setup and troubleshooting |
| [Kubernetes & Minikube Guide](docs/KUBERNETES.md) | Cluster deployment, Ingress, and DNS configuration |
| [Development & Testing](docs/DEVELOPMENT.md) | Metrics, testing strategy, and design decisions |

---

## 🗺️ Engineering Roadmap

- [ ] **Transactional Outbox Pattern** (Debezium / polling publisher) for atomic DB + Kafka writes
- [ ] **Distributed Tracing** with OpenTelemetry & Jaeger/Tempo
- [ ] **Grafana Dashboards** pre-provisioned for JVM, Kafka consumer lag, and business KPIs
- [ ] **Resilience Patterns** with Resilience4j circuit breakers, bulkheads, and DLQ replay
- [ ] **CI/CD Pipeline** via GitHub Actions (build, test, Trivy scan, container publish)
- [ ] **Payment & Notification Microservices** to complete the checkout saga

---

## 👨‍💻 Engineering Leadership & Author

<table>
  <tr>
    <td width="160" align="center">
      <img src="docs/images/principal-engineer.jpg" width="140" style="border-radius: 12px;" alt="Ayush Tiwari - Principal Engineer & Systems Architect" />
    </td>
    <td>
      <h3>Ayush Tiwari</h3>
      <p><strong>Principal Systems Engineer &amp; Architect</strong></p>
      <p>
        Designing resilient, event-driven distributed systems, cloud-native microservices, and zero-trust architectures.
      </p>
      <p>
        📧 <a href="mailto:iamayush522@gmail.com">iamayush522@gmail.com</a>
      </p>
    </td>
  </tr>
</table>

---

## 🙏 Acknowledgements

Some development tasks were assisted by AI coding tools, including GitHub Copilot and OpenAI models.
