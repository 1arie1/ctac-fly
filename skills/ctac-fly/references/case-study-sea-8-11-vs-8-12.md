# Case study: encoder drift between two Prover versions

**Scenario.** A Certora dev reports that rule `rule_flight_42_ontime`
verifies in seconds under Prover `8.11 Ground Control` but times out
under `8.12 Tower`. Same contract, same rule, same assertion.
Something in the TAC encoding drifted between versions. Find it.

All names in this case study are illustrative (airport theme). The
*pattern* is what matters — four ctac commands are usually enough.

## The four commands

### 1. Headline delta: `op-diff`

```
ctac op-diff fast.tac slow.tac --plain
```

Expected shape of useful output:

```
expression_ops:
  BWAnd       fast=12   slow=48   Δ=+36
  Mod         fast=24   slow=0    Δ=-24
  Ite         fast=6    slow=6    Δ=0
command_kinds:
  AssumeExpCmd  fast=18  slow=22  Δ=+4
  AssignExpCmd  fast=112 slow=148 Δ=+36
memory:
  capability    fast=bytemap-ro  slow=bytemap-ro
```

Reading: `Mod` was replaced by a burst of `BWAnd`. The lowering of
some operation changed. The memory capability did not drift — this
is an *expression-level* change, not a memory-model change.

### 2. Fingerprint the mask constants: `search --count-by-match`

```
ctac search slow.tac 'BWAnd\(.*?(0x[0-9a-f]+)' --plain --count-by-match
```

The capture-group frequency table identifies which mask constants
dominate the new `BWAnd` calls:

```
count  match
  24   0xffffffffffffffff                           # 2^64 - 1
  24   0xffffffffffffffffffffffffffffffff           # 2^128 - 1
```

Two masks, equally-represented. That's a fingerprint for a specific
lowering — narrowing to a 128-bit quantity via
`BWAnd(x, MASK64) + BWAnd(x, MASK128)` rather than
`Mod(x, 2^128)`.

### 3. Localize with context: `search -C`

```
ctac search slow.tac 'BWAnd' --plain -C 2 --only runway_block
```

Two lines of surrounding context per match keeps the inspection
bounded to the blocks where the encoder ran the new lowering. If
the pattern is confined to a handful of blocks, you have your
answer — a Prover refactor of a width-narrowing helper rewrote how
the narrowing is emitted.

### 4. Confirm scope: `bb-diff`

```
ctac bb-diff fast.tac slow.tac --plain --drop-empty --max-diff-lines 120
```

Expect the diff to concentrate in the blocks that use the lowered
helper. If the diff is *only* in those blocks, the rest of the
program is unchanged and the verification regression is fully
explained by the encoder-drift. If the diff spreads further, keep
looking.

## What makes this fast

Compared to doing the same investigation with `grep`, `diff`, and
hand-inspection of raw TAC:

- `op-diff` shows you the **statistic that moved**, not every
  statistic. No hand-diffing two `stats` dumps.
- `search --count-by-match` computes the frequency table in one
  pass. No `| grep -oE ... | sort | uniq -c | sort -rn`.
- `search -C 2` respects block boundaries and doesn't bleed
  context across unrelated blocks. No `awk '/Block/,/Block/'`
  hacks.
- `bb-diff` is DSA-normalized, so the comparison isn't drowned in
  DSA register-renaming noise. A naive `diff` of two .tac files is
  useless for this reason.

## Handoff

With the fingerprint in hand (mask values, affected blocks, the
helper's rough shape recovered from the context), the handoff to
the Prover team is: "between `8.11 Ground Control` and `8.12
Tower`, a width-narrowing helper's lowering changed from `Mod(x,
2^128)` to a two-step `BWAnd` narrowing. This changed the SMT-LIB
shape enough to trigger a solver regression on
`rule_flight_42_ontime`." Precise, reproducible, and attributable
to a specific refactor.

## When this pattern doesn't fit

- If `op-diff` shows a `memory.capability` change, stop and investigate
  memory — the SMT encoding itself may have become infeasible, not
  just slow.
- If `op-diff` shows a `command_kinds` delta but no
  `expression_ops` delta, the structural shape of the program
  changed (new branches, new blocks). Go to `cfg-match` + `bb-diff`
  before chasing expression-level differences.
- If the `stats` block count or command count moved significantly,
  the program was structurally reshaped. `op-diff` is the right
  *start*, but not the *finish*.
