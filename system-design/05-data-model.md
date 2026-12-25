# 5. Data model

## Current in-memory model
The existing `FeedbackEntry` inner class has these fields:

| Field | Type | Notes |
|---|---|---|
| `id` | `int` | Parsed from `Feedback #...` |
| `customer` | `String` | Defaults to empty string |
| `department` | `String` | Defaults to empty string |
| `date` | `String` | Defaults to empty string |
| `comment` | `String` | Required by parser |
| `sentiment` | `String` | Set after NLP analysis |

The current application does not persist these records in a database.

## Proposed relational model

```mermaid
erDiagram
    FEEDBACK ||--o| SENTIMENT_RESULT : has
    FEEDBACK {
        UUID id PK
        string source_reference
        string customer_reference
        string department
        date feedback_date
        text comment
        datetime created_at
        string processing_status
    }
    SENTIMENT_RESULT {
        UUID id PK
        UUID feedback_id FK
        string label
        string analyzer_name
        string analyzer_version
        datetime analyzed_at
        text error_message
    }
```

## Proposed constraints and indexes
- `feedback.id` is the primary key.
- `sentiment_result.feedback_id` is unique if only the latest analysis is retained.
- Index `feedback.feedback_date` for time-range reporting.
- Index `feedback.department` for department summaries.
- Index `feedback.processing_status` for worker polling and operations.
- Consider storing analysis history separately if re-analysis across model versions is required.

## Data handling
Customer names and free-text comments may contain personal information. Restrict access, avoid logging full comments, define retention rules, and use encryption in transit and at rest in a production deployment.
