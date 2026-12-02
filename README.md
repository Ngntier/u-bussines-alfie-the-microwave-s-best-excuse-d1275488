# The Microwave's Best Excuse

A one-line entry for make.fun's "The Microwave's Best Excuse" bounty.

The concept: the microwave speaks for itself, deadpan, defending its 3 a.m. beeping as the only feedback it ever receives for a job nobody thanks it for. Cold leftovers at midnight are the inciting incident; the punchline reframes the beep as a performance review.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/mw-out python3 -P -s main.py
```

This writes a single line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). Standard library only, deterministic — the same bytes on every run.
