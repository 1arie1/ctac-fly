# ctac-fly

A Claude Code skill for driving [`ctac`](https://github.com/certora/ctac)
on Certora TAC dumps. It recognizes TAC-investigation intent in a
session and routes to the right ctac command instead of letting the
agent fall back to ad-hoc `grep` on raw `.tac` files.

## Install

```
/plugin marketplace add https://github.com/1arie1/ctac-fly.git
/plugin install ctac-fly@ctac-fly
```

To install from a local clone instead (development / offline):

```
/plugin marketplace add /path/to/ctac-fly
/plugin install ctac-fly@ctac-fly
```

## Prerequisites

- `ctac` on PATH (see the ctac repo for install).
- z3 on PATH for `ctac smt --run` and manual runs over
  `ctac rw-valid` output. If z3 is not on PATH, the skill instructs
  the agent to use `ctac smt --run --z3-path <path>` or to invoke a
  specific z3 binary directly — it will **not** modify PATH on the
  user's behalf.

## Scope

Internal tool for Certora devs debugging at the TAC level. Assumes
familiarity with `.tac` / `.sbf.json`, DSA, bytemap capabilities,
and SMT-LIB. Not a tutorial.

## License

MIT. See `LICENSE`.
