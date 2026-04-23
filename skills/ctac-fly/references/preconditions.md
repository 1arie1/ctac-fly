# ctac smt preconditions + z3 handling

## Preconditions for `ctac smt`

Three checks, all cheap:

### 1. Exactly one `AssertCmd`

Multi-assert TAC is rejected. Run `ctac ua` first to fold every
assert into a single `__UA_ERROR` block:

```
ctac ua f.tac -o sa.tac --plain
ctac smt sa.tac --plain
```

The `AssertCmd` must also be the last command in its block.

### 2. Loop-free, valid DSA

```
ctac df f.tac --plain --show dsa
```

`dsa.status: invalid` is a hard stop — `ctac smt` will reject. Look
at `ctac df --show dsa --details` for the specific violation.

### 3. Memory capability

```
ctac stats f.tac --plain
```

Look for the `memory.capability` line:

- `bytemap-free` → VC has no bytemap concerns.
- `bytemap-ro` → sea_vc emits a range axiom for the read-only
  bytemap. Works.
- `bytemap-rw` → **not supported**. Stop. A read-only-ify rewrite
  pass would be needed before this program can go through `smt`.

## z3 handling

`ctac smt --run` invokes z3. The binary defaults to `z3` on PATH.

### If the user has a specific z3 build

```
ctac smt f.tac --plain --run --z3-path /path/to/z3
```

**Do not modify the user's PATH.** If z3 is not on PATH, that is a
deliberate state — respect it. The `--z3-path` flag exists for
this reason.

### For `ctac rw-valid` output

`rw-valid` writes SMT-LIB to disk and stops. There's no ctac
wrapper for the z3 invocation. Use the user's z3 binary directly:

```
ctac rw-valid -o /tmp/rwv --plain
for f in /tmp/rwv/*.smt2; do
    echo -n "$(basename $f): "
    /path/to/preferred/z3 "$f" -T:5
done
```

### z3 knobs on `ctac smt --run`

- `--timeout <seconds>` — hard cap.
- `--seed <int>` — deterministic runs.
- `--tactic <name>` — pick a z3 tactic.
- `--z3-args "<raw>"` — passthrough for anything else.
- `--debug` — print z3 stdin/stdout and a replay command line.

Use `ctac smt --agent` / `--help` for the full list.
