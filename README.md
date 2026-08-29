# Wordlist Builder

Local-only, capped candidate generator for authorized password-recovery and NCL-style lab exercises.

Features:

- Type seeds or import multiple text, CSV, or list files.
- Case and leetspeak variations, custom separators, numeric ranges, year ranges, and date tokens.
- Organization/event, person/alias, and Wi-Fi/device naming templates.
- Custom token patterns, optional keyboard-walk candidates, candidate ranking, and an expansion estimate.
- Download a terminal-ready `wordlist.txt`, plus optional Hashcat `rules.rule` and `masks.hcmask` files.

All processing happens in the browser. Generation is capped at 50,000 entries to keep the tool responsive. Use it only with systems and data you are authorized to assess.
