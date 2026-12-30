# 1. System overview

## Purpose
The application processes retail-store customer feedback and produces sentiment classifications and summary output.

## Current capabilities
- Reads feedback entries from a local text file.
- Extracts feedback ID, customer, department, date, and comment.
- Uses Stanford CoreNLP sentiment analysis on each comment.
- Aggregates sentiment counts overall and by department.
- Writes a text report with summary statistics and detailed entries.

## Current execution model
A user starts the Java `SentimentAnalyzer` main method. 
The process reads a configured input path, analyzes entries in-process, and writes a report file. 
There is no always-on server process.

## System context

```mermaid
flowchart LR
    U[Operator] -->|starts Java main| APP[SentimentAnalyzer batch app]
    IN[(store_feedback.txt)] --> APP
    APP --> NLP[Stanford CoreNLP pipeline]
    NLP --> APP
    APP --> OUT[(sentiment_feedback_output.txt)]
    OUT --> U
```

## Scope boundaries
**In scope now:** file-based ingestion, parsing, sentiment classification, aggregation, report generation.

**Not present in the uploaded implementation:** customer-facing web/mobile UI, ticket/case management, live chat, CRM integration, 
REST API, persistent database, event streaming, user identity and access management, deployment manifests, monitoring/alerting.

## Key implementation entry points
- `com.retailstore.App`: prints `Hello, world!`; it is not the processing entry point.
- `com.retailstore.feedback.SentimentAnalyzer`: contains the batch processing flow and its `main` method.
