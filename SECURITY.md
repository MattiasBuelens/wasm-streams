# Security policy

## Supported versions

Security fixes are released for the latest published version of
[`wasm-streams`](https://crates.io/crates/wasm-streams) only.

## Reporting a vulnerability

Please do not report security issues in public GitHub issues.

Report them privately, either through
[GitHub private vulnerability reporting](https://github.com/MattiasBuelens/wasm-streams/security/advisories/new)
or by email to the maintainer, Mattias Buelens, at mattias@buelens.com.

Please include the affected version, the API involved, and a reproducer
(ideally a `#[wasm_bindgen_test]` test). You can expect an initial response
within a week.

## Automated scanning

This repository is enrolled in Anthropic's
[OSS Scanner](https://red.anthropic.com/oss-scanner/). Its configuration lives
in [`.oss-scanner/`](.oss-scanner/).
