# Contributing

Before submitting changes, run:

```bash
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

Keep changes small and do not add dependencies or abstractions without a proven need. Architectural decisions are recorded in `docs/adr/`. The maintainer reviews every external pull request before merging it.
