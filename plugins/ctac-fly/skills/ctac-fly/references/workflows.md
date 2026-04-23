# Canonical ctac workflows

Four pipelines cover the majority of TAC-level investigations. Each
is short enough to memorize; the branch points come from what the
first command reveals.

## 1. First look

```
ctac stats f.tac --plain
ctac pp    f.tac --plain --from <entry> --to <exit-or-assert>
ctac cfg   f.tac --plain --style edges --from <entry> --to <exit>
```

**Why this pays off:** `stats` shapes every downstream decision
(memory capability, block/command complexity, expression-op
frequencies, non-linear mul/div counters). The `pp` + `cfg --style
edges` combination gives a structured CFG view without rendered
pictures.

If you need a machine-readable block list for shell loops, use
`ctac cfg f.tac --plain --style blocks`:

```
for b in $(ctac cfg f.tac --plain --style blocks); do
    ctac search f.tac 'BWAnd' --plain --only $b --count -q
done
```

## 2. Compare two builds

```
ctac op-diff   a.tac b.tac --plain
ctac cfg-match a.tac b.tac --plain --const-weight 0.2
ctac bb-diff   a.tac b.tac --plain --drop-empty --max-diff-lines 120
```

**Why this pays off:** `op-diff` surfaces per-stat frequency deltas
(grouped by section — `expression_ops`, `command_kinds`, `memory`)
in one shot; that's usually enough to spot encoder-level drift.
`cfg-match` + `bb-diff` is block-level detail when the headline
from `op-diff` isn't the whole story.

Drop to `--show expression_ops` on `op-diff` when the sections flag
the encoder-lowering section specifically.

## 3. Solve an assertion end-to-end

```
ctac stats f.tac --plain                          # confirm bytemap capability
ctac rw    f.tac -o opt.tac --plain --report      # simplify, see rule hits
ctac ua    opt.tac -o sa.tac --plain              # fold to single assert
ctac smt   sa.tac --plain --run --model m.txt     # z3 + TAC model
ctac run   sa.tac --plain --model m.txt --trace   # replay concretely
```

**Why this pays off:** each step has a narrow job and leaves a
round-trippable artifact. `rw` shrinks the program and improves
solver ergonomics; `ua` satisfies the one-assert precondition of
`ctac smt`; `smt --run` emits VC + invokes z3 + exports a TAC-format
model; `run --model` replays the model so you can confirm the
counterexample behaves as z3 said it would.

Precondition checks are covered in
`references/preconditions.md`.

## 4. Validate rewrite-rule soundness

```
ctac rw-valid -o /tmp/rwv --plain
for f in /tmp/rwv/*.smt2; do echo -n "$(basename $f): "; z3 "$f" -T:5; done
```

Expected: every script reports `unsat`. `sat` surfaces a
counterexample (soundness bug). `unknown` means escalate (custom
tactics, or Lean for the algebraic lemma).

Scope: one rule only via `ctac rw-valid -o /tmp/rwv --rule R4a`.
Current coverage and the list of rules without specs live in the
emitted `manifest.json`.

**Why this pays off:** algebraic rewrite rules (R4, R4a, R6) are
easy to get wrong on paper; a per-rule `.smt2` makes the soundness
claim human-auditable, version-controlled, and directly z3-runnable.
