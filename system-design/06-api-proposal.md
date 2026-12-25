# 6. Proposed API contract

No HTTP API exists in the uploaded project. The endpoints below are a future design proposal.

## Submit feedback
`POST /api/v1/feedback`

Request:
```json
{
  "customerReference": "optional-customer-reference",
  "department": "Electronics",
  "feedbackDate": "2026-12-25",
  "comment": "The support representative resolved my issue."
}
```

Response (`202 Accepted`):
```json
{
  "feedbackId": "a7f1c9c4-2b7a-4db6-8c75-9d8a6b2d10f1",
  "status": "PENDING"
}
```

## Retrieve feedback
`GET /api/v1/feedback/{feedbackId}`

Return the submitted fields, processing status, and sentiment result when available.

## List feedback
`GET /api/v1/feedback?department=Electronics&status=COMPLETED&page=0&size=20`

Use pagination and allowlisted sort fields.

## Department summary
`GET /api/v1/reports/sentiment/by-department?from=2026-01-01&to=2026-12-31`

Return counts and percentages grouped by department and sentiment.

## API behavior
- Validate non-empty comments and a documented maximum length.
- Return `400` for invalid input, `404` for unknown IDs, and `429` when rate limits are exceeded.
- Use `202` for accepted asynchronous analysis; do not imply analysis is complete until the worker finishes.
- Add an idempotency key for safe client retries.
- Version the API under `/api/v1`.
