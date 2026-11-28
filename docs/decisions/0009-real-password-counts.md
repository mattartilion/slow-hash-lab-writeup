# 0009: Price the attack against real password counts

Date: 2026-11-25

## Decision

A second attacker estimate replaces "passwords chosen at random" with counts from breach data. It asks: for a given spend, what share of a stolen database falls? The counts come from the Pwned Passwords range service of Have I Been Pwned. Only counts are kept and published.

## Why

The first estimate (decision 0005) prices four classes of random password. It shows the size of the gap between algorithms, but people do not choose at random. A few passwords are used by millions. The useful number for a defender is how much of the user base an attacker gets cheaply, and that needs a real distribution.

## The source and what is allowed

Terms of use read on 2026-11-25: Pwned Passwords, "including the range API and downloadable hash sets", "may be used for any lawful purpose", and attribution "isn't required for Pwned Passwords". The lab attributes it anyway.

The service takes the first five hex characters of a SHA-1 hash and returns every hash with that prefix and its count. One measured response held 1,977 hashes in 78 KB (40 KB compressed).

## The method: exact head, sampled tail

Downloading everything would be about a million requests. The lab makes 3,000 and gets both halves of the answer from the same responses.

1. **Head, exact.** The first 3,000 lines of a public common-password list are hashed and looked up. Each returns its exact count. These carry too much weight to estimate: one response alone held a password seen 52 million times.
2. **Tail, sampled.** Each response also holds about two thousand other hashes. SHA-1 scatters passwords evenly across prefixes, so a hash lands in a fetched range by chance alone, whatever its count. The other hashes are therefore a fair random sample of every unlisted password. Each one stands for (all ranges / ranges fetched) passwords.

This is a stratified estimate: count the big items one by one, sample the many small ones. Without the exact head the total would swing by billions depending on whether one very common password happened to fall in the sample. A 20-password trial run showed exactly that.

## How uncertain it is

The list is not the true top 3,000 by breach count. An independent review measured this from the checkpoint: the listed passwords hold under 3% of all accounts, and some unlisted passwords are far more common than the least common listed one. One sampled password seen 1.9 million times stands for about 350 passwords, so it alone moves the curve by about 1% of all accounts.

That does not bias the estimate, but it makes parts of it noisy. So every figure that rests on the sample is published with a 95% interval, found by bootstrap (`src/guessing/bootstrap.rs`): draw the same number of ranges again at random with repeats, rebuild the curve, 200 times, and take the middle 95% of each figure. The exact head counts are not redrawn, because they were looked up, not sampled.

The pattern in the intervals: the totals and the two ends of the curve (the first 1%, and 50% upward) are tight, and the stretch from about 100 to 100,000 guesses is wide, where a few dozen sampled passwords carry the weight. A list ranked by real breach counts, or more ranges, would narrow it.

The intervals cover sampling error only. They say nothing about the limits listed at the end.

## From counts to money

The hashes are salted, so one guess tests one account. The attacker tries the most common password against every account, then the second, and stops at an account once it falls.

```
share cracked after G guesses = accounts using the top G passwords / all accounts
guesses spent per account     = sum over g = 1..G of (share still uncracked before guess g)
cost per million accounts     = guesses per account * price per million guesses
```

The price per guess is the same GPU model as decision 0005, with Argon2id tuned to bcrypt's login time as in decision 0006.

## What is kept

- `data/` (ignored by Git): the downloaded password list and a checkpoint file.
- The checkpoint holds, per range, the list position and count of listed passwords, and a histogram of the other counts. No password and no hash. A unit test pins that.
- `results/`: the curve, as guesses against share cracked.

## Engineering

- Every request has a 20-second timeout and three attempts with a growing pause.
- Four requests in parallel at most, out of courtesy to a free service.
- The checkpoint gains one line per finished range, so an interrupted run fetches only what is missing. A checkpoint built from a different password list is refused.
- The fetch function is passed in, so the tests run against a stand-in and never use the network.

## Limits to state

- Counts are appearances in breach data across many sites, not the users of one site.
- Every account in this data used a breached password. The curve says nothing about passwords that have never leaked, so it overstates what a short list of guesses achieves against careful users.
- The attacker is assumed to know the exact popularity order. That is their best case.
- The public list is far from the true top 3,000. That does not bias the estimate, because any fixed list gives valid strata, but it is the main source of noise in the middle of the curve (see "How uncertain it is").
- The Argon2id price per guess is a model (decision 0005), not a measured GPU.
