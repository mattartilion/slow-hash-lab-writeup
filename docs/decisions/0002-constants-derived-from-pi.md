# 0002: Compute the Blowfish tables from pi

Date: 2026-11-23

## Decision

`src/pi.rs` computes the 1,042 starting words of Blowfish (18 subkeys and four 256-entry S-boxes) from the hex digits of pi at first use, instead of pasting a 4 KB table of constants.

## Why

- It demonstrates what the constants are. Blowfish uses pi as a "nothing up my sleeve" number: a value nobody could have tuned to hide a weakness. Recomputing it proves the point better than a comment does.
- A pasted table can carry a one-digit copying error that is hard to see. A computed table is either all right or visibly wrong.
- The published test vectors check the result anyway. A single wrong digit would break every vector.

## How

Machin's formula, `pi = 16 atan(1/5) - 4 atan(1/239)`, with fixed-point numbers held as lists of 32-bit words. Only four operations are needed: divide by a small number, multiply by a small number, add and subtract. Two extra guard words absorb rounding.

## Cost

A one-off computation at first use, and 100 lines of arithmetic that a real library would not carry. A production implementation should paste the table, because it is faster and constant.

## Checked against

The first and last words of each table in OpenBSD `lib/libc/crypt/blowfish.c` (`0x243f6a88`, `0x8979fb1b`, `0xd1310ba6`, `0x3ac372e6`).
