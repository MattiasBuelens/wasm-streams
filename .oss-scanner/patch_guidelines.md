# How we would like patches made

## Size and scope of a fix
- As narrow as possible: fix the root cause, no unrelated refactoring.
- Keep the public API and the minimum supported Rust version (`rust-version`
  in `Cargo.toml`) unchanged unless the fix needs otherwise; say so if it does.
- Do not add `unsafe` code or new dependencies.

## Code style
- Format with `cargo fmt`; must pass
  `cargo clippy --target=wasm32-unknown-unknown` without new warnings.
- Comments only where the code is not obvious, e.g. explaining a Streams spec
  step or why a JS call can re-enter.

## Tests
- Add a regression test to the matching file in `tests/tests/` (JS helpers go
  in `tests/js/`). It must pass with `wasm-pack test --node` and in a browser.

## Branch and commit message
- Against `main`. Add a Changie fragment in `.changes/unreleased/`
  (`changie new`) describing the user-visible change; see `CONTRIBUTING.md`.
