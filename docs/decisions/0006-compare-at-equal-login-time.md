# 0006: Compare bcrypt and Argon2id at equal login time

Date: 2026-11-25, revised 2026-11-26 after independent review

## Decision

The headline chart and table compare bcrypt at cost 12 with an Argon2id setting tuned on the running machine to take the same time per hash. The result is reported as a finding about that machine, with the mechanism that makes it machine-dependent, and the report says which algorithm came out ahead on each run.

## Why compare at equal time

The first version compared bcrypt at cost 12 (about 175 ms per login) with Argon2id at OWASP's minimum (about 12 ms). bcrypt looked stronger. That was true and misleading: it compared a slow setting with a fast one, not one algorithm with another.

A defender chooses a time budget first ("a login may take about 150 ms") and an algorithm second. So the useful question is: for the same budget, which algorithm makes the attacker pay more?

## How

`calibrate_argon2id` in `src/benchmark.rs`:

1. Start at 64 MiB, 3 passes, 1 lane and measure the time per hash.
2. Scale the memory by (time wanted / time measured), rounded to a whole MiB, and measure again.
3. Stop when the time is within 5% of bcrypt's, or when a new attempt is no closer than the last (the machine's speed is moving under the measurement), or after 8 rounds.

Every measurement is the median of at least five timed batches, with the spread between the slowest and fastest batch recorded. The median shrugs off a few batches slowed by other programs; the mean did not.

## Why the result depends on the machine

In the attacker model (decision 0005), the GPU's Argon2id rate is its memory bandwidth divided by the bytes a guess moves, and that is proportional to the memory size M. bcrypt's GPU rate is a fixed published figure. So:

```
Argon2id cost per guess / bcrypt cost per guess = M / M0
```

where M0 is the memory size at which the two cost the attacker the same: about 84 MiB for 3 passes against bcrypt cost 12 (`attack::equal_cost_argon2id_mib`).

M is whatever the defender's processor can work through in bcrypt's time. That is a property of the defender's memory speed and of what else the machine is doing. So the comparison is really asking: can this machine fill more than 84 MiB in the time of one bcrypt hash?

## What was measured

Five consecutive runs on the quiet development machine (Ryzen 5 7600, DDR5):

| Run | Tuned memory | Ratio |
|---|---:|---:|
| 1 | 149 MiB | 1.78 |
| 2 | 128 MiB | 1.53 (flagged unsteady: times 7% apart) |
| 3 | 155 MiB | 1.85 |
| 4 | 157 MiB | 1.88 |
| 5 | 153 MiB | 1.83 |

Median 153 MiB, ratio 1.83. During the review, four heavy jobs ran on the same machine at once, and reviewers' runs tuned to 53, 68, 85 and 239 MiB. At 53 and 68 MiB bcrypt came out ahead.

## What changed after review, and why

The first version of this note claimed Argon2id cost the attacker "at least 1.9 times" more, as if that were a property of the algorithms. Three things were wrong with that:

- **It was one run.** There was no repeat and no check that the two login times actually matched. The first version tuned for a fixed three rounds and reported whatever came out.
- **The mechanism above was not stated.** A reader on a laptop could get the opposite result and find nothing in the docs to explain it.
- **"At least" rested on a model that was too kind to Argon2id** by about 12% (decision 0005).

## Choices inside it

- **Argon2id is tuned, not bcrypt.** bcrypt's one dial doubles the work per step. Argon2id's memory moves in 1 MiB steps.
- **Memory is the dial, not passes.** Memory is what makes Argon2id expensive for an attacker. Passes are fixed at 3, the RFC 9106 figure.
- **One lane.** bcrypt runs on one thread, so Argon2id is held to one as well.
- **Cost 12 is the reference.** A common current bcrypt setting, held in the constant `EQUAL_TIME_BCRYPT_COST`.

## What to say in an interview

"On my desktop Argon2id came out about 1.8 times more expensive for the attacker at the same login delay. But that number is my memory speed against the GPU's. The break-even in my model is about 84 MiB; my machine fills about 150 in bcrypt's time. On a slower machine it could go the other way. The real lesson is that Argon2id's advantage comes from memory, so you give it as much as the server can spare. And the attacker side for Argon2id is a model, not a benchmark."
