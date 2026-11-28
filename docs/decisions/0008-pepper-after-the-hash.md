# 0008: A pepper, applied after Argon2id

Date: 2026-11-25

## Decision

The value stored for every Argon2id hash is `HMAC-SHA-256(pepper, Argon2id(input, salt))`. The pepper is a 32-byte secret held outside the database. Each hash records the id of the key it used.

## The problem it solves

Wrapping stores `Argon2id(MD5(password))`. An attacker who has this database and also an MD5 of the same password from another breach can compute `Argon2id(leaked MD5)` and compare. A match confirms the MD5 without knowing the password, and MD5 is then attacked at billions of guesses per second. This is password shucking: the slow layer is peeled off.

With the pepper, the attacker cannot compute the stored value from any guess without the key. A stolen database alone is not enough.

`tests/migration_pipeline.rs` shows both: the attack succeeds without a pepper and fails with one.

## Why after the hash, and why HMAC

OWASP's Password Storage Cheat Sheet (section "Peppering", read 2026-11-25) describes two strategies: mix the pepper in before hashing, or HMAC the finished hash. The lab uses the second.

- The pepper never enters Argon2id, so the Argon2id step is unchanged and testable alone.
- HMAC is the standard way to key a hash. Hashing "key + data" by hand has known pitfalls.
- A test checks the stored value equals `HMAC(key, unpeppered value)`, against an HMAC verified with the RFC 4231 test value.

## Key rotation

OWASP states that a pepper cannot be changed without the user's password. The lab follows from that:

- Key id 0 means "no pepper". Ids from 1 upward name keys.
- Old keys are kept so old hashes still verify.
- After a rotation, `needs_upgrade` is true for any hash on an older key, and the row moves to the new key at its owner's next login. This reuses the upgrade-on-login path.

### What this design cannot do: recover from a leaked key

Rotation at login is enough for routine key changes. It is not enough when the key has leaked, and the lab's own migration chart shows why: about 30% of users never log in, so their rows would stay on the leaked key for ever. Those include the wrapped MD5 rows, where the pepper is the only thing standing between an attacker and shucking.

OWASP's cheat sheet says so directly: after a pepper is compromised, changing it "will require forcing all users whose passwords were protected by the previous pepper to reset their passwords". The lab does not build that. `PepperKeys` has no way to retire a key, and nothing marks rows for a forced reset. A real system needs one of:

- retire the key and force a password reset for every row still on it, or
- encrypt the hash instead of using HMAC, so every row can be re-keyed in bulk without a login. The research for this lab points to Dropbox's published design as an example; that write-up was not read directly here.

This is the main cost of choosing HMAC, and the honest answer to "what happens if the pepper leaks?".

## What the lab does not do

The key is generated at the start of a run and held in memory. That is a stand-in. In a real system the key belongs in a secrets vault or hardware module, and the application should ask that service to compute the HMAC so the key never sits in application memory.

A pepper protects against a stolen database. It does not help if the attacker also takes the key, and it does not make weak passwords strong.
