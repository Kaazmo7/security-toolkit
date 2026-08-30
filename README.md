# Timestamp Evidence Normalizer

Local JSONL timeline builder for forensic event data. It normalizes Unix seconds, milliseconds, microseconds, Windows FILETIME, and ISO-formatted timestamps to sorted UTC events, then exports a CSV timeline.

## Validation

Tested against NCL Spring 2026's Survival Bias secure door logs. It normalized every timestamp and generated a chronological UTC timeline without modifying the evidence file.

Use it only with data you are authorized to analyze.
