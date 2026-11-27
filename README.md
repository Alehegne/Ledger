# Ledger — Multi-Tenant Double-Entry Accounting Platform

[![Java](https://img.shields.io/badge/Java-25-orange.svg?logo=openjdk)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.1-brightgreen.svg?logo=springboot)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue.svg?logo=postgresql)](https://www.postgresql.org/)
[![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-3.8.0%20(KRaft)-black.svg?logo=apachekafka)](https://kafka.apache.org/)
[![React](https://img.shields.io/badge/React-19.0-61dafb.svg?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg?logo=typescript)](https://www.typescriptlang.org/)
[![Prometheus](https://img.shields.io/badge/Prometheus-v3.2.1-red.svg?logo=prometheus)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-11.5.2-orange.svg?logo=grafana)](https://grafana.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose%20v2-blue.svg?logo=docker)](https://www.docker.com/)
[![Financial Variance](https://img.shields.io/badge/Financial%20Variance-%240.0000-success.svg)]()

> **Ledger** is an enterprise-grade, multi-tenant double-entry accounting engine and financial transaction platform. Built with **Java 25**, **Spring Boot 4.1.1**, **PostgreSQL 16**, **Apache Kafka (KRaft)**, and **React 19**, it enforces mathematical correctness ($\$0.0000$ variance) via database-level immutability triggers, pessimistic concurrency control, distributed idempotency, and a transactional outbox event pipeline.

---

## Executive Overview for Technical Recruiters & Architects

Ledger was engineered from the ground up to solve the critical problems of enterprise financial systems: preventing double-spending, eliminating money creation out of thin air, ensuring strict regulatory auditability (GAAP/IFRS compliance), and maintaining mathematical balance guarantees under high concurrent write loads.

```
       +-------------------------------------------------------------+
       |                  React 19 + TypeScript SPA                  |
       |     (Chart of Accounts, Journal Entries, Audit, Reports)    |
       +------------------------------+------------------------------+
                                      | REST API (Bearer JWT / Idempotency-Key)
                                      v
       +-------------------------------------------------------------+
       |              Spring Boot 4.1.1 Backend Engine               |
       |  - Stateless Spring Security & Multi-Tenant Isolation       |
       |  - Distributed Idempotency Aspect (Atomic Claim-Check)      |
       |  - Row-Level Locking (PESSIMISTIC_WRITE) on Hot Accounts    |
       |  - Snapshot-Isolated (REPEATABLE READ) Reconciliation       |
       |  - Transactional Outbox Dispatcher (FOR UPDATE SKIP LOCKED) |
       +--------------+-------------------------------+--------------+
                      |                               |
         ACID SQL     |                               | Async Events
                      v                               v
       +------------------------------+   +--------------------------+
       |       PostgreSQL 16 DB       |   |    Apache Kafka 3.8.0    |
       |  - NUMERIC(19,4) Money       |   |       (KRaft Mode)       |
       |  - Engine Immutability Trgs  |   |  - Topic: ledger.events  |
       |  - Partial & GIN Indexes     |   +--------------------------+
       +------------------------------+
                      ^
                      | Metrics Scrapes (5s)
       +------------------------------+
       |    Prometheus 3.2.1 Engine   | ---> Grafana 11.5.2 Dashboards
       +------------------------------+
```

### Core Architectural Distinctions
- **Database-Enforced Immutability:** Posted entries and lines cannot be edited or deleted by application bugs or direct SQL queries. PostgreSQL PL/pgSQL triggers (`trg_fn_enforce_journal_entry_immutability`) reject unauthorized mutations with SQLSTATE `23506`.
- **Distributed Atomic Idempotency:** Mutating endpoints enforce client-supplied `Idempotency-Key` headers via an atomic `INSERT ... ON CONFLICT DO NOTHING` claim-check, SHA-256 canonical payload validation, and in-flight HTTP 409 conflict locking.
- **Transactional Outbox Event Streaming:** Eliminates the dual-write problem without distributed two-phase commit (XA). An asynchronous dispatcher queries `outbox_event` via `SELECT ... FOR UPDATE SKIP LOCKED` and publishes to Kafka.
- **Automated Financial Reconciliation:** An automated 4-point audit engine running under `@Transactional(isolation = Isolation.REPEATABLE_READ)` snapshot isolation verifies global debit/credit parity, per-entry balance, and general ledger integrity with **zero balance drift** under active traffic.
- **Rigorous Precision:** Strict prohibition of IEEE-754 floating-point primitives (`float`/`double`). All monetary math uses Java `BigDecimal` with 4 decimal places (`RoundingMode.HALF_UP`) and PostgreSQL `NUMERIC(19, 4)`.

---

## Key Engineering Highlights

### 1. The Fundamental Double-Entry Accounting Invariant
Ledger mathematically guarantees the foundational accounting equation across all tenant transactions:
$$\text{Assets} = \text{Liabilities} + \text{Equity} \quad \iff \quad \sum \text{Debits} - \sum \text{Credits} = 0.0000$$

Every journal entry requires at least two lines, with positive amounts, matching locked tenant currency, and balanced debit and credit totals before transitioning from `DRAFT` to `POSTED`.

```mermaid
sequenceDiagram
    autonumber
    actor User as Accountant
    participant Controller as JournalEntryController
    participant Aspect as IdempotencyAspect
    participant Service as JournalEntryService
    participant DB as PostgreSQL 16
    participant Outbox as OutboxEventService
    participant Kafka as Apache Kafka 3.8.0

    User->>Controller: POST /journal-entries/{id}/post (Idempotency-Key)
    Controller->>Aspect: Intercept Request
    Aspect->>DB: INSERT INTO idempotency_key (atomic claim)
    Aspect->>Service: Proceed to postEntry(id)
    Service->>DB: SELECT FOR UPDATE (Pessimistic Row Lock)
    Note over Service,DB: Verifies Status == DRAFT & Sum(Debits) == Sum(Credits)
    Service->>DB: UPDATE journal_entry SET status='POSTED', posted_at=NOW()
    Note over DB: PostgreSQL Trigger trg_fn_enforce_journal_entry_immutability protects record
    Service->>Outbox: recordEvent("JOURNAL_POSTED", entryPayload)
    Outbox->>DB: INSERT INTO outbox_event (status='PENDING')
    Service->>Controller: 200 OK (JournalEntryResponse)
    Aspect->>DB: UPDATE idempotency_key SET status='COMPLETED', response_body=...
    Controller-->>User: 200 OK (Posted Entry Details)
    
    loop Every 1000ms
        Outbox->>DB: SELECT * FROM outbox_event FOR UPDATE SKIP LOCKED
        Outbox->>Kafka: Publish Record (ledger.events)
        Outbox->>DB: UPDATE outbox_event SET status='PROCESSED'
    end
```

### 2. Concurrency Control Under Contention
To prevent lost updates, race conditions, and double-posting under high traffic, `JournalEntryService` uses pessimistic write locking:
```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select je from JournalEntry je where je.id = :id and je.organization.id = :organizationId")
Optional<JournalEntry> findByIdAndOrganizationIdForUpdate(@Param("id") Long id, @Param("organizationId") Long organizationId);
```
Under local stress testing with 50 concurrent virtual users hitting the exact same hot account pair, this design produced **zero deadlocks, zero connection timeouts, and zero financial variance**.

### 3. Distributed Idempotency State Machine
Mutating operations route through `IdempotencyAspect`, managing an atomic lifecycle in PostgreSQL:
```
                +-----------------------------+
                |  Incoming Idempotency-Key   |
                +--------------+--------------+
                               |
                               v
                     tryInsertClaim() (REQUIRES_NEW)
                               |
               +---------------+---------------+
               |                               |
       [1 Row Inserted]                [0 Rows Inserted]
               |                               |
               v                               v
         Acquired Lock                 SELECT FOR UPDATE
               |                               |
               v                   +-----------+-----------+
       Execute Controller          |                       |
               |             [IN_PROGRESS]            [COMPLETED]
               v                   |                       |
      Persist Response &           v                       v
      status='COMPLETED'     HTTP 409 Conflict        Replay Cached
                             (In-Flight Lock)       HTTP 200 Response
```

---

## Empirical Benchmark & Load Testing Results

Ledger was subjected to 5 comprehensive load testing benchmarks executed via containerized `grafana/k6` agents, with live telemetry scraped by Prometheus and audited by real-time reconciliation runs:

| Benchmark Suite | Test Focus & Concurrency | Reqs / Posts | Error Rate | Financial Variance | Key Result |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **[01-hot-account](docs/load-testing/01-hot-account-report.md)** | Single account pair contention under 50 concurrent VUs | 34,333 reqs / 17,166 posts | **0.00%** | **$0.0000** | HikariCP pool saturated at 10/10 with 28 queued threads; 0 timeouts; ~572 peak RPS. |
| **[02-multi-tenant-isolation](docs/load-testing/02-multi-tenant-isolation-report.md)** | Cross-tenant security & fairness (Org 5 vs Org 6 + 10 Attack VUs) | 34,434 reqs / 15,376 posts | **0.00%** | **$0.0000** | 3,680 malicious cross-tenant injection probes **100% blocked** (HTTP 404/422); perfect 50/50 fair sharing. |
| **[03-idempotency-race](docs/load-testing/03-idempotency-race-report.md)** | Simultaneous duplicate bursts (50 waves $\times$ 20 racers) | 1,101 reqs / 1,000 racing | **0.00%** | **$0.0000** | **Exactly 50 unique entries created**. 369 in-flight HTTP 409s; 50/50 replays passed identically; 0 duplicate entries. |
| **[04-mixed-read-write](docs/load-testing/04-mixed-read-write-report.md)** | 70% analytical reads / 30% writes over 44,000+ entries | 2,025 reqs / 414 posts | **0.00%** | **$0.0000** | Writes maintained **44.5ms median latency** against a large dataset without table locks. |
| **[05-reconciliation-traffic](docs/load-testing/05-reconciliation-under-traffic-report.md)** | Full mathematical audit under continuous 50-VU write churn | 30,836 reqs / 15,416 posts | **0.00%** | **$0.0000** | 3 concurrent audits completed with **4/4 checks passed** and 1.1s latency under `REPEATABLE READ`. |

---

## Technology Stack

| Layer | Component | Version | Architectural Responsibility |
| :--- | :--- | :--- | :--- |
| **Runtime & Language** | Java (OpenJDK) | 25 | Modern language features, Virtual Threads readiness, pattern matching |
| **Framework** | Spring Boot | 4.1.1 | Dependency injection, REST MVC, Spring Data JPA, Spring Security |
| **Database** | PostgreSQL | 16 | Relational ACID storage, PL/pgSQL immutability triggers, partial indexes |
| **Schema Versioning** | Flyway | 10.x | 13 deterministic migrations (`V1` to `V13`) tracking complete schema evolution |
| **Connection Pool** | HikariCP | 5.x | High-throughput JDBC connection management (configured max pool: 10) |
| **Event Streaming** | Apache Kafka | 3.8.0 | High-throughput distributed event streaming running in KRaft mode (no ZooKeeper) |
| **Metrics Registry** | Micrometer | 1.13+ | Dimensional telemetry collector exporting JVM, HikariCP, and custom ledger counters |
| **Time-Series DB** | Prometheus | v3.2.1 | Scrapes authenticated Actuator endpoint (`/actuator/prometheus`) every 5s |
| **Observability UI** | Grafana | 11.5.2 | Automated dashboard provisioning with 15 production telemetry panels |
| **Frontend Framework**| React | 19.0.0 | Single-Page Application with custom AppShell, role guards, and toast notifications |
| **Language & Build** | TypeScript / Vite | 5.x / 6.x | Type-safe domain models, fast HMR, and optimized static asset compilation |
| **CSS & Design** | TailwindCSS | 3.4+ | Enterprise-grade responsive accounting UI layout |
| **Containerization** | Docker / Compose | v2+ | Multi-stage Docker builds, unprivileged non-root users, Nginx reverse proxy |
| **Load Testing** | Grafana k6 | Latest | Scenario-based concurrency, race-condition, and latency benchmark testbeds |

---

## System Architecture

### C4 Container Architecture
```mermaid
flowchart TB
    subgraph BrowserClient["Client Browser"]
        User["Accountant / Auditor / Admin"]
    end

    subgraph DockerCluster["Docker Compose Microservice Cluster"]
        direction TB

        subgraph IngressTier["Ingress & Web Server"]
            Frontend["Frontend Container (ledger-frontend:8080)<br/>- Nginx Alpine (Unprivileged)<br/>- React 19 SPA + TypeScript"]
        end

        subgraph ApplicationTier["Application Core"]
            Backend["Backend API Container (ledger-backend:8080)<br/>- Eclipse Temurin JDK 25<br/>- Spring Boot 4.1.1 MVC Engine<br/>- Stateless Spring Security Filter Chain<br/>- Idempotency & Concurrency Interceptors<br/>- Transactional Outbox Scheduled Poller"]
        end

        subgraph StorageTier["Persistence & Event Streaming"]
            DB[("Database (ledger-db:5432)<br/>- PostgreSQL 16<br/>- Immutability PL/pgSQL Triggers<br/>- NUMERIC(19,4) Precision")]
            Kafka[("Message Broker (ledger-kafka:9092)<br/>- Apache Kafka 3.8.0<br/>- KRaft Mode<br/>- Topic: ledger.events")]
        end

        subgraph TelemetryTier["Observability Stack"]
            Prometheus["Prometheus (ledger-prometheus:9090)<br/>- Pull Scraper (5s Interval)<br/>- Bearer Token Authentication"]
            Grafana["Grafana (ledger-grafana:3000)<br/>- 15-Panel Telemetry Dashboard"]
        end
    end

    User -->|HTTP / SPA Navigation| Frontend
    Frontend -->|Reverse Proxy /api, /auth, /journal-entries| Backend
    Backend -->|JDBC / HikariCP Pool| DB
    Backend -->|Transactional Outbox Poller| DB
    Backend -->|Kafka Producer (KafkaTemplate)| Kafka
    Prometheus -->|Scrape /actuator/prometheus| Backend
    Grafana -->|PromQL Queries| Prometheus
```

---

## One-Command Quickstart

Start the entire 6-container cluster (Backend, Database, Frontend, Kafka, Prometheus, Grafana) with a single command:

```bash
# Clone the repository
git clone https://github.com/your-username/Ledger.git
cd Ledger

# Launch the entire microservice stack
docker compose up -d
```

### Pre-Configured Service Endpoints

| Service | URL | Default Credentials / Role | Notes |
| :--- | :--- | :--- | :--- |
| **Web Application (SPA)** | [http://localhost](http://localhost) | `admin@ledger.test` / `Admin123!` | Served by Nginx on port 80/8080 |
| **Backend REST API** | [http://localhost:8080](http://localhost:8080) | Bearer JWT Authenticated | OpenAPI & Spring Actuator endpoints |
| **Grafana Dashboard** | [http://localhost:3000](http://localhost:3000) | `admin` / `admin` | Pre-provisioned with 15-panel dashboard |
| **Prometheus Telemetry**| [http://localhost:9090](http://localhost:9090) | Open Web Interface | Scrapes backend metrics every 5 seconds |
| **PostgreSQL 16** | `localhost:5433` | `myuser` / `mypassword` / `Ledger_DB` | Exposed on host port 5433 (container: 5432) |
| **Apache Kafka (KRaft)**| `localhost:9092` | PLAINTEXT | Topic `ledger.events` automatically created |

### Seeded Test User Accounts
All seed accounts belong to the primary tenant (`Ledger Bootstrap`, operational currency: `ETB`):

| Persona | Email | Password | Role Permissions |
| :--- | :--- | :--- | :--- |
| **Organization Admin** | `admin@ledger.test` | `Admin123!` | Full Chart of Accounts management, invites, reconciliation audits |
| **Senior Accountant** | `accountant@ledger.test`| `Accountant123!`| Journal entry drafting, balancing, posting, and atomic reversals |
| **Financial Auditor** | `viewer@ledger.test` | `Viewer123!` | Read-only inspection of GL reports, trial balance, and audit trail |
| **Platform Super Admin**| `superadmin@ledger.test`| `SuperAdmin123!`| Multi-tenant provisioning, suspension controls, platform audit log |

---

## Testing & Quality Assurance

The codebase maintains rigorous automated test suites across unit, integration, concurrency, and load testing layers:

```bash
# Run backend test suite (145 integration & unit tests)
./mvnw test

# Run specific high-concurrency stress test
./mvnw test -Dtest=ConcurrentJournalStressTest

# Run frontend test suite (108 Vitest specs across 18 files)
cd frontend
npm test -- --run
```

### Automated Benchmark Suites
The repository includes automated shell runners for reproducing the k6 load testing benchmarks:
```bash
./load-tests/run-hot-account-test.sh
./load-tests/run-multi-tenant-test.sh
./load-tests/run-idempotency-race-test.sh
./load-tests/run-mixed-read-write-test.sh
./load-tests/run-reconciliation-under-traffic.sh
```

---

## In-Depth Documentation Index

For software engineers, architects, and hiring teams interested in deep-dive technical evaluations, the following specialized documentation is available in the [`docs/`](docs/) directory:

- 📑 **[Comprehensive Engineering Investigation Report](docs/comprehensive-engineering-investigation.md):** 20-section architectural breakdown covering trade-offs, operational log evidence, failure modes, security assessments, and 10 technical interview Q&As.
- 📐 **[C4 Architecture Models](docs/c4-architecture.md):** System context, container, component, and code diagrams.
- 🗄️ **[Entity-Relationship Model & Database Design](docs/erd-and-database.md):** Complete schema documentation with DBML visualizer ([`docs/schema.dbml`](docs/schema.dbml)).
- 🔄 **[State Machines & Lifecycle Flows](docs/state-machines-and-flows.md):** State transition specifications for journal entries, reversals, and organizations.
- 📊 **[Empirical Load Testing Reports](docs/load-testing/):** Detailed reports for benchmarks 01 through 05 with timeseries charts and resource utilization logs.
- ☸️ **[Kubernetes Adoption Research](docs/kubernetes-adoption-research.md):** Production readiness blueprint for horizontal pod autoscaling, CloudNativePG operator, and Helm deployment.
- 🤖 **[Gemini AI Integration Research](docs/gemini-ai-integration-research.md):** Architectural research for human-in-the-loop AI journal drafting, real-time Kafka anomaly flagging, and structured OpenAPI JSON outputs.

---

## License

This project is licensed under the [MIT License](LICENSE).
