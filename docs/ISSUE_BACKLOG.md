# Starter Issue Backlog

This file contains issue-ready backlog items in a practical build order. Each item can be copied into GitHub as an issue.

## 1. Bootstrap repository structure for microservices

Description:

Create the initial folder structure for the platform. Decide whether to use a multi-module Maven setup or separate service folders, and add a base README for local development conventions.

Acceptance criteria:

- repository has a clear top-level service structure
- naming convention is documented
- common local development instructions are present

## 2. Add Docker Compose for local infrastructure

Description:

Create `docker-compose.yml` for PostgreSQL, Redis, Kafka, and any required Kafka dependency stack.

Acceptance criteria:

- local infra starts with one command
- PostgreSQL, Redis, and Kafka are reachable locally
- environment variables are documented

## 3. Create signal-ingestion-service Spring Boot app

Description:

Initialize the first Spring Boot service responsible for receiving fraud signals from external producers.

Acceptance criteria:

- Spring Boot app starts successfully
- base package structure exists
- health endpoint is available

## 4. Implement `POST /signals` API in signal-ingestion-service

Description:

Add an API to receive fraud signal payloads with validation and request tracing support.

Acceptance criteria:

- payload validation is implemented
- invalid payloads return proper error responses
- correlation ID is generated or propagated

## 5. Publish raw fraud signal events to Kafka

Description:

After accepting a valid signal, publish a normalized event to Kafka for downstream processing.

Acceptance criteria:

- Kafka producer is configured
- events are published to `fraud-signals-raw`
- logging includes event ID and correlation ID

## 6. Persist raw signal metadata in PostgreSQL

Description:

Store received signal metadata for audit and replay visibility.

Acceptance criteria:

- JPA entity and repository are created
- signal metadata is persisted before or alongside publishing
- schema is documented

## 7. Create scoring-service Spring Boot app

Description:

Initialize scoring-service to consume fraud-related events and calculate fraud risk.

Acceptance criteria:

- Spring Boot app starts successfully
- Kafka consumer configuration exists
- health endpoint is available

## 8. Consume raw signal events in scoring-service

Description:

Wire scoring-service to consume raw signal events and log or persist them as the first processing step.

Acceptance criteria:

- Kafka consumer reads `fraud-signals-raw`
- consumer handles deserialization cleanly
- correlation ID is preserved in logs

## 9. Implement base fraud scoring logic

Description:

Create initial rule-based scoring logic for common events such as failed login bursts, unusual IPs, new devices, and high-value transfers.

Acceptance criteria:

- score calculation logic is isolated in service layer
- scoring rules are test-covered
- score result includes decision threshold output

## 10. Publish fraud score result event to Kafka

Description:

After scoring, publish a result event for downstream case management and auditing.

Acceptance criteria:

- score result is published to `fraud-score-generated`
- output contains score, decision, and explanation summary
- publish failures are logged clearly

## 11. Create case-management-service Spring Boot app

Description:

Initialize the service that converts suspicious scoring decisions into investigation cases.

Acceptance criteria:

- app starts successfully
- PostgreSQL integration exists
- base packages and configuration are in place

## 12. Consume fraud score events in case-management-service

Description:

Listen for high-risk scoring events and create cases when decisions require review.

Acceptance criteria:

- service consumes `fraud-score-generated`
- only review-worthy events create cases
- created cases are persisted

## 13. Implement fraud case lifecycle APIs

Description:

Expose APIs to fetch a case and update its status through the investigation lifecycle.

Acceptance criteria:

- `GET /cases/{id}` works
- `PATCH /cases/{id}/status` works
- status transitions are validated

## 14. Add global exception handling across services

Description:

Introduce `@RestControllerAdvice` and a common error response structure for all synchronous APIs.

Acceptance criteria:

- validation errors return clean responses
- domain exceptions map to proper HTTP status codes
- unhandled exceptions return safe error payloads

## 15. Add Redis-backed profile aggregation service

Description:

Create a service that maintains short-lived behavior windows such as failed login counts per user and device/IP changes.

Acceptance criteria:

- service consumes raw fraud signals
- Redis counters or time-window structures are updated
- enriched profile state can be retrieved or emitted

## 16. Enrich scoring with recent profile context

Description:

Update scoring-service to use aggregation outputs, not just raw signals.

Acceptance criteria:

- scoring includes recent contextual facts
- rules combine signal + profile state
- tests cover multi-signal scoring scenarios

## 17. Add audit-explanation-service

Description:

Create a service that stores a timeline explaining why a fraud decision or case was created.

Acceptance criteria:

- service consumes scoring and case events
- explanation records are persisted
- case history can be queried later

## 18. Add notification-service for case creation alerts

Description:

Create an async notification service that reacts to case creation or escalation events.

Acceptance criteria:

- case-created events trigger notifications
- notification attempts are logged
- failures do not block main case workflow

## 19. Introduce Spring Cloud Gateway

Description:

Add gateway as the single external entry point for APIs.

Acceptance criteria:

- gateway routes requests to ingestion and case APIs
- route configuration is documented
- correlation ID forwarding is preserved

## 20. Introduce Eureka service discovery

Description:

Set up a discovery server and register services dynamically.

Acceptance criteria:

- services register with Eureka
- gateway resolves services through discovery
- hardcoded internal URLs are removed where possible

## 21. Add distributed tracing and observability

Description:

Instrument services with Actuator and tracing so one fraud event can be followed across the platform.

Acceptance criteria:

- health endpoints exposed on all services
- traces are visible in local tracing backend
- logs include correlation IDs consistently

## 22. Add idempotent Kafka consumer handling

Description:

Ensure consumers do not double-process duplicate events.

Acceptance criteria:

- duplicate event handling strategy is implemented
- duplicate processing is test-covered
- design is documented in README or docs

## 23. Add retry and dead-letter strategy for Kafka consumers

Description:

Handle transient failures cleanly without losing events.

Acceptance criteria:

- retry strategy is configured
- poison messages move to DLQ
- failures are observable and diagnosable

## 24. Add outbox pattern for reliable event publishing

Description:

Prevent inconsistent state where DB commit succeeds but Kafka publish fails, or vice versa.

Acceptance criteria:

- outbox entity/table is implemented for at least one core flow
- background publisher or transactional strategy is documented
- failure recovery path is explained

## 25. Add architecture and event contract docs

Description:

Document services, topics, payload contracts, and development flow for contributors.

Acceptance criteria:

- architecture overview exists
- event payload shapes are documented
- local startup order is documented
