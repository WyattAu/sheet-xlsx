# Pattern adoption

Declared per the pattern canon adoption format; every claim is verified against code in this repo.

| Pattern | Status | Evidence |
|---|---|---|
| T1 | adopted | src/reader.rs:6 (streaming parse; typed errors, no panics) |
| P70 | adopted | src/reader.rs:6 (unknown parts skipped, cached text fallback) + src/calc_chain.rs:4 (stored calc chain never trusted) |
