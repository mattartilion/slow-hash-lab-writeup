# Migration run

All users and passwords are made up (seed 2026).

- Users: 5000
- Target: Argon2id, 19 MiB, 2 passes, 1 lane, with a pepper
- Wrap job: 500 rows per transaction, 12 threads
- Simulated period: 90 days of logins

## Step one: the wrap job

Wrapped 5000 rows in 10 batches in 18.0 seconds (277 rows per second on 12 threads). Rows set aside as unreadable: 0.

At the measured rate a table of 10.0 million rows would take about 10.0 hours on this machine.

### What more threads bought

The same hashing work, timed on each thread count (no database):

| Threads | Rows per second | Times one thread |
|---:|---:|---:|
| 1 | 77.0 | 1.0x |
| 6 | 251 | 3.3x |
| 12 | 259 | 3.4x |

The fair ceiling is the number of physical cores, not threads. On a processor that runs two threads per core, that is the middle row, and the second thread per core adds little. The gain also stays below the core count. Each hash works through 19 MiB, more than one core's own cache holds, so the threads compete for shared cache and memory. That is a likely cause, not one this run isolates. The practical point: measure a migration's speed; do not multiply one thread's speed by the thread count.

## Step two: upgrade on login

| Point in time | Fast legacy hash | Wrapped | Direct Argon2id | Share direct |
|---|---:|---:|---:|---:|
| Before the wrap job | 5000 | 0 | 0 | 0% |
| After the wrap job (day 0) | 0 | 5000 | 0 | 0% |
| Day 7 | 0 | 3145 | 1855 | 37% |
| Day 30 | 0 | 2012 | 2988 | 60% |
| Day 60 | 0 | 1622 | 3378 | 68% |
| Day 90 | 0 | 1504 | 3496 | 70% |

67140 logins took place; 3496 of them upgraded a hash.

After 90 days, 1504 users (30%) had never logged in. Their hashes are still wrapped. Without step one they would still be a fast legacy hash.
