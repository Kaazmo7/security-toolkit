# Archive Evidence Mapper

Read-only local inventory for ZIP evidence and ZIP-based formats such as Office Open XML, JAR, and APK files.

It parses the ZIP central directory without extracting file contents, reports entry names, methods, sizes, CRC-32 values, and flags unsafe paths, duplicate names, encryption flags, and unusually high compression ratios.

## Validation

Tested against NCL Spring 2026's AppScan archive:

- parses all 32,180 central-directory entries
- generates a SHA-256 evidence hash and an archive inventory without extraction

Use it only on files you are authorized to analyze.
