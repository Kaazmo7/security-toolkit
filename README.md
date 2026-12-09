# Security Toolkit

52 small, client-side security, forensics, and CTF tools in one repo. Each tool is a single `index.html` that runs entirely in the browser, with no server and no uploads.

Live: https://kaazmo7.github.io/security-toolkit/ (goes live once the repo is public and GitHub Pages is enabled)

These tools used to live in one repo each. They were combined here with their git history kept, under `tools/<name>/`.

## Tools

### Encoding, crypto & passwords

- [cipher-toolkit](https://kaazmo7.github.io/security-toolkit/tools/cipher-toolkit/): Caesar, Vigenère, Base64, hex, binary, and Morse, plus a one-click Caesar brute force for CTFs.
- [crypto-pipeline](https://kaazmo7.github.io/security-toolkit/tools/crypto-pipeline/): Browser-only transformation pipeline for common CTF/NCL encodings and byte transforms.
- [hashkit](https://kaazmo7.github.io/security-toolkit/tools/hashkit/): Live MD5/SHA-1/SHA-256/SHA-384/SHA-512 digests plus Base64/hex/URL encode and decode.
- [hash-format-advisor](https://kaazmo7.github.io/security-toolkit/tools/hash-format-advisor/): Identifies common hash and token formats and gives Hashcat mode guidance.
- [jwt-inspector](https://kaazmo7.github.io/security-toolkit/tools/jwt-inspector/): Decodes a JWT's header, claims, and expiry in the browser. It does not verify signatures.
- [passphrase-lab](https://kaazmo7.github.io/security-toolkit/tools/passphrase-lab/): Estimates password entropy and crack time, or generates a diceware-style passphrase with the Web Crypto RNG.
- [wordlist-builder](https://kaazmo7.github.io/security-toolkit/tools/wordlist-builder/): Capped candidate wordlist generator for authorized password-recovery and NCL-style lab exercises.

### Network & packet analysis

- [cidr-calc](https://kaazmo7.github.io/security-toolkit/tools/cidr-calc/): IPv4 subnet and CIDR calculator: network, broadcast, netmask, and host range.
- [pkt-decoder](https://kaazmo7.github.io/security-toolkit/tools/pkt-decoder/): Decodes Ethernet, IPv4, TCP/UDP/ICMP headers from raw packet hex, field by field, with checksum validation.
- [dns-hexdump-lab](https://kaazmo7.github.io/security-toolkit/tools/dns-hexdump-lab/): Decodes raw and 16-bit word-swapped DNS hexdumps: Ethernet, IPv4, UDP, DNS compression pointers, and common records.
- [dns-tunneling-heuristic](https://kaazmo7.github.io/security-toolkit/tools/dns-tunneling-heuristic/): Sorts pasted domain names by length to help review for high-entropy labels.
- [pcap-triage](https://kaazmo7.github.io/security-toolkit/tools/pcap-triage/): PCAP flow summarizer and payload exporter for authorized forensic or NCL challenge evidence.
- [pcap-conversation-summarizer](https://kaazmo7.github.io/security-toolkit/tools/pcap-conversation-summarizer/): Conversation summary for CSV exported from tshark/Wireshark.
- [pcap-transfer-finder](https://kaazmo7.github.io/security-toolkit/tools/pcap-transfer-finder/): Filters tshark CSV/text exports for file-transfer indicators such as GET, POST, FTP, SMB, and .exe/.zip/.pdf.
- [network-investigation-workbench](https://kaazmo7.github.io/security-toolkit/tools/network-investigation-workbench/): Read-only classic-PCAP triage that maps IPv4 conversations and DNS query names.
- [scan-report-reader](https://kaazmo7.github.io/security-toolkit/tools/scan-report-reader/): Imports Nmap XML and summarizes open services from authorized lab scan results.

### Logs & timelines

- [log-triage](https://kaazmo7.github.io/security-toolkit/tools/log-triage/): Access and auth log triage with brute-force detection, SQLi/XSS/path-traversal flags, and top-IP summaries.
- [common-log-analyzer](https://kaazmo7.github.io/security-toolkit/tools/common-log-analyzer/): Parser for Apache/Nginx common-format access logs.
- [linux-auth-timeline](https://kaazmo7.github.io/security-toolkit/tools/linux-auth-timeline/): Parser for SSH accepted/failed authentication evidence.
- [universal-log-viewer](https://kaazmo7.github.io/security-toolkit/tools/universal-log-viewer/): Viewer for JSONL, Windows Event XML fragments, and generic line logs.
- [incident-timeline-merger](https://kaazmo7.github.io/security-toolkit/tools/incident-timeline-merger/): Merges JSONL events with timestamp fields into one sorted UTC timeline.
- [timestamp-evidence-normalizer](https://kaazmo7.github.io/security-toolkit/tools/timestamp-evidence-normalizer/): Normalizes Unix, Windows FILETIME, and ISO timestamps to sorted UTC events and exports a CSV timeline.
- [event-gap-finder](https://kaazmo7.github.io/security-toolkit/tools/event-gap-finder/): Finds meaningful timeline gaps in JSON Lines event logs.
- [case-correlation-workbench](https://kaazmo7.github.io/security-toolkit/tools/case-correlation-workbench/): Correlates JSONL and CSV evidence across sources by time and entity within a time window.

### Windows artifacts

- [registry-radar](https://kaazmo7.github.io/security-toolkit/tools/registry-radar/): Triage viewer for XML exports of Windows registry hives: reconstructs paths and highlights suspicious or Base64-looking values.
- [windows-artifact-timeline](https://kaazmo7.github.io/security-toolkit/tools/windows-artifact-timeline/): Merges exported Windows forensic artifacts into one timeline.
- [windows-event-id-navigator](https://kaazmo7.github.io/security-toolkit/tools/windows-event-id-navigator/): Looks up and groups Windows Event IDs (such as 4624, 4625, 4688) from exported logs, with pivot notes.
- [lnk-jumplist-inspector](https://kaazmo7.github.io/security-toolkit/tools/lnk-jumplist-inspector/): Summarizes target, arguments, and created time from LNK/Jump List parser JSON output.
- [mft-timestamp-comparator](https://kaazmo7.github.io/security-toolkit/tools/mft-timestamp-comparator/): Compares $SI and $FN timestamps in MFT CSV exports and lists the rows that differ.
- [browser-history-investigator](https://kaazmo7.github.io/security-toolkit/tools/browser-history-investigator/): Analyzer for JSON browser-history exports.

### Files, images & evidence

- [magic-bytes](https://kaazmo7.github.io/security-toolkit/tools/magic-bytes/): File signature ID and embedded-file scanner, with a hex/ASCII dump.
- [file-type-mismatch-finder](https://kaazmo7.github.io/security-toolkit/tools/file-type-mismatch-finder/): Batch check of file extensions against their magic bytes.
- [artifact-carver](https://kaazmo7.github.io/security-toolkit/tools/artifact-carver/): Embedded-file scanner and carver that identifies common signatures and downloads data from each found offset.
- [binary-evidence-inspector](https://kaazmo7.github.io/security-toolkit/tools/binary-evidence-inspector/): Read-only triage for suspicious binaries and forensic artifacts.
- [archive-evidence-mapper](https://kaazmo7.github.io/security-toolkit/tools/archive-evidence-mapper/): Read-only inventory for ZIP evidence and ZIP-based formats such as Office Open XML, JAR, and APK.
- [metadata-explorer](https://kaazmo7.github.io/security-toolkit/tools/metadata-explorer/): Metadata and embedded-string explorer.
- [exif-scope](https://kaazmo7.github.io/security-toolkit/tools/exif-scope/): Decodes JPEG EXIF camera info and GPS coordinates, and makes a metadata-stripped copy.
- [exif-gps-mapper](https://kaazmo7.github.io/security-toolkit/tools/exif-gps-mapper/): Checks JPEG evidence for EXIF/GPS presence.
- [evidence-hash-ledger](https://kaazmo7.github.io/security-toolkit/tools/evidence-hash-ledger/): Creates SHA-256 and SHA-1 evidence manifests and verifies a later file selection against a saved manifest.
- [csv-evidence-filter](https://kaazmo7.github.io/security-toolkit/tools/csv-evidence-filter/): CSV profiling and case-insensitive evidence filtering.
- [credential-artifact-scrubber](https://kaazmo7.github.io/security-toolkit/tools/credential-artifact-scrubber/): Detects and redacts common config/log secret patterns.
- [document-deobfuscator](https://kaazmo7.github.io/security-toolkit/tools/document-deobfuscator/): Static document string and indicator inspector. It never executes document content.
- [artifact-unwrapper](https://kaazmo7.github.io/security-toolkit/tools/artifact-unwrapper/): Base64/hex decoder that identifies the recovered artifact type and lets you download it.

### Detection rules & threat hunting

- [yara-string-builder](https://kaazmo7.github.io/security-toolkit/tools/yara-string-builder/): Builds a YARA rule (ascii, wide, nocase strings; any of them) from a list of selected strings.
- [sigma-rule-explainer](https://kaazmo7.github.io/security-toolkit/tools/sigma-rule-explainer/): Pulls the log source, detection fields, and status out of pasted Sigma YAML.
- [threat-hunt-query-builder](https://kaazmo7.github.io/security-toolkit/tools/threat-hunt-query-builder/): Turns an IOC (IP, domain, hash, or process) into Splunk, KQL, and Elastic search queries.
- [ioc-extractor](https://kaazmo7.github.io/security-toolkit/tools/ioc-extractor/): Regex-based extraction of common indicators from reports, logs, and static strings.
- [powershell-deobfuscation-notebook](https://kaazmo7.github.io/security-toolkit/tools/powershell-deobfuscation-notebook/): Read-only decoding aid for PowerShell: rejoins split strings and decodes -EncodedCommand payloads.
- [source-scout](https://kaazmo7.github.io/security-toolkit/tools/source-scout/): Multi-file source-code triage viewer that flags patterns such as SQL built by concatenation and embedded secrets.

### Web, email & OSINT

- [header-audit](https://kaazmo7.github.io/security-toolkit/tools/header-audit/): Grades HTTP security headers (CSP, HSTS, X-Frame-Options, and more) and audits Set-Cookie flags.
- [email-header-analyzer](https://kaazmo7.github.io/security-toolkit/tools/email-header-analyzer/): RFC 5322 header triage for phishing and email-forensics evidence.
- [osint-evidence-board](https://kaazmo7.github.io/security-toolkit/tools/osint-evidence-board/): Evidence notebook with JSON export and import.

## Run locally

No install and no build step. Clone the repo and open `index.html` in a browser, or open any `tools/<name>/index.html` directly.

```bash
git clone https://github.com/Kaazmo7/security-toolkit.git
cd security-toolkit
xdg-open index.html   # macOS: open index.html, Windows: start index.html
```

Or serve it with any static server, for example `python3 -m http.server`.

## Layout

```
index.html        Landing page that lists every tool by category
tools/<name>/     One folder per tool, named after its original repo
```

## Deploy

GitHub Pages is deployed by `.github/workflows/pages.yml` on every push to `main`. The whole repo root is published as-is.

## License

MIT. See [LICENSE](LICENSE).
