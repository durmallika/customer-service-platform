# 3. Current data flow

## Processing sequence

```mermaid
sequenceDiagram
    actor Operator
    participant Main as SentimentAnalyzer.main
    participant FS as Local filesystem
    participant Parser as Entry parser
    participant NLP as Stanford CoreNLP
    participant Report as Report writer

    Operator->>Main: Run Java main()
    Main->>FS: Read store_feedback.txt
    FS-->>Main: Complete file contents
    Main->>Parser: Split and parse records
    loop Each valid feedback entry
        Parser-->>Main: Parsed fields and comment
        Main->>NLP: Analyze comment
        NLP-->>Main: Sentence sentiment labels
        Main->>Main: Select most frequent label
    end
    Main->>Report: Write entries and aggregates
    Report->>FS: Write sentiment_feedback_output.txt
    FS-->>Operator: Report available
```

## Input record shape
The parser expects text records with labels equivalent to:
- `Feedback #<number>`
- `Customer: <text>`
- `Department: <text>`
- `Date: <text>`
- `Comment: <text>`

A record must have an ID greater than zero and a comment. The parser does not rely on the input sentiment label.

## Output
The report contains:
1. Total feedback count.
2. Overall sentiment distribution.
3. Department-level sentiment distribution.
4. Detailed records with the calculated sentiment.

## Operational characteristics
- Synchronous, single-process execution.
- No queue or asynchronous processing.
- No retry or dead-letter handling.
- No database transaction or durable job state.
- The output is written directly to the configured output file.
