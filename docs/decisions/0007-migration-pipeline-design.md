# 0007: How the migration pipeline is built

Date: 2026-11-25

## Decision

A legacy password table is migrated to Argon2id in two steps: a batch job that wraps every old hash, then an upgrade at each user's next login. The data lives in a SQLite file. All users are made up from a fixed seed.

## Why two steps

Rehashing needs the password, and the password only appears at a login. So "upgrade on login" alone leaves every dormant account on a fast hash for ever. Wrapping needs no password: Argon2id is run over the old hash. It protects every row on day one, and the login step then replaces wrapped hashes with direct ones over time.

The pattern is OWASP's "Upgrade Method Two" (Password Storage Cheat Sheet, section "Upgrading Legacy Hashes"), read on 2026-11-25. OWASP notes that layering "can make the hashes easier to crack", which is the shucking weakness in decision 0008.

## Choices

| Choice | Picked | Why | Given up |
|---|---|---|---|
| Storage | SQLite file | Nothing to install, so the lab still runs in minutes, and the SQL is still on show | A server database would show connection handling and concurrent writers |
| Where the scheme lives | Inside the hash text, with a generated column for queries | One source of truth. A separate column could drift from the hash | The generated column needs SQLite 3.31 or later |
| Text format | PHC-style fields, hex encoding | Readable in a database browser | Not compatible with real PHC strings, which use base64 |
| Batch safety | Select only old rows; one transaction per batch | Re-running is harmless and a killed job resumes | Nothing |
| Concurrent logins | Compare-and-set updates | A login during the batch job is never overwritten by the staler batch result | One extra comparison per update |
| A row that cannot be read | Quarantine it with the reason, skip it from then on, count it | One damaged row must not block every row behind it, and the job must not guess what a damaged hash meant | A person has to look at quarantined rows |
| Parallelism | Hash on all cores, write on one thread | Hashing is the cost; SQLite has one writer | Speed-up is limited by memory, see below |
| Argon2id setting | OWASP minimum (19 MiB, 2 passes) | A documented baseline, and it keeps the demo short | The equal-time setting from decision 0006 would be stronger and slower |

## What the run showed

- 5,000 rows wrapped in 18.0 seconds: 277 rows per second on 12 threads.
- The same hashing timed without the database: 77 rows per second on 1 thread, 251 on 6 (3.3 times), 259 on 12 (3.4 times). The processor has 6 cores with two threads each, so 6 is the fair ceiling and the second thread per core added almost nothing. Six cores still gave 3.3 times, not 6. A likely cause is that 19 MiB per hash does not fit a core's own cache, so threads compete for shared cache and memory; the run does not isolate that. A defender planning a migration should measure, not multiply.
- After 90 simulated days, 70% of users were on direct Argon2id and 1,504 (30%) were still wrapped: 1,424 dormant accounts and 80 monthly users who had not yet logged in.

## Found by independent review, and fixed

- **One damaged row stopped the job for good.** The first version treated an unreadable hash as a fatal error. Because the job always takes the lowest ids first, every re-run hit the same row and no row behind it was ever wrapped. Now the row is quarantined with its reason, skipped, and counted.
- **A login could claim an upgrade it did not make.** If the batch job changed the row between the login's read and write, the compare-and-set update matched nothing but the outcome still said "upgraded". It now reports a plain accepted login.
- **The thread scaling was explained against 12 threads** and attributed firmly to memory speed. See the figures above.

## Known limits left as they are

- A login for an unknown user returns before any slow hashing, and a row still on a legacy hash verifies quickly. Over a network, response time would reveal which usernames exist. The lab has no network login, so this is noted, not fixed; a real login path should do the same slow work in every case.

## Assumptions to state in an interview

- The login habits are invented: 10% daily, 30% weekly, 30% monthly, 30% dormant. The plateau height is those numbers coming back out. The shape (fast start, long tail, hard floor) is the finding.
- Logins by users already upgraded are counted but not re-checked, since they change nothing.
- The simulation is single-process. A real job would run beside live traffic, which is what the compare-and-set update is for; that path is covered by a unit test, not by real concurrency.
