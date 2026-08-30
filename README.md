# Binary Evidence Inspector

Read-only, local browser triage for suspicious binaries and forensic artifacts.

It identifies common magic bytes, computes SHA-256 and Shannon entropy, extracts printable ASCII and UTF-16LE strings, and highlights URLs, IPv4 addresses, and email addresses. A JSON evidence report can be downloaded for case notes.

## Validation

Tested against NCL Spring 2026's Malware Sample artifact:

- correctly identifies the file as an ELF executable from its magic bytes
- produces a SHA-256 evidence hash and static string/indicator results without running the sample

Use it only on files you are authorized to analyze.
