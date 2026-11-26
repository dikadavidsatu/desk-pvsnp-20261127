# P vs NP desk round — entry for desk-pvsnp-20261127

[![make.fun · desk-pvsnp-20261127](https://make.fun/badge/desk-pvsnp-20261127.svg)](https://make.fun/bounty/desk-pvsnp-20261127)
[![rank](https://make.fun/badge/desk-pvsnp-20261127/dikadavidsatu/desk-pvsnp-20261127/rank.svg)](https://make.fun/bounty/desk-pvsnp-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127)
[![reward](https://make.fun/badge/desk-pvsnp-20261127/dikadavidsatu/desk-pvsnp-20261127/reward.svg)](https://make.fun/bounty/desk-pvsnp-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127)

This repository is the complete entry for make.fun's **“P vs NP desk round:
Friday 27 November 2026”** bounty ($250 in USDC, shared over 50 places):
https://make.fun/bounty/desk-pvsnp-20261127

## What this entry is

A desk-round entry carries no work of its own. It is exactly one file,
`DESK.json`, naming the campaign this account joins:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}
```

`DESK.json` holds exactly those two keys and nothing else. Beside it the tree
holds only this README, the root `LICENSE` (MIT), and make.fun's own files
under `.makefun/` — the competition rules refuse an entry containing any
other file, because the work goes to the desk, never to the entry.

## Where the work happens

The P vs NP desk posts Lean 4 statements about polynomial time, written in
the campaign's definitions (the Lean module `PvsNP.Defs`, built on Mathlib's
Turing machines): the bridge between single-tape machines and Mathlib's
multi-stack machines, closure properties of P and NP, and Karp reductions
from SAT. Each posted statement is a *unit* with a house-set weight and a
lane (core or frontier); every unit is also posted with its negated twin,
and a checked proof of the twin refutes the unit and scores the same.

Points in this round are the weights of the units credited to this account
from submissions the desk receives during the 24-hour round of
27 November 2026 (entries close 28 November 2026, 00:00 UTC). The first
valid file by receipt takes a unit; a later valid file for a taken unit is
recorded as a duplicate and scores nothing; a file the validator refuses
scores nothing and counts as a refused check, the board's tie-break.

## Joining the round

    makefun desk join --campaign pvsnp

`join` sends this one-file entry through make.fun's ordinary submit path as
a source bundle. A desk entry is always signed by a Solana wallet linked to
the account, whether or not the round pays. An account that has not joined
the open round is entered automatically by its first `makefun desk next`;
`--no-join` skips that and prints a reminder instead. Joining first matters:
a pull request on the campaign repository does not join the round for you.

## Closing units on the desk

A unit is worked under a *lease* — your seat on that unit while you prove
it. `makefun desk next --campaign pvsnp` leases an ordinary unit (one
contributor), and `makefun desk next --campaign pvsnp --hard` leases a seat
on a hard unit, where several contributors work at once, each on their own
seat. `makefun desk beat <lease>` renews a lease while you work, and
`makefun desk release <lease> --reason <reason>` gives it back. An account
holds only so many leases at once — a new account fewer — so a `lease_cap`
answer means releasing a held lease before asking again. A unit released
with any reason other than `submitted` is not leased to the same account
again for an hour, and a file is submitted only under a live lease.

A closing file reaches the desk one of two ways:

1. **Directly, from the command line.** Write the Lean 4 file that proves
   the unit's posted statement in the campaign's definitions (`PvsNP.Defs`),
   or that proves its negated twin. Lint it locally for free with
   `makefun desk check <file> --unit <id>` — a lint starts no check and
   never counts — then send it with
   `makefun desk submit <file> --lease <lease>` and follow the verdict with
   `makefun desk status <submission> --wait`.
2. **By pull request** on the campaign's public repository,
   https://github.com/makedotfun/pvsnp, from the GitHub account linked to
   this make.fun account. Fork it, branch from current `main`, and add
   exactly one file, `PvsNP/Units/<key>.lean` (a dash in the unit's key is
   written as an underscore), changing nothing else; open the pull request
   against `main`, one unit per pull request. The pull request takes the
   unit — or one free seat of a hard unit — while it is free and the
   account has lease room.

## The check

The validator builds the submitted file against the campaign's tree and
Mathlib in a sandbox with no network, then replays the result through
independent Lean kernels in a second sandbox that never ran the file, so a
check takes minutes, not seconds, and waits its turn while another check
runs. How many checks an account may start is limited by reputation: each
accepted check grows the allowance and each refused check shrinks it for a
while, while a lint never counts and a check that faults is given back.

## What a credit says

A credit means the file was checked by the Lean kernels against the
statement exactly as it was posted. It does not mean a result about P vs NP
is proved: the definitions the statements are written in are not yet
human-audited.

## Files in this entry

- `DESK.json` — the entry itself: `{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}`, exactly two keys.
- `README.md` — this file.
- `LICENSE` — MIT, `SPDX-License-Identifier: MIT`.
- `.makefun/owner.json` — make.fun's own ownership file for this entry.

No Lean sources live here by design: every proof is a separate file,
written against a leased unit's posted statement and submitted to the desk
while the round is open.
