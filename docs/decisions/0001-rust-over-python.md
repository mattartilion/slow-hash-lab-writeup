# 0001: Rust, not Python

Date: 2026-11-23

## Decision

Write the lab in Rust.

## Why

The experiment compares algorithms by speed. In Python, a hand-written bcrypt would run hundreds to thousands of times slower than the C library it is compared with, so the chart would mostly show the language. The attacker always uses the fastest implementation, so slowness that comes from the language buys no security and would confuse the result.

In Rust the lab's bcrypt measures within 10% of the library (slightly faster, most likely because the library also wipes its buffers). The comparison between algorithms is then honest.

## Cost

- Rust is harder to read aloud than Python for someone who does not write it daily.
- Charts take more code than in Python (`plotters` instead of matplotlib).

## Alternatives

- Python: more readable, but the speed gap would need explaining away.
- Go: a fair middle choice. Rust was picked for the stricter compiler and because integer overflow rules are explicit, which matters for a cipher (`wrapping_add`).
