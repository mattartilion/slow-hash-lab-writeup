# Benchmark results

Machine: windows x86_64, 12 logical cores. Every measurement uses one thread.

## Measured on this machine (defender) against one GPU (attacker)

The first three columns are measured here. Each time is the median of the timed batches; spread is (slowest batch - fastest) / median, and a large spread means other programs disturbed the run. The GPU column is an estimate (published benchmarks for SHA-256 and bcrypt, a memory-bandwidth model for Argon2id). GPU advantage is GPU guesses divided by this machine's hashes.

| Algorithm | Hashes per second | Time per hash | Spread | GPU guesses per second | GPU advantage |
|---|---:|---:|---:|---:|---:|
| Salted SHA-256 | 21.8 million | 45.9 ns | 45% | 22.0 billion | 1008x |
| bcrypt cost 5 (this lab) | 784 | 1.27 ms | 91% | 184 thousand | 235x |
| bcrypt cost 8 (this lab) | 98.5 | 10.2 ms | 15% | 23.0 thousand | 234x |
| bcrypt cost 10 (this lab) | 24.4 | 40.9 ms | 7% | 5.75 thousand | 235x |
| bcrypt cost 12 (this lab) | 6.13 | 163 ms | 1% | 1.44 thousand | 235x |
| bcrypt cost 14 (this lab) | 1.53 | 654 ms | 1% | 359 | 235x |
| bcrypt cost 5 (library) | 728 | 1.37 ms | 77% | 184 thousand | 253x |
| bcrypt cost 8 (library) | 91.4 | 10.9 ms | 17% | 23.0 thousand | 252x |
| bcrypt cost 10 (library) | 22.9 | 43.7 ms | 18% | 5.75 thousand | 251x |
| bcrypt cost 12 (library) | 5.71 | 175 ms | 1% | 1.44 thousand | 252x |
| bcrypt cost 14 (library) | 1.42 | 705 ms | 2% | 359 | 253x |
| Argon2id 19 MiB, 2 passes, 1 lane | 80.0 | 12.5 ms | 41% | 10.1 thousand | 126x |
| Argon2id 64 MiB, 3 passes, 4 lanes | 13.8 | 72.7 ms | 14% | 1.88 thousand | 136x |
| Argon2id 153 MiB, 3 passes, 1 lane | 5.53 | 181 ms | 11% | 785 | 142x |

## Equal login time

Argon2id's memory was tuned on this machine until one hash took as long as one bcrypt hash. Both now cost the defender the same, so the last column compares what the attacker pays. The Argon2id GPU figure is a model that leans toward the attacker.

| Setting | Time per login (measured) | GPU guesses per second (estimate) | Attacker cost per million guesses |
|---|---:|---:|---:|
| bcrypt cost 12 (library) | 175 ms | 1.44 thousand | $0.066 |
| Argon2id 153 MiB, 3 passes, 1 lane | 181 ms | 785 | $0.120 |

**On this run, Argon2id cost the attacker 1.83 times what bcrypt did per guess.** The two login times were 3% apart.

Why the machine matters: in this model the two cost the attacker the same when Argon2id uses about 84 MiB. Tuned above that, Argon2id is ahead; below it, bcrypt is. This machine filled 153 MiB in bcrypt's time, so the ratio is 153 / 84. A machine with slower memory, or a busy one, tunes to less memory and gets a smaller ratio.

## Estimated cost to crack one password (attacker)

ESTIMATES. One rented NVIDIA RTX 4090 at $0.34 per hour; time is for a single GPU.

| Password | Algorithm | GPU guesses per second | Expected time | Expected cost |
|---|---|---:|---:|---:|
| In a top-10,000 list | Salted SHA-256 | 22.0 billion | under a millisecond | under 1 cent |
| In a top-10,000 list | bcrypt cost 10 (library) | 5.75 thousand | 870 milliseconds | under 1 cent |
| In a top-10,000 list | bcrypt cost 12 (library) | 1.44 thousand | 3.48 seconds | under 1 cent |
| In a top-10,000 list | Argon2id 153 MiB, 3 passes, 1 lane | 785 | 6.37 seconds | under 1 cent |
| In a top-10,000 list | Argon2id 19 MiB, 2 passes, 1 lane | 10.1 thousand | 494 milliseconds | under 1 cent |
| In a top-10,000 list | Argon2id 64 MiB, 3 passes, 4 lanes | 1.88 thousand | 2.66 seconds | under 1 cent |
| 8 random lowercase letters | Salted SHA-256 | 22.0 billion | 4.75 seconds | under 1 cent |
| 8 random lowercase letters | bcrypt cost 10 (library) | 5.75 thousand | 210 days | $1.72 thousand |
| 8 random lowercase letters | bcrypt cost 12 (library) | 1.44 thousand | 2.30 years | $6.86 thousand |
| 8 random lowercase letters | Argon2id 153 MiB, 3 passes, 1 lane | 785 | 4.21 years | $12.6 thousand |
| 8 random lowercase letters | Argon2id 19 MiB, 2 passes, 1 lane | 10.1 thousand | 119 days | $975 |
| 8 random lowercase letters | Argon2id 64 MiB, 3 passes, 4 lanes | 1.88 thousand | 1.76 years | $5.25 thousand |
| 8 random printable characters | Salted SHA-256 | 22.0 billion | 1.75 days | $14.27 |
| 8 random printable characters | bcrypt cost 10 (library) | 5.75 thousand | 18.3 thousand years | $54.5 million |
| 8 random printable characters | bcrypt cost 12 (library) | 1.44 thousand | 73.1 thousand years | $218 million |
| 8 random printable characters | Argon2id 153 MiB, 3 passes, 1 lane | 785 | 134 thousand years | $399 million |
| 8 random printable characters | Argon2id 19 MiB, 2 passes, 1 lane | 10.1 thousand | 10.4 thousand years | $31.0 million |
| 8 random printable characters | Argon2id 64 MiB, 3 passes, 4 lanes | 1.88 thousand | 56.0 thousand years | $167 million |
| 5 random Diceware words | Salted SHA-256 | 22.0 billion | 20.5 years | $61.1 thousand |
| 5 random Diceware words | bcrypt cost 10 (library) | 5.75 thousand | 78.3 million years | $233 billion |
| 5 random Diceware words | bcrypt cost 12 (library) | 1.44 thousand | 313 million years | $934 billion |
| 5 random Diceware words | Argon2id 153 MiB, 3 passes, 1 lane | 785 | 574 million years | $1.71 trillion |
| 5 random Diceware words | Argon2id 19 MiB, 2 passes, 1 lane | 10.1 thousand | 44.5 million years | $133 billion |
| 5 random Diceware words | Argon2id 64 MiB, 3 passes, 4 lanes | 1.88 thousand | 240 million years | $715 billion |
