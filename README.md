# Distributed Fraud Signal Aggregation Engine

A Spring Boot based distributed system that ingests fraud-related signals from multiple producers, aggregates user and session context, computes a risk score, opens review cases, and preserves a full audit trail for explainability.

## Why this project

This project is meant to showcase:

- Spring Boot microservice design
- event-driven communication with Kafka
- low-latency aggregation with Redis
- durable storage with PostgreSQL
- distributed tracing and observability
- explainable fraud scoring and case workflows

## Architecture

```mermaid
flowchart LR
    A["External Producers / Client Apps"] --> B["Spring Cloud Gateway"]

    B --> C["Signal Ingestion Service"]
    B --> H["Case Management Service"]
    B --> I["Rule Admin API (optional)"]

    C --> K[(Kafka)]
    C --> CDB[(PostgreSQL)]

    K --> D["Profile Aggregation Service"]
    K --> E["Scoring Service"]
    K --> G["Audit / Explanation Service"]
    K --> N["Notification Service"]

    D --> R[(Redis)]
    D --> DDB[(PostgreSQL)]
    D --> K

    E --> R
    E --> EDB[(PostgreSQL)]
    E --> K

    K --> H
    H --> HDB[(PostgreSQL)]
    H --> K

    G --> GDB[(PostgreSQL)]

    N --> NDB[(PostgreSQL)]

    J["Eureka Server"] --- C
    J --- D
    J --- E
    J --- G
    J --- H
    J --- N
    J --- B

    O["Zipkin / OpenTelemetry"] --- C
    O --- D
    O --- E
    O --- G
    O --- H
    O --- N

    P["Spring Boot Actuator / Metrics"] --- C
    P --- D
    P --- E
    P --- G
    P --- H
    P --- N
```

## Architecture walkthrough

### 1. Spring Cloud Gateway

Acts as the single external entry point for the platform. It routes inbound requests to the right service and can later handle authentication, request logging, and rate limiting.

### 2. Signal Ingestion Service

Receives fraud-related signals from external systems such as authentication systems, transaction processors, or monitoring tools.

Responsibilities:

- validate incoming payloads
- normalize event shape
- add correlation IDs
- persist raw signal metadata if required
- publish events to Kafka

### 3. Kafka

Kafka is the event backbone of the platform. It decouples producers from consumers and allows multiple downstream services to react to the same fraud signal independently.

Typical topics:

- `fraud-signals-raw`
- `fraud-signals-enriched`
- `fraud-score-generated`
- `fraud-case-created`
- `fraud-notification-requested`

### 4. Profile Aggregation Service

Builds short-lived context around a user, account, session, device, or IP address.

Examples:

- failed login count in last 5 minutes
- recent device changes
- recent IP changes
- transaction burst count

Redis is used for fast counters and time-window aggregation, while PostgreSQL can store snapshots or derived aggregation records when durable history is needed.

### 5. Scoring Service

Consumes signals and enriched profiles to compute a fraud risk score.

Examples of scoring inputs:

- failed login burst
- unusual IP
- new device
- high-value transfer

Outputs:

- score
- decision
- explanation metadata for audit

### 6. Case Management Service

Converts suspicious decisions into operational review cases.

Possible statuses:

- `OPEN`
- `UNDER_REVIEW`
- `CONFIRMED_FRAUD`
- `FALSE_POSITIVE`
- `RESOLVED`

This service gives the platform a real workflow layer instead of stopping at a numeric score.

### 7. Audit / Explanation Service

Stores why a fraud decision was made. This is critical for debugging, trust, and compliance.

Examples of explanation data:

- which signals contributed to the score
- what profile facts were used
- which service produced the final decision

### 8. Notification Service

Consumes case creation or escalation events and sends notifications to investigators or downstream systems. This should remain asynchronous so delivery failures do not block the main fraud evaluation flow.

### 9. Eureka Server

Provides service discovery so services and the gateway do not need hardcoded hostnames.

### 10. Observability stack

The system should expose:

- Actuator health and metrics endpoints
- distributed tracing through OpenTelemetry or Zipkin
- correlation IDs for request and event tracing

## Example end-to-end flow

1. An authentication system sends repeated `FAILED_LOGIN` signals.
2. A transaction system sends a `HIGH_VALUE_TRANSFER` signal.
3. Signal Ingestion Service publishes events to Kafka.
4. Profile Aggregation Service groups recent behavior for the user.
5. Scoring Service calculates a high-risk score.
6. Case Management Service opens a fraud review case.
7. Audit / Explanation Service stores the contributing reasons.
8. Notification Service alerts the fraud operations team.

## Suggested services for the first milestone

Start with a lean version before building the full platform:

- `signal-ingestion-service`
- `scoring-service`
- `case-management-service`
- shared local infrastructure with Kafka, PostgreSQL, and Redis

Then add:

- `profile-aggregation-service`
- `audit-explanation-service`
- `notification-service`
- `gateway`
- `eureka-server`
- tracing and metrics

## Tech stack

- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA
- PostgreSQL
- Redis
- Kafka
- Spring Cloud Gateway
- Eureka
- OpenTelemetry or Zipkin
- Docker Compose
- JUnit 5 and Mockito

## Development phases

### Phase 1: core MVP

- bootstrap three services
- define event contracts
- wire PostgreSQL, Redis, and Kafka locally
- ingest signals and create fraud cases

### Phase 2: enrichment and scoring maturity

- add aggregation windows in Redis
- add weighted or rule-based scoring
- store scoring explanations

### Phase 3: operations and observability

- add gateway and service discovery
- add tracing, health checks, and metrics
- add retries and dead-letter handling

### Phase 4: production-grade reliability

- idempotent consumers
- outbox pattern
- circuit breakers and timeouts
- alert deduplication and replay support

## Backlog

See [docs/ISSUE_BACKLOG.md](docs/ISSUE_BACKLOG.md) for a starter issue list with suggested implementation order.
