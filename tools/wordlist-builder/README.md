# Wordlist Builder

Local-only, capped candidate generator for authorized password-recovery and NCL-style lab exercises.

Features:

- Type seeds or import multiple text, CSV, or list files. Priority seeds are ranked ahead of other generated terms.
- Case, leetspeak, and optional reversed variations; custom separators, numeric ranges, year ranges, and date tokens.
- Organization/event, person/alias, and Wi-Fi/device naming templates.
- Custom token patterns, optional keyboard-walk candidates, candidate ranking, expansion estimates, and length/character-policy filters.
- Download a terminal-ready `wordlist.txt`, plus optional Hashcat `rules.rule` and `masks.hcmask` files.
- Export and import generator settings as JSON. Seed-file contents are deliberately not included in the settings export.

All processing happens in the browser. Generation is capped at 50,000 entries to keep the tool responsive. Use it only with systems and data you are authorized to assess.
