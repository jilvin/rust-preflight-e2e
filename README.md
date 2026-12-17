# rust-preflight-e2e

End-to-end consumer verification repository for [`jilvin/rust-preflight`](https://github.com/jilvin/rust-preflight).

Tests remote cross-repo usage of:
- `.github/workflows/rust-ci.yml` (`workflow_call`)
- `lefthook-rust.yml` (`remotes:`)
- `.pre-commit-hooks.yaml` (`repo:`)

Triggered automatically on pushes to `main` in `jilvin/rust-preflight` via `trigger-e2e`.
