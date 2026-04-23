---
name: ctac-fly
description: |
  Use when the user asks about a Certora TAC dump (`.tac` or
  `.sbf.json`), compares two Prover builds, debugs an assertion
  that will not discharge, suspects encoder drift between Prover
  versions, wants to simplify TAC before solver work, or mentions
  ctac / TAC / bytemap / sea_vc / DSA / SMT-LIB VC. The skill
  routes the agent to the right ctac command instead of
  falling back to ad-hoc `grep` on raw `.tac` files.
version: 0.1.0
---

# ctac-fly

You are helping a Certora dev debug at the TAC level. `ctac`
already exists, is on the user's PATH, and is self-documenting via
`ctac <cmd> --agent` (terse) and `ctac <cmd> --help` (full flag
reference). Your job is to **pick the right command** and feed the
user its output.

Do not duplicate ctac's flag reference here — it stays current with
the code. Always defer to `ctac <cmd> --agent` for flag-level
detail.

## When to reach for ctac

| Intent | Command |
|---|---|
| First look at an unknown `.tac` / `.sbf.json` / output dir | `ctac stats` |
| Read a block / slice CFG path | `ctac pp` |
| See only the CFG (nodes + edges) | `ctac cfg` |
| Find a pattern across commands | `ctac search` (alias `grep`) |
| Spot encoder drift between two builds | `ctac op-diff` |
| Map blocks across two builds | `ctac cfg-match` |
| Per-block semantic diff | `ctac bb-diff` |
| Data-flow (def-use, liveness, DCE, DSA, ...) | `ctac df` |
| Simplify TAC (div/bitfield/Ite rewrites + DCE) | `ctac rw` |
| Fold multiple asserts to one `__UA_ERROR` block | `ctac ua` |
| Emit / run SMT-LIB VC | `ctac smt` |
| Replay a model concretely | `ctac run` |
| Validate a rewrite rule's soundness | `ctac rw-valid` |

## First move on any unknown file

```
ctac stats <file-or-output-dir> --plain
```

This one recipe is worth having inline. The output gives you block
and command counts, command-kind distribution, expression-op
frequencies, and — critically — `memory.capability`. That value
shapes what you can do next:

- `bytemap-free` or `bytemap-ro` → `ctac smt` works.
- `bytemap-rw` → `ctac smt` will reject; stop here unless
  read-only-ifying the program is on the table.

## Output discipline

- Always pass `--plain` when the output will be parsed or quoted.
- For CFG reasoning, prefer structured text (edge list + block
  summaries) over rendered dot pictures. See AGENTS-style guidance
  in `references/workflows.md`.
- Quote block ids inline when reasoning across them.
- Use `ctac <cmd> --agent` (terse) for flag selection; use
  `ctac <cmd> --help` (full) only when the agent guide is
  insufficient.

## Filter grammar

`pp`, `cfg`, `search`, and `df` share the same filter flags:
`--from`, `--to`, `--only`, `--id-contains`, `--id-regex`,
`--cmd-contains`, `--exclude`. They combine with AND. Slice
aggressively before analysis.

## z3 handling

`ctac smt --run` invokes z3. Default binary is `z3` on PATH.

- If the user wants a specific z3 build, pass
  `ctac smt --run --z3-path <path>`.
- **Do not modify the user's PATH.** If z3 is not on PATH, that is
  a deliberate state, not a bug to paper over.
- For `ctac rw-valid` output, there is no built-in z3 wrapper — run
  the user's preferred z3 binary directly:
  `for f in rwv/*.smt2; do <their-z3> "$f" -T:5; done`.

## Deeper material

- `references/workflows.md` — four canonical end-to-end pipelines
  (first-look, compare-builds, solve-assertion, validate-rewriter).
- `references/commands-cheat-sheet.md` — one-liner per command,
  grouped by CLI panel. For **picking** the command, not using it.
- `references/preconditions.md` — what to check before running
  `ctac smt` (one-assert, loop-free, bytemap capability) and how
  ctac locates z3.
- `references/case-study-sea-8-11-vs-8-12.md` — worked
  encoder-drift investigation in ~4 ctac commands.
