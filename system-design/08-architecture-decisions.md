# 8. Architecture decisions

## ADR-001: Preserve batch behavior as the baseline
**Status:** Accepted

The uploaded project is a file-based Java batch application. 
Documentation and future changes must not describe it as an existing REST service or database-backed platform.

## ADR-002: Prefer a modular monolith for the first service version
**Status:** Proposed

A Spring Boot modular monolith is a lower-complexity next step than immediately splitting into microservices.
It keeps domain boundaries explicit while allowing independent worker deployment later.

## ADR-003: Keep sentiment analysis behind an adapter
**Status:** Proposed

Wrap Stanford CoreNLP behind an interface such as `SentimentAnalyzer`. 
This isolates model initialization and allows later replacement, benchmarking, or testing with a stub implementation.

## ADR-004: Persist submitted feedback before asynchronous analysis
**Status:** Proposed

Persist feedback and a `PENDING` state before scheduling analysis. 
Use an outbox or another reliable publication pattern if database writes and queue publication must remain consistent.

## ADR-005: Track model provenance
**Status:** Proposed

Store analyzer name and version with each result so that reports can be interpreted and records can be re-analyzed deliberately after model changes.
