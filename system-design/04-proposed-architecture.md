# 4. Proposed architecture (future evolution)

This is a **recommended target design**, not a description of the uploaded implementation. 
It turns the batch processor into a small feedback-processing service while preserving the existing CoreNLP analysis capability.

## Goals
- Accept feedback through a documented API as well as batch import.
- Persist raw feedback and analysis results.
- Make processing resilient and observable.
- Support reporting and department-level trends.
- Keep the sentiment engine replaceable behind an interface.

## Target component diagram

```mermaid
flowchart LR
    CLIENT[Web client / Admin UI / Importer] --> API[Feedback REST API]
    API --> AUTH[Authentication and authorization]
    AUTH --> SVC[Feedback application service]
    SVC --> DB[(Relational database)]
    SVC --> Q[Work queue]
    Q --> WORKER[Analysis worker]
    WORKER --> NLP[Sentiment analysis adapter]
    NLP --> CORE[Stanford CoreNLP]
    WORKER --> DB
    API --> REPORT[Reporting endpoints]
    REPORT --> DB
    OBS[Logs, metrics, traces] --- API
    OBS --- WORKER
```

## Proposed request flow
1. Client submits feedback to the REST API.
2. API validates required fields and assigns a server-side identifier and creation timestamp.
3. Application service stores the feedback with status `PENDING`.
4. Service publishes a processing message (ideally using a transactional outbox to avoid a database/queue dual-write gap).
5. Worker consumes the message and calls the sentiment adapter.
6. Worker stores sentiment label, model/version metadata, and completion status.
7. Reporting endpoints query persisted results.

## Suggested deployment shape
Start with a **modular monolith**: one deployable Spring Boot application containing API, application, domain, persistence, and worker modules. 
Add a separate worker deployment only when processing volume or resource isolation justifies it. 
Avoid introducing microservices before there is a scaling or ownership need.

## Logical modules
- `feedback-api`: HTTP request/response and validation.
- `feedback-application`: use cases such as submit, analyze, retrieve, and report.
- `feedback-domain`: feedback entity, sentiment value, processing status, and business rules.
- `feedback-infrastructure`: database repositories, queue adapter, CoreNLP adapter, logging.
- `feedback-worker`: asynchronous analysis consumer (can initially run in the same deployment).

## Reliability controls
- Use a stable feedback ID and idempotency key for submissions.
- Make worker processing idempotent; repeated queue delivery must not create duplicate results.
- Retry transient failures with bounded exponential backoff.
- Route repeatedly failing messages to a dead-letter queue and provide a replay procedure.
- Use an outbox table if database persistence and message publication must be atomic.
- Apply request size limits and validate comment length before NLP processing.
