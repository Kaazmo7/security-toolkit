# Event Gap Finder

Local browser tool for finding meaningful timeline gaps in JSON Lines event logs.

It accepts ordinary JSONL files and gzip/tar-gzip archives containing a JSONL member, automatically discovers usable fields, groups by a selected entity field, and exports detected gaps to CSV.

## Validation

Tested against NCL Spring 2026's Survival Bias AP-log archive:

- employee_mac grouping and timestamp timing report 82 unique devices.
- A 1,000-second threshold surfaces the two expected long disconnects:
  - 56:13:4c:34:fb:72
  - ea:71:21:90:fe:eb

Use it only with data you are authorized to analyze.
