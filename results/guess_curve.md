# Guessing curve from breach counts

Source: Have I Been Pwned, Pwned Passwords range service (https://haveibeenpwned.com/Passwords). Only counts were kept; no password or hash is stored here.

- Passwords from a public common-password list, looked up exactly: 3000 (3000 found)
- Ranges fetched: 2995 of 1.05 million (0.29% of all passwords sampled)
- Other hashes in those ranges: 5.91 million
- Estimated distinct passwords in the service: 2.07 billion
- Estimated appearances in breaches ("accounts" below): 57.9 billion

Ranges in brackets are 95% intervals from redrawing the sample 200 times. They cover sampling error only, not the limits listed at the end.

## How far a short list of guesses goes

The attacker tries the most common passwords first, against every account.

| Passwords tried per account | Share of accounts cracked | 95% interval |
|---:|---:|---:|
| 1.00 | 0.4% | 0.4% to 0.4% |
| 10.0 | 1.0% | 1.0% to 1.0% |
| 100 | 1.6% | 1.5% to 1.6% |
| 1.00 thousand | 3.5% | 2.5% to 4.3% |
| 10.0 thousand | 6.4% | 4.8% to 8.3% |
| 1.00 million | 25.7% | 23.9% to 27.4% |
| 1.00 billion | 97.2% | 97.1% to 97.2% |

## What it costs to crack a share of one million accounts

ESTIMATES. Rented GPU time, at the rates in `src/attack.rs`. Each cell is the estimate, then its 95% interval.

| Share cracked | Salted SHA-256 | bcrypt cost 12 (library) | Argon2id 148 MiB, 3 passes, 1 lane |
|---:|---:|---:|---:|
| 1% | under 1 cent | $0.65 ($0.59 to $0.72) | $1.16 ($1.04 to $1.27) |
| 10% | under 1 cent | $2.76 thousand ($1.33 thousand to $5.14 thousand) | $4.89 thousand ($2.36 thousand to $9.10 thousand) |
| 25% | under 1 cent | $48.6 thousand ($38.1 thousand to $61.1 thousand) | $86.1 thousand ($67.4 thousand to $108 thousand) |
| 50% | $0.03 | $476 thousand ($420 thousand to $533 thousand) | $842 thousand ($744 thousand to $943 thousand) |
| 75% | $0.15 ($0.15 to $0.16) | $2.36 million ($2.22 million to $2.50 million) | $4.17 million ($3.93 million to $4.43 million) |

Limits: the counts are appearances in breach data, not the users of one site. Every account in this data used a password that has been breached somewhere, so the curve says nothing about passwords that never have been. The attacker is assumed to know the exact order of popularity, which is the best case for them. The Argon2id price comes from a model, not a measured GPU.
