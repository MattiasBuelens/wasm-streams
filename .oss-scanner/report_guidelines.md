# How we would like reports written

## Layout and length
- Short: aim for under one page, with these sections in this order:
  Summary, Impact, Affected API and versions, Reproduction, Suggested fix.

## What every report should state
- The public wasm-streams API that reaches the faulty code (e.g.
  `ReadableStream::into_async_read`), and whether it needs hostile stream data,
  a hostile JS stream object, or misuse by the Rust application.
- The runtime it was reproduced in (Node.js, Chromium) and whether it depends
  on `panic=abort` or `panic=unwind`.
- A reproducer as a `#[wasm_bindgen_test]` that fits in `tests/tests/`, with
  any JS helper it needs, runnable with `wasm-pack test --node`.

## Style
- Plain Markdown, one root cause per report.
- Start the title with the module, e.g. "readable/byob_reader: ...".
