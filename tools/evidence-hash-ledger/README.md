# Evidence Hash Ledger

Local browser tool for creating SHA-256 and SHA-1 evidence manifests and verifying a later file selection against a saved manifest.

Each ledger includes filenames, sizes, both hashes, creation time, and per-file verification status. Files remain on the local machine.

## Validation

Tested against the ten PCAP evidence files in NCL Spring 2026's What is on the LAN challenge. The tool produced ten unique SHA-256/SHA-1 ledger entries, then verified all ten as matches using the generated ledger.

Use it only for files you are authorized to handle.
