# slow-hash-lab

bcrypt built from the specification in Rust and proven against published vectors, with two small data pipelines around it: a re-runnable migration of a legacy password table to Argon2id, and a resumable ingest of breach counts that prices an attack against real password habits.

> **Not for production use.** This is a learning build. It has had no security review and makes no attempt to resist side-channel attacks. Real systems should use a maintained library, or not store passwords at all (see [the last section](#when-not-to-store-passwords-at-all)).

> **This is the write-up only.** The source code is kept in a private repository and is not published. Where a page names a source or test file, or shows a command, it refers to the private repository. Code access for review is available on request.

## What the lab proves

1. **bcrypt can be rebuilt from its sources and match the real thing bit for bit.** The Blowfish cipher, bcrypt's expensive key setup and the `$2b$` encoding are written from the paper and the OpenBSD reference code. The output matches a maintained library across 120 combinations of password, salt and cost.
2. **A fast hash is about 15 million times cheaper to guess against than bcrypt at cost 12** (estimated guesses per second on one rented GPU: 22 billion for salted SHA-256, about 1,400 for bcrypt).
3. **A salt does not make guessing slower.** Salted SHA-256 still gives up an 8-letter lowercase password in under five seconds.
4. **Slowness is a dial, not a constant.** Each bcrypt cost step doubles the time per hash, measured here as a straight line on a log chart.
5. **At equal login time on this machine, Argon2id cost the attacker about 1.8 times what bcrypt did per guess, and that answer depends on the machine.** The lab tunes Argon2id until one hash takes as long as bcrypt at cost 12, then compares. How much memory a machine can fill in that time decides the result, and on a slow or busy machine it can reverse (see [Equal login time](#equal-login-time)).
6. **No hash rescues a common password.** A password from a top-10,000 list falls in a few seconds even against bcrypt at cost 12.
7. **A table of badly stored passwords can be fixed without asking users to do anything.** A two-step pipeline moves 5,000 made-up users from MD5 and SHA-256 to Argon2id. The first step protects every row at once; logins alone would leave 30% of rows on a fast hash after 90 days (see [Migrating a legacy password table](#migrating-a-legacy-password-table)).
8. **Against real password habits, a slow hash turns a 15-cent attack into a multi-million-dollar one, and still cannot save the most common passwords.** Priced against breach counts, cracking 75% of a million accounts costs 15 cents with salted SHA-256 and over $2 million with bcrypt or Argon2id. The first 1% costs about a dollar either way (see [What an attacker's money buys](#what-an-attackers-money-buys-against-real-passwords)).

## Results

Measured on 2026-11-26 on an AMD Ryzen 5 7600 (6 cores, 12 threads, Windows 11), one thread, with the machine otherwise quiet. Your numbers will differ. Each time is the median of several timed batches. The full tables, with the spread of every measurement, are in [results/results.md](results/results.md).

### What one hash costs the defender

![Hashes per second on this machine](results/hashes_per_second.png)

| Algorithm | Hashes per second | Time per hash |
|---|---:|---:|
| Salted SHA-256 | 21.8 million | 46 ns |
| bcrypt cost 10 (library) | 22.9 | 44 ms |
| bcrypt cost 12 (library) | 5.71 | 175 ms |
| bcrypt cost 12 (this lab) | 6.13 | 163 ms |
| Argon2id 19 MiB, 2 passes (OWASP minimum) | 80.0 | 12.5 ms |
| Argon2id 64 MiB, 3 passes, 4 lanes (RFC 9106) | 13.8 | 73 ms |
| Argon2id 153 MiB, 3 passes (tuned to match bcrypt cost 12) | 5.53 | 181 ms |

A login that takes 175 ms is invisible to a person. The same 175 ms, paid on every guess, is what ruins an attacker.

### The cost factor is a doubling dial

![bcrypt cost scaling](results/bcrypt_cost_scaling.png)

bcrypt runs its key setup 2^cost times, so cost 12 is exactly four times the work of cost 10. The lab's implementation and the library sit on the same line, which is a second, independent sign that the lab is doing the same work.

### What cracking costs the attacker (estimates)

![Estimated time and cost to crack one password](results/time_to_crack.png)

bcrypt and Argon2id are shown at settings that cost the defender about the same: 175 ms and 181 ms per login.

| Password | Salted SHA-256 | bcrypt cost 12 | Argon2id 153 MiB, 3 passes |
|---|---:|---:|---:|
| In a top-10,000 list | under a millisecond | 3.5 seconds | 6.4 seconds |
| 8 random lowercase letters | 4.8 seconds | 2.3 years, $6,900 | 4.2 years, $12,600 |
| 8 random printable characters | 1.8 days, $14 | 73,000 years, $218 million | 134,000 years, $399 million |
| 5 random Diceware words | 20 years, $61,000 | 313 million years | 574 million years |

**These are estimates, not measurements.** The assumptions:

- The attacker has stolen the hash database and guesses offline, with no rate limit.
- Hardware is one rented NVIDIA RTX 4090 at $0.34 per hour (RunPod community cloud listing, seen 2026-11-23; the same site listed up to $0.89).
- SHA-256 and bcrypt speeds come from a published hashcat 6.2.6 benchmark on that card. bcrypt is published at cost 5 and scaled by two per cost step.
- Argon2id has no published GPU figure I could verify, so its speed is a model: the bytes a guess must move through the card's memory, divided by the card's 1,008 GB/s memory bandwidth. The model ignores the arithmetic, so it leans toward the attacker. It is not a proven ceiling; see [decision 0005](docs/decisions/0005-attacker-model.md) for what it assumes.
- The attacker finds the password halfway through the search on average.
- Time is for one GPU. Money does not change with the number of GPUs: ten cards finish in a tenth of the time for ten times the hourly bill. Money is the honest measure.
- Real attackers try likely passwords first, so human-chosen passwords fall much faster than the "random" rows suggest. The [breach-count section](#what-an-attackers-money-buys-against-real-passwords) prices that properly.

### Equal login time

Comparing bcrypt with Argon2id at their commonly recommended settings is misleading. bcrypt at cost 12 takes 175 ms per login here, and Argon2id at OWASP's minimum takes 12.5 ms. bcrypt then looks stronger, but only because it was given 14 times more of the defender's time.

A fairer comparison holds the defender's cost fixed and asks what the attacker pays. The lab does this in three steps:

1. Measure bcrypt at cost 12 on this machine.
2. Tune Argon2id's memory, at 3 passes and 1 lane, until one hash takes the same time to within 5%. bcrypt cannot be the one that is tuned: its only dial doubles the work at each step, while Argon2id's memory moves in 1 MiB steps.
3. Compare what a million guesses cost the attacker.

| Setting | Time per login (measured) | GPU guesses per second (estimate) | Attacker cost per million guesses |
|---|---:|---:|---:|
| bcrypt cost 12 | 175 ms | 1,440 | $0.066 |
| Argon2id 153 MiB, 3 passes | 181 ms | 785 (model) | $0.120 |

On this run Argon2id cost the attacker 1.83 times what bcrypt did per guess.

**That ratio belongs to this machine, not to the two algorithms.** Here is why. In the model, the GPU's Argon2id speed falls in proportion to the memory size. The memory size is whatever this machine's processor can fill in bcrypt's 175 ms. So the ratio comes down to one question: how much memory can the defender's machine work through in that time? The two algorithms cost the attacker the same at about 84 MiB. A machine that tunes above 84 MiB puts Argon2id ahead; one that tunes below it puts bcrypt ahead.

Five runs in a row on the quiet machine:

| Run | Tuned memory | Argon2id cost against bcrypt |
|---|---:|---:|
| 1 | 149 MiB | 1.78 times |
| 2 | 128 MiB | 1.53 times (the report flagged this run as unsteady) |
| 3 | 155 MiB | 1.85 times |
| 4 | 157 MiB | 1.88 times |
| 5 | 153 MiB | 1.83 times |

The median is 153 MiB and 1.83 times. During review, with four other heavy jobs running on the same machine, the tuning landed anywhere from 53 to 239 MiB, and at the low end bcrypt came out ahead. So:

- On a desktop with fast memory, Argon2id comes out ahead by a little under two times in this model.
- On a slow or busy machine the answer can reverse. The report prints which one won on your run and warns when the run was unsteady.
- The practical lesson for a defender is to give Argon2id as much memory as the server can afford, because memory is where its advantage comes from.

The same point as a ratio of speeds: the GPU makes about 250 guesses in the time one core of this machine makes one hash with the library's bcrypt (about 235 with this lab's slightly faster one). For the tuned Argon2id the model gives about 140. For salted SHA-256 it is about 1,000, on top of SHA-256 being millions of times cheaper to begin with.

## Migrating a legacy password table

The situation: a users table whose passwords were stored as unsalted MD5 or salted SHA-256. The passwords themselves are not known, so they cannot simply be rehashed. This is how real breaches turn into cracked passwords.

The pipeline fixes it in two steps. All 5,000 users and their passwords are made up from a fixed seed.

1. **Wrap.** A batch job runs Argon2id over each old hash. No password is needed, so every row is protected at once.
2. **Upgrade on login.** When a user logs in, the password is in hand for a moment. It is rehashed directly with Argon2id and the wrapped layer is dropped.

This is "Upgrade Method Two" in OWASP's Password Storage Cheat Sheet.

![Migration progress](results/migration_progress.png)

| Point in time | Fast legacy hash | Wrapped | Direct Argon2id |
|---|---:|---:|---:|
| Before the wrap job | 5,000 | 0 | 0 |
| After the wrap job | 0 | 5,000 | 0 |
| Day 7 | 0 | 3,145 | 1,855 |
| Day 30 | 0 | 2,012 | 2,988 |
| Day 90 | 0 | 1,504 | 3,496 |

The chart is the argument for step one. Upgrading on login alone looks fine for a month and then stalls. On day 90, 1,504 users (30%) had not logged in: 1,424 dormant accounts that never will, and 80 monthly users who had not yet come round. Without the wrap job, those 1,504 rows would still be MD5 or SHA-256. The share of dormant users (28.5% here) is an assumption of the simulation, not a measurement of any real site; the shape is the point.

### How it is built

- **Every hash says what it is.** A stored hash starts with its scheme and carries its settings, for example `$wrap-md5$m=19456,t=2,p=1,k=1$<salt>$<tag>`. The login code reads that to know how to check it, so old and new schemes share one column during the migration.
- **The database derives the scheme.** `scheme` is a generated column that SQLite computes from the hash text. It cannot disagree with the hash, and it is indexed, so "which rows are still old?" does not scan the table.
- **The batch job is safe to run again.** It selects only rows still in an old scheme, and each batch of 500 is one transaction. A second run does nothing. A job killed part-way leaves its current batch untouched and the next run picks it up.
- **Updates name what they replace.** Each update says "change this hash, but only if it is still the one I read". If a user logs in while the batch job is hashing their row, the login's better hash wins and the batch job's update matches nothing.
- **A row that cannot be read is set aside.** Real legacy tables hold damaged values. A row whose hash will not parse is marked with the reason, skipped from then on, and counted in the report. One bad row does not block the rows behind it, and the job does not guess what a damaged hash meant.
- **A login tells the truth about what it did.** If the batch job changes a row between a login's read and its write, the login's update matches nothing. The login still succeeds, and reports that it did not upgrade the hash.
- **Hash in parallel, write in one place.** Hashing is the slow part and each row is independent, so it runs on every core. SQLite allows one writer, so one thread writes.

The measured rate was 277 rows per second on 12 threads, which puts a 10-million-row table at about ten hours on this desktop.

More threads helped less than their number suggests. The same hashing, timed without the database:

| Threads | Rows per second | Times one thread |
|---:|---:|---:|
| 1 | 77 | 1.0 |
| 6 | 251 | 3.3 |
| 12 | 259 | 3.4 |

This processor has 6 cores that each run two threads, so 6 is the fair ceiling, and the second thread per core added almost nothing. Six cores still gave 3.3 times, not 6. Each hash works through 19 MiB, more than one core's own cache holds, so the threads compete for shared cache and memory; that is the likely cause, though this run does not isolate it. The lesson for planning a migration is to measure the rate, not multiply one thread's speed by the thread count.

### The weakness of wrapping, and the pepper

Wrapping has a known weakness called password shucking. Suppose an attacker holds this database and also an MD5 of the same person's password from another site's breach. They can run Argon2id over that leaked MD5 and compare. A match confirms the MD5 without knowing the password, and the MD5 is then cracked at MD5 speed. The slow layer has been peeled off.

The fix is a pepper: a secret key held outside the database. The stored value is an HMAC, under that key, of the Argon2id output. An attacker with the database but not the key has nothing to compare a guess against.

Both halves are tests in `tests/migration_pipeline.rs`: without a pepper the leaked MD5 is confirmed from the database alone, and with a pepper the same attack confirms nothing.

Each hash records which key it used (`k=1`). A pepper cannot be changed without the password, so after a key rotation each row moves to the new key at its owner's next login, the same way it moves to new Argon2id settings. The lab holds the key in memory for one run. A real system keeps it in a secrets vault or hardware module.

That rotation is fine for routine key changes and not enough after a leak. The chart above is the reason: 30% of rows would never move off the leaked key. OWASP says a compromised pepper means forcing a password reset for every user still protected by it. The lab does not build that; [decision 0008](docs/decisions/0008-pepper-after-the-hash.md) sets out what a real system needs.

## What an attacker's money buys against real passwords

The crack estimates above assume passwords chosen at random. People do not choose at random, so this part prices the attack against real counts: how often each password has appeared in breaches, from the [Pwned Passwords](https://haveibeenpwned.com/Passwords) service of Have I Been Pwned.

![Share of accounts cracked against attacker spend](results/cracked_vs_cost.png)

The counts come from a sample, so each figure has a 95% interval: the range it would plausibly fall in if the sample were drawn again.

How far a short list goes, when the attacker tries the most common passwords first against every account:

| Passwords tried per account | Share of accounts cracked | 95% interval |
|---:|---:|---:|
| 1 | 0.4% | 0.4% to 0.4% |
| 10 | 1.0% | 1.0% to 1.0% |
| 1,000 | 3.5% | 2.5% to 4.3% |
| 10,000 | 6.4% | 4.8% to 8.3% |
| 1 million | 25.7% | 23.9% to 27.4% |
| 1 billion | 97.2% | 97.1% to 97.2% |

What it costs to crack a share of one million stolen accounts (estimates, rented GPU time, with 95% intervals):

| Share cracked | Salted SHA-256 | bcrypt cost 12 | Argon2id at the same login time (model) |
|---:|---:|---:|---:|
| 1% | under 1 cent | $0.65 ($0.59 to $0.72) | $1.16 ($1.04 to $1.27) |
| 10% | under 1 cent | $2,760 ($1,330 to $5,140) | $4,890 ($2,360 to $9,100) |
| 25% | under 1 cent | $48,600 ($38,100 to $61,100) | $86,100 ($67,400 to $108,000) |
| 50% | 3 cents | $476,000 ($420,000 to $533,000) | $842,000 ($744,000 to $943,000) |
| 75% | 15 cents | $2.36 million ($2.22 to $2.50 million) | $4.17 million ($3.93 to $4.43 million) |

Three things to take from it:

- **With a fast hash the whole database is gone for pocket change.** Three quarters of a million accounts for 15 cents.
- **A slow hash multiplies the attacker's bill by fifteen to thirty million.** That is the difference between "everyone is cracked by morning" and "only the weakest passwords are worth the money".
- **No hash protects the most common passwords.** The first 1% costs about a dollar even against Argon2id. Slow hashing has to be paired with refusing known-breached passwords at sign-up and with a second factor.

Read the 10% row with care: its interval spans a factor of four. The ends of the curve are tight and the middle is not, for the reason given below.

### How the counts were gathered

The service takes the first five characters of a password's SHA-1 hash and returns every hash that starts with them, each with its count. Fetching everything would take about a million requests. The lab makes 3,000 and gets both halves of the picture from the same responses:

- **The head, exactly.** The first 3,000 lines of a public common-password list are looked up one by one.
- **The tail, by sampling.** Each response also returns about two thousand other hashes. SHA-1 scatters passwords evenly, so those are a fair random sample of everything else: 5.9 million hashes, 0.29% of the whole.

Scaled up, the service holds an estimated 2.07 billion distinct passwords seen 57.9 billion times.

The public list turned out to be a poor guide to the true top 3,000: its passwords cover under 3% of all accounts, and some unlisted passwords are far more common than the least common listed one. That does not bias the estimate, but it means the stretch from about 100 to 100,000 guesses rests on a few dozen sampled passwords, each standing for about 350. The intervals are how the lab reports that honestly. They come from a bootstrap: the fetched ranges are redrawn at random 200 times and the curve rebuilt each time.

Only counts are kept. No password and no hash is stored in this repository, and a test pins that. An interrupted run resumes from a checkpoint file and fetches only what is missing.

### Limits

- The counts are appearances in breach data across many sites, not the users of one site.
- Every account in this data used a password that has leaked somewhere. The curve says nothing about passwords that never have, so it overstates what guessing achieves against careful users.
- The attacker is assumed to know the exact order of popularity. That is their best case.
- The intervals cover sampling error only, not the three limits above.
- The Argon2id column uses the attacker model, not a measured GPU, and the Argon2id setting is tuned afresh on each run (148 MiB for this table, 153 MiB in the benchmark above).

## What a salt does, and what it does not

A salt is 16 random bytes, different for every user, stored in plain view next to the hash.

It protects against:

- **Precomputed tables.** Without a salt, an attacker hashes a huge password list once and looks every stolen hash up in it. With a salt, that table would have to be rebuilt for every possible salt, which is 2^128 tables.
- **One crack revealing many users.** Without a salt, everyone with the password `summer2026` has the same hash, so cracking one cracks all. With a salt, the hashes differ and each user must be attacked separately.

It does not protect against:

- **Guessing one user's password.** The salt is not secret. An attacker reads it from the database and includes it in every guess, at no extra cost. That is why salted SHA-256 is still broken in seconds above.
- **Weak passwords.** A salt adds no strength to `password1`.

So salting and slowness solve different problems. Salting forces the attacker to work per user. Slowness makes that work expensive. A password store needs both.

## bcrypt's 72-byte input limit

bcrypt only ever XORs the password into Blowfish's 18 subkeys, and 18 subkeys of 4 bytes each hold 72 bytes. Bytes after the 72nd never reach the algorithm. The lab's tests show it: a 72-byte password and the same password with extra text on the end produce the same hash.

Why it matters:

- A long passphrase, or a password with a long fixed prefix, is silently truncated. Two different long passwords can match.
- The limit is in bytes, not characters. An emoji is four bytes, so 18 emoji fill it.

What to do: reject passwords longer than 72 bytes (OWASP's advice for bcrypt), or use Argon2id, which has no such limit. The lab's `hash_checked` does the rejecting; the plain `hash` follows the reference code and truncates. Hashing the password with SHA-256 first is a common workaround, but it has two traps of its own: raw digest bytes can contain a zero byte (the third pitfall below), and a bare pre-hash can be "shucked" (see [the pepper section](#the-weakness-of-wrapping-and-the-pepper)). It is best left to a library that handles both.

### Three ways this goes wrong in practice

Each of these is shown in `tests/bcrypt_pitfalls.rs`: first the failure, then a fix.

| Pitfall | What the test shows | Fix shown |
|---|---|---|
| Other fields in front of the password | bcrypt over user id + username + password accepts any password once the id and username reach 72 bytes. A short username hides the bug. | A SHA-256 hash of the combined input, as hex text, makes every byte count again. That proves truncation was the cause. The right fix in a real system is a function with no input limit. |
| Bytes, not characters | Two different passwords of about 30 characters that start with the same 18 emoji get the same hash | `hash_checked` refuses any input over 72 bytes, counted in bytes |
| Raw digest bytes into a C-style bcrypt | The OpenBSD function takes a text string that ends at the first zero byte. One raw SHA-256 digest in 256 starts with a zero byte, so two unrelated passwords share a hash. | Encode the digest as hex or base64 first |

The first one happened. Okta's security advisory of 1 November 2024 describes a cache key built with bcrypt over "userId + username + password", and says usernames of 52 characters or longer could authenticate from a cached key. The advisory does not state the mechanism; the 72-byte limit explains it, and the test reproduces it with a made-up 20-character id. Okta fixed it by switching that key to PBKDF2, which has no such limit.

The third does not affect this lab, which takes bytes with a length. The test models an interface that takes a C string.

## Why Argon2id is the usual first choice for new systems

bcrypt makes each guess expensive in time. Its working memory is fixed at about 4 KB, which no setting can raise. An attacker with custom chips or many GPU cores can therefore run a great many bcrypt guesses side by side.

Argon2id makes each guess expensive in memory as well. At 19 MiB per guess, running a million guesses in parallel needs 19 TB of fast memory, and memory costs the attacker the same as it costs you. That narrows the gap between the defender's ordinary server and the attacker's specialised hardware. The lab's [equal-time comparison](#equal-login-time) puts a number on it for one machine, and shows that the more memory the defender can afford, the larger the advantage.

Other reasons it is the default recommendation:

- It won the Password Hashing Competition in 2015 and is specified in RFC 9106.
- It has three separate dials (memory, passes, parallel lanes), so it can be tuned to the server it runs on.
- It has no 72-byte input limit.
- The "id" variant mixes two modes, one resisting side-channel leaks and one resisting GPU trade-offs.

OWASP's Password Storage Cheat Sheet lists Argon2id first, with a minimum of 19 MiB of memory, 2 passes and 1 lane. For bcrypt it asks for cost 10 or higher. bcrypt is not broken; it is the older tool.

## When not to store passwords at all

The safest password database is the one you do not have. Hand login to an identity provider (through OpenID Connect or SAML) when:

- Your product is not itself an identity product. Login is then a liability to you, not a feature.
- You need multi-factor authentication, passkeys, account recovery, breached-password checks or single sign-on. Each is a project on its own, and a provider already runs them.
- Your users already have accounts with a provider they trust, such as a work account.
- You do not have people to watch for attacks on a login system around the clock.

Storing password hashes yourself still makes sense when the system must work offline or inside a closed network, when a third-party dependency for login is not allowed, or when you are the identity provider. Then use a maintained Argon2id library, never code like this lab.

## How the lab is verified

Nothing here counts as working without a test that checks it against an outside source.

| What | Checked against | Test file |
|---|---|---|
| Blowfish tables | Recomputed from the digits of pi; boundary words match OpenBSD `blowfish.c` | `src/pi.rs` |
| Blowfish cipher | All 58 of Eric Young's published vectors, parsed from the original file | `tests/blowfish_vectors.rs` |
| bcrypt output | 21 known answers from the test suite of the Python `bcrypt` library | `tests/bcrypt_known_answers.rs` |
| bcrypt output | The Rust `bcrypt` crate, over 10 passwords, 4 salts and costs 4, 5, 6, plus costs 8, 10 and 12 | `tests/bcrypt_cross_library.rs` |
| Interoperability | Each implementation verifies hashes made by the other | `tests/bcrypt_cross_library.rs` |
| bcrypt parsing | A hash has one spelling: four near-copies of a published hash are refused, by the lab and by the library | `tests/bcrypt_known_answers.rs` |
| Known pitfalls | Three real-world failure modes and their fixes | `tests/bcrypt_pitfalls.rs` |
| MD5 and HMAC-SHA-256 (library calls) | RFC 1321 and RFC 4231 test values | `src/fast_hash.rs` |
| Guessing curve arithmetic | Hand-worked examples, including the average-rank identity | `src/guessing/curve.rs` |
| Breach-count ingestion | A stand-in service: exact head counts, resume after a failure, a re-run fetches nothing | `tests/guessing_sample.rs` |
| Sampling uncertainty | Identical ranges give a zero-width interval; differing ranges give a spread; a seed repeats it | `src/guessing/bootstrap.rs` |
| Migration pipeline | Re-run changes nothing, a stopped job resumes, a damaged row is set aside, a login that loses a race says so, every password still verifies at every stage, shucking with and without a pepper | `tests/migration_pipeline.rs` |

## Sources

- Provos and Mazières, "A Future-Adaptable Password Scheme", USENIX 1999: <https://www.usenix.org/legacy/events/usenix99/provos/provos.pdf>
- OpenBSD `bcrypt.c` and `blowfish.c` (the reference implementation): <https://github.com/openbsd/src/tree/master/lib/libc/crypt>
- Blowfish test vectors by Eric Young, hosted by Bruce Schneier: <https://www.schneier.com/wp-content/uploads/2015/12/vectors-2.txt>
- pyca/bcrypt test vectors: <https://github.com/pyca/bcrypt/blob/main/tests/test_bcrypt.py>
- hashcat 6.2.6 benchmark on an RTX 4090 (Chick3nman): <https://gist.github.com/Chick3nman/32e662a5bb63bc4f51b847bb422222fd>
- OWASP Password Storage Cheat Sheet: <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>
- RFC 9106, Argon2: <https://www.rfc-editor.org/rfc/rfc9106.html>
- Have I Been Pwned, Pwned Passwords range service and terms of use: <https://haveibeenpwned.com/API/v3>, <https://haveibeenpwned.com/TermsOfUse>
- SecLists common-password list (used at run time, not stored here): <https://github.com/danielmiessler/SecLists>
- Okta security advisory, AD/LDAP delegated authentication, 1 November 2024: <https://trust.okta.com/security-advisories/okta-ad-ldap-delegated-authentication-username/>
- RTX 4090 memory specification (384-bit bus, 21 Gbps, 1,008 GB/s): <https://www.tomshardware.com/features/nvidia-ada-lovelace-and-geforce-rtx-40-series-everything-we-know>
- RunPod RTX 4090 pricing: <https://www.runpod.io/gpu-models/rtx-4090>

## Rights

Copyright (c) 2026 Matthew Hume. All rights reserved. The text, tables and charts in this repository may be read and linked to. No licence is granted to copy, modify, redistribute or reuse them. See [LICENSE](LICENSE).
