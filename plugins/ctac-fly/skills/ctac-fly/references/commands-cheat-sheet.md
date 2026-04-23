# ctac command cheat sheet

Grouped by the CLI panel each command lives under. One line per
command — just enough to **pick** it. Run `ctac <cmd> --agent` for
flag-level guidance, `ctac <cmd> --help` for the full reference.

## Inspect

- `ctac stats <file>` — blocks, commands, metas, expression-ops,
  command kinds, top blocks, memory capability.
- `ctac pp <file>` — humanized TAC as a goto program
  (bitfield slices rewritten, Mod/Div collapsed, etc.).
- `ctac cfg <file>` — CFG only (`--style goto | edges | dot |
  blocks`).
- `ctac search <file> <pattern>` — regex / literal search over
  parsed command lines (alias: `ctac grep`). Pattern tab-completes
  to TAC operator names under shell completion.
- `ctac parse <file>` — alias of `ctac stats`.

## Compare

- `ctac op-diff <left> <right>` — per-stat frequency delta, grouped
  by section. **Fastest way to spot encoder-level drift between two
  Prover versions.**
- `ctac cfg-match <left> <right>` — coarse block correspondence
  (`left_id  right_id  score`).
- `ctac bb-diff <left> <right>` — per-matched-block semantic diff
  (DSA-normalized).

## Analyze

- `ctac df <file>` — data-flow analyses. `--show dsa` validates DSA
  form (ctac smt rejects invalid DSA); other modes: `def-use`,
  `liveness`, `dce`, `use-before-def`, `control-dependence`,
  `uce`.

## Transform

- `ctac rw <file>` — TAC → TAC simplification: div / bitfield /
  Ite rewrites + iterated DCE. `-o small.tac` (round-trippable) or
  `-o small.htac` (pretty-printed). `--report` shows per-rule hit
  counts. Soundness documented by `ctac rw-valid`.
- `ctac ua <file>` — uniquify assertions: fold every `AssertCmd`
  into a single `__UA_ERROR` block. Required preprocessing before
  `ctac smt` on multi-assert TAC.

## Verify

- `ctac smt <file>` — emit SMT-LIB VC from loop-free, single-assert
  TAC. Encoder: `sea_vc` (QF_UFNIA). `--run` invokes z3; `--model`
  exports a TAC-format model.
- `ctac run <file>` — concrete interpreter. Replays models (TAC or
  raw z3 format), traces, validates against a reference model.

## Validate

- `ctac rw-valid -o <dir>` — emit per-rule SMT soundness specs.
  Does **not** run z3 — user drives the solver. Covers R4, R4a, R6
  (9 cases); other rules listed under `manifest.json:missing`.

## Shared filter grammar

`pp`, `cfg`, `search`, `df` accept: `--from`, `--to`, `--only`,
`--id-contains`, `--id-regex`, `--cmd-contains`, `--exclude`.
Combine with AND. Slice aggressively before analysis.

## Directory inputs

- TAC inputs: a directory arg is scanned as `<dir>/outputs/*.tac`,
  ignoring `-rule_not_vacuous` files. Multiple candidates → warn +
  pick deterministically.
- Model inputs (`run --model <dir>`, `--fallback <dir>`): resolved
  from `<dir>/Reports/ctpp_<rule>-Assertions.txt` for the selected
  TAC's rule.
