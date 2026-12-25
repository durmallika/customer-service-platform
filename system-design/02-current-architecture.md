# 2. Current architecture (as implemented)

## Components

| Component | Responsibility | Implementation evidence |
|---|---|---|
| Batch entry point | Creates analyzer and starts processing | `SentimentAnalyzer.main()` |
| File reader | Loads all input text from a path | `Files.readAllBytes(Paths.get(filePath))` |
| Entry parser | Splits records and extracts fields using regular expressions | `parseEntry()` and pattern constants |
| Sentiment engine | Annotates comment text and selects the most frequent sentence sentiment | `StanfordCoreNLP`, `CoreDocument`, `CoreSentence` |
| Aggregator/report writer | Groups by sentiment and department and writes Markdown-like text | `writeResults()` |
| Sample launcher | Prints a greeting only | `App.main()` |

## Component diagram

```mermaid
flowchart TB
    MAIN[SentimentAnalyzer.main]
    READER[File read]
    PARSER[Feedback record parser]
    ENGINE[CoreNLP sentiment pipeline]
    AGG[Sentiment and department aggregation]
    WRITER[Report writer]
    INPUT[(store_feedback.txt)]
    OUTPUT[(sentiment_feedback_output.txt)]
    MAIN --> READER
    INPUT --> READER
    READER --> PARSER
    PARSER --> ENGINE
    ENGINE --> AGG
    AGG --> WRITER
    WRITER --> OUTPUT
```

## Notable code-level observations
- Input and output file names are hard-coded in `main()`.
- `Files.readAllBytes()` loads the complete input file into memory.
- Records are split using a look-ahead expression for `Feedback #`.
- The parser requires a positive ID and a non-null comment; other fields default to empty strings.
- The original sentiment line in each input record is ignored; the application recalculates sentiment.
- The sentiment selection is the most common sentence-level label. Ties are not explicitly resolved.
- The report writer calculates percentages using the total number of entries and each department's entry count.
- If there are zero valid entries, percentage calculation would divide by zero; the current code does not explicitly handle this case.
- Exceptions during file processing are caught in `main()` and printed to standard error.

## Dependencies
The Maven build declares Java 21, Stanford CoreNLP 4.5.5 plus its models classifier, Jackson Databind 2.16.1, JUnit Jupiter API 5.10.1, SLF4J 2.0.9, and Logback 1.4.14.

Jackson is declared as a dependency, but the inspected `SentimentAnalyzer` implementation does not currently use it.
