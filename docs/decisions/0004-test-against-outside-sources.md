# 0004: Every expected value comes from outside the lab

Date: 2026-11-23

## Decision

Every check that the cipher and bcrypt compute the right value uses an expected value from outside the lab: a published file or an independent implementation. The published files are parsed rather than retyped.

A second kind of test checks a property, not a value, and compares the lab with itself: bytes past the 72nd are ignored, two hashes of one password differ, a fresh hash verifies, and the pitfall demonstrations. Those are only meaningful because the first kind has already shown the values are right.

## Why

A test that checks code against its own earlier output only proves the code has not changed. For a cipher that is worthless: a wrong implementation is perfectly consistent with itself.

## The layers

1. **Constants.** Table boundary words against OpenBSD `blowfish.c`.
2. **Cipher.** Eric Young's Blowfish vectors: 34 ECB vectors and 24 key-length vectors (keys of 1 to 24 bytes). The original text file is stored in `tests/data/` and parsed.
3. **bcrypt, known answers.** 21 `$2b$` vectors from the pyca/bcrypt test suite (the maintained Python library).
4. **bcrypt, live comparison.** The Rust `bcrypt` crate given the same password, salt and cost. The grid covers the empty password, Unicode, an embedded zero byte, and lengths 71, 72, 73 and 200 around the 72-byte limit.
5. **Interoperability.** Each side verifies a hash made by the other.

Layers 3 and 4 use two different trusted sources, so one library's bug cannot hide the lab's.

## Order of work

The layers were built bottom-up, and the benchmark was not started until layers 1 to 5 passed. Tests and code for each layer were committed together, so the history cannot show which was written first.

## What is not tested

- Costs above 12 are not compared (cost 31 would take months). The loop is the same code at every cost.
- Timing behaviour. The comparison in `verify` visits every byte, but the lab makes no claim to be constant-time overall.
