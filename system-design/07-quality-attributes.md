# 7. Quality attributes, security, and operations

## Current limitations
The current batch implementation is simple and local. It has no API security boundary, persistent job tracking, health endpoint, metrics, distributed tracing, or deployment configuration in the uploaded files.

## Proposed quality goals

| Area | Recommendation |
|---|---|
| Availability | Health/readiness checks; restart policy; database backups |
| Scalability | Stateless API instances; independently scalable analysis workers |
| Performance | Bound comment size; measure CoreNLP throughput and memory; batch carefully |
| Reliability | Idempotent worker; bounded retries; dead-letter queue; recoverable job status |
| Maintainability | Separate domain logic from CoreNLP and file/database adapters |
| Observability | Structured logs, request/job correlation IDs, queue depth, processing latency, error rate |
| Security | Authentication, role-based authorization, TLS, secret management, least-privilege database account |
| Privacy | Minimize customer data, redact logs, retention/deletion policy, access auditing |

## Security checklist for a service deployment
- Require authentication for administrative and reporting endpoints.
- Authorize access by role and, if applicable, business unit.
- Validate and normalize input; enforce payload and comment size limits.
- Use TLS for client/API and service/database connections.
- Store secrets outside source control.
- Do not write raw customer comments or personal identifiers to routine logs.
- Apply retention and deletion policies to feedback and derived analysis.
- Protect report exports and audit administrative access.

## Monitoring signals
- Feedback accepted per minute.
- Pending queue depth and oldest pending item age.
- Analysis duration (p50/p95/p99).
- Sentiment processing failures and retry counts.
- API latency and 4xx/5xx rates.
- Worker memory/CPU, especially due to CoreNLP model loading.
