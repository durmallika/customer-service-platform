# Customer Service Platform — System Design

This folder documents the uploaded `customer-service-platform` Java project.

## Start here
1. [System overview](01-system-overview.md)
2. [Current architecture (as implemented)](02-current-architecture.md)
3. [Current data flow](03-current-data-flow.md)
4. [Proposed evolution](04-proposed-architecture.md)
5. [Data model](05-data-model.md)
6. [API proposal](06-api-proposal.md)
7. [Quality attributes and operations](07-quality-attributes.md)
8. [Architecture decisions](08-architecture-decisions.md)

## Important scope note
The uploaded code is currently a **Java/Maven command-line batch application**. It reads feedback from `store_feedback.txt`, parses records, analyzes comments with Stanford CoreNLP, and writes a report to `sentiment_feedback_output.txt`. It does not currently contain a web server, REST endpoints, database, message broker, authentication, or a UI.

This documentation separates:
- **As-is**: behavior and components found in the uploaded source.
- **Proposed**: a future service-oriented design that could evolve this project. Proposed components are recommendations, not existing functionality.

## Technology found in the project
- Java 21 and Maven
- Stanford CoreNLP 4.5.5 (including models dependency)
- Jackson Databind 2.16.1
- SLF4J 2.0.9 and Logback 1.4.14
- JUnit Jupiter API 5.10.1

## How to use
Keep this folder at the repository root. Update the as-is documents when implementation changes, and move proposed items into the as-is section only after they are implemented and tested.
