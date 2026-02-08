# changelog-generator-that-reads-git-histo-facag5094

Quickstart:

```bash
./scripts/run.sh --mode brief
```

Expected output starts with:

```text
## Idea Summary
```

Failure example:

```bash
./scripts/run.sh --mode invalid
```

Expected error:

```text
Invalid mode: invalid
```

See `tests/cases.md` and `examples/quickstart.md`.
