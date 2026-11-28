# 0003: Follow the OpenBSD code where it differs from the paper

Date: 2026-11-23

## Decision

Where the 1999 paper and the OpenBSD reference code disagree, the lab follows the code. It supports the `$2b$` format only.

## Why

Every bcrypt hash in the wild was made by the OpenBSD code or something that copies it. The code is the working standard; a bcrypt that follows the paper alone would produce hashes nothing else accepts. The cross-library tests would fail.

## The differences

| Topic | Paper | OpenBSD code (followed here) |
|---|---|---|
| Order inside the cost loop | expand with salt, then with password | expand with password, then with salt |
| Password length | up to 56 bytes including the ending zero byte | up to 72 bytes, plus an ending zero byte |
| Output length | the 24-byte ciphertext | the first 23 bytes only |

The 72-byte figure comes from Blowfish itself: the key is XORed into 18 subkeys of 4 bytes. The 23-byte output is an old quirk that every implementation now has to copy.

## Why `$2b$` only

`$2a$` keeps the password length in one byte (`(u_int8_t)(strlen(key) + 1)` in `bcrypt.c`), so a 255-byte password wraps round to length 0. `$2b$` caps the length at 72 before counting, which removes the wrap.

For passwords under 255 bytes the two compute the same thing. Supporting one prefix keeps the parser small and the lab honest about what it has tested.

## One hash, one spelling

The last character of the salt and of the digest each carry spare bits that decoding throws away. A parser that ignores them accepts 64 different strings as the same hash. OpenBSD avoids this by re-hashing and comparing whole strings. The lab's `parse` re-encodes what it decoded and rejects text that differs, which has the same effect. A test checks four such variants are refused, by the lab and by the comparison library. An independent review found this; the first version accepted them.

## One simplification of our own

OpenBSD has two key-expansion functions, one salted and one not. The lab has one, `expand_key(salt, key)`, and passes an all-zero salt for the unsalted case, because XOR with zero changes nothing. This matches the paper's notation `ExpandKey(state, 0, key)` and removes duplicated code.

## Checked against

- Paper: Provos and Mazières, USENIX 1999, EksBlowfishSetup figure and section text.
- Code: OpenBSD `bcrypt.c` revision 1.58, function `bcrypt_hashpass`.
