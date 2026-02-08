---
name: changelog-generator-that-reads-git-histo-facag5094
description: Generate a structured implementation brief for: A changelog generator that reads git history between two tags and produces a for
version: 0.1.0
license: Apache-2.0
---

# changelog-generator-that-reads-git-histo-facag5094

## Purpose

Produce an implementation brief derived from the target idea prompt.

## Contract Source

See `tests/cases.md`.

## Behavior Guarantees

- Supports `brief` and `detailed` modes.
- Supports `markdown` and `json` output.
- Emits usage errors for invalid mode/format values.

## CLI Reference

- `--mode brief|detailed`
- `--format markdown|json`
- `--topic <text>`
- `--context <text>`

Exit codes:

- `0` success
- `2` usage/validation errors

## Validation Flow

Run:

```bash
./scripts/test.sh
```
