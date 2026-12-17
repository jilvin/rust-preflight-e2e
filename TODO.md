# TODO

- [ ] **Avoid hardcoding `v0.1.0-alpha.1` in CI** (`.github/workflows/e2e.yml`)
  - The tag is hardcoded in `rust-ci-tag` (`uses: ...@v0.1.0-alpha.1`) and in the `sed` replacements for `.pre-commit-config.yaml` and `lefthook.yml`. Parameterize or update this as new `rust-preflight` releases are cut.
- [ ] **Avoid mutating `lefthook.yml` in place during tag tests** (`.github/workflows/e2e.yml`)
  - Use a temporary config (e.g. via `LEFTHOOK_CONFIG`) instead of `sed -i` + `git checkout -- lefthook.yml` so local runs don't leave a dirty working tree if `lefthook run` fails.
- [ ] **Add trailing newline to `.github/workflows/e2e.yml`**
- [ ] **Add `#[must_use]` to `add` in `src/lib.rs`**
  - Satisfies `clippy::must_use_candidate` under `-W clippy::pedantic`.
- [ ] **Consider adding a `[lints]` table to `Cargo.toml`**
  - Optional, if you want E2E coverage of workspace/package lints configuration.
