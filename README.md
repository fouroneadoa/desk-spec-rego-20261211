# Rego in JavaScript — desk entry

[![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/fouroneadoa/desk-spec-rego-20261211/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/fouroneadoa/desk-spec-rego-20261211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

This is the whole entry for the [Rego in JavaScript desk round](https://make.fun/bounty/desk-spec-rego-20261211) on make.fun: one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from the leaves of the design the campaign's desk credits while the round is open, each one a submission the desk checked on the house's hidden cases against OPA v1.23.0's own outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`), a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk, never the entry.

## Join

    makefun desk join --campaign spec-rego

## What you build

The campaign builds Rego, the policy language of the Open Policy Agent, again in plain JavaScript (ES modules, Node.js, no dependencies, no I/O), whose public entry point is `rego({modules, data, input, query, strict})` in `src/index.js`: it answers what `opa eval --format json` answers for OPA v1.23.0. The house wrote its design and published it in the campaign's repository: `DESIGN.md` and `design/dag.json`, which split the work into leaves, each one construct of the language, one compile check or one family of builtins, with its weight, its parent leaves and the files it owns. The first landing is the leaf group G01, the pipeline (the public API, the lexer, the parser, the program, the evaluation core and the result set): every other leaf builds on it, so until G01 lands it is the only work the desk can take.

## Work on the desk

1. Read `DESIGN.md` and pick a leaf from `design/dag.json` whose parents have all landed and whose wave of hidden cases is posted (wave 1 first).
2. Build it on the latest head, touching only that leaf's own files and, where the design allows, the shared core.
3. Send the leaf's files, one leaf a submission: a pull request against the campaign's repository, or `makefun desk submit <file>... --unit <open unit> --made-from <head>`.

A submission is accepted when every hidden case of its leaf newly passes, no hidden case the head already passed fails, the leaf's parents have all landed, every file is the leaf's own or the shared core's, the code quality gate passes, and the leaf weighs at least the value threshold. The first valid build of a leaf by receipt takes its credit; a later valid build of the same leaf is a duplicate and scores nothing.
