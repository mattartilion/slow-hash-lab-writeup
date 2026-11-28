# 0005: The attacker model and its assumptions

Date: 2026-11-23

## Decision

Crack time and cost are estimated for an offline attacker on one rented NVIDIA RTX 4090. Every number in that estimate is a named constant in `src/attack.rs` with its source beside it.

## The model

```
expected guesses = keyspace / 2
expected time    = expected guesses / GPU guesses per second
expected cost    = GPU-hours * price per GPU-hour
```

Cost does not depend on how many GPUs are used, so cost is the figure to compare.

## Inputs

| Input | Value | Source | Confidence |
|---|---|---|---|
| Salted SHA-256 on the GPU | 21,960.3 million per second | hashcat 6.2.6 benchmark, mode 1410 (Chick3nman, 2022-10-14) | Published |
| bcrypt cost 5 on the GPU | 184,000 per second | Same benchmark, mode 3200, "Iterations: 32" | Published |
| bcrypt at other costs | divide by 2 per cost step | Definition of the algorithm | Derived |
| Argon2id on the GPU | bandwidth / (memory * (2 + 3 * (passes - 1))) | Modelled, see below | A model that leans toward the attacker; not a measurement and not a proven ceiling |
| GPU memory bandwidth | 1,008 GB/s | 384-bit bus at 21 Gbps (Tom's Hardware specification table) | Published |
| Rental price | $0.34 per GPU-hour | RunPod community cloud, seen 2026-11-23 | Varies; the same site showed up to $0.89 |

## Why Argon2id is modelled

No published GPU benchmark for Argon2id with stated parameters could be verified. Unverified figures seen while searching ranged from about 60 to about 1,700 per second at 64 MiB and 3 passes.

The model counts the memory traffic a guess cannot avoid and divides the card's memory bandwidth by it.

- Each Argon2 step makes a new 1 KiB block from the previous block and one reference block. The previous block was just computed, so a well-built attacker keeps it on the chip. That leaves one read (the reference block) and one write: 2 transfers per block on the first pass.
- From the second pass on, Argon2 version 1.3 mixes the block being replaced into the new one, so that old block must be read too: 3 transfers per block.
- So a guess moves memory x (2 + 3 x (passes - 1)) bytes. For 3 passes that is 8 times the memory size; for 2 passes, 5 times.

At 64 MiB and 3 passes this gives about 1,880 per second, just above the top of the unverified range. It ignores the arithmetic entirely, so it leans toward the attacker.

It is a model, not a proven ceiling. It assumes the working memory does not fit in the card's on-chip cache; at small settings such as 19 MiB that is uncertain, and a real card could then be faster than the model says. Only a measured benchmark would settle it.

Two earlier versions were dropped:

- "As many guesses as fit in 24 GB, each at CPU-core speed" gave 90,000 per second. It needs far more memory traffic than the card can carry.
- "3 transfers per block on every pass" was the first bandwidth model. An independent review pointed out that the previous block need not travel and that the first pass does not read the old block. That version made Argon2id look about 12% harder to attack than this one does.

## Password classes

Keyspaces are for passwords chosen uniformly at random. Human-chosen passwords fall far faster, because attackers try likely ones first. The "top-10,000 list" row is there to show that floor.

## Known limits

- One GPU model from 2022. Newer cards are faster; the ratios between algorithms change little.
- Custom chips (FPGA, ASIC) are not modelled. They help against bcrypt more than against Argon2id.
- Rental prices move. Costs scale in direct proportion.
- The defender's side is one thread on one desktop CPU.
