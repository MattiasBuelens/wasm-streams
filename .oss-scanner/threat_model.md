# Threat model

## What this project does and where untrusted input enters

wasm-streams is a small Rust library (no `unsafe` code) that bridges the
[Streams API](https://streams.spec.whatwg.org/) in JavaScript and the
`futures` traits in Rust, using wasm-bindgen. It runs inside a WebAssembly
module in a browser, Node.js, Deno, or an edge runtime such as Cloudflare
Workers. It is a dependency of, among others, `reqwest` (wasm target),
`server_fn`/Leptos, Dioxus and `worker` (Cloudflare Workers), where it carries
HTTP request and response bodies.

It converts in both directions:
- JS `ReadableStream` → Rust `Stream`, `AsyncRead`, default reader, BYOB reader
  (`src/readable/`).
- Rust `Stream`/`AsyncRead` → JS `ReadableStream`, including readable byte
  streams that answer BYOB requests (`into_underlying_source.rs`,
  `into_underlying_byte_source.rs`).
- JS `WritableStream` ↔ Rust `Sink`/`AsyncWrite` (`src/writable/`), and
  `TransformStream` (`src/transform/`).

Treat as untrusted:
- The **contents and sizes** of chunks flowing through any stream (for example
  a `fetch()` response body from an attacker-controlled server). Chunks that
  are not the expected type (e.g. not a `Uint8Array` in a byte-oriented API)
  are part of this.
- The **behavior of JS stream objects** handed to wasm-streams when they come
  from code the Rust application does not control: custom underlying
  sources/sinks, streams that error, close, cancel or release locks at
  unexpected moments, BYOB requests with unusual views (zero-length, offset,
  detached or transferred buffers), and re-entrant calls from JS while a Rust
  future is pending.

Trusted: the Rust application code that uses the library, the JS engine, and
wasm-bindgen itself.

## Components that matter most / least

Most important:
- Byte stream and BYOB handling (`byob_reader.rs`,
  `into_underlying_byte_source.rs`, `into_async_read.rs`,
  `into_async_write.rs`): buffer lengths, offsets, copying between JS
  `ArrayBuffer`s and WebAssembly memory, and memory growth invalidating views.
- Lock, cancel, abort and drop handling across the JS/Rust boundary, where a
  bug can leave a stream locked forever, leak closures, or lose or duplicate
  data.
- Panic safety: anything that panics or traps on untrusted input. With
  `panic=abort` (the wasm default) a panic kills the whole instance.

Less important but in scope: `src/queuing_strategy/`, `pipe_options.rs`,
`src/util.rs`.

Out of scope: `tests/`, `examples/`, CI configuration, and bugs in
dependencies (wasm-bindgen, js-sys, web-sys, futures) unless wasm-streams
uses them incorrectly.

## How to exercise it

- `wasm-pack test --node` runs the full suite (`tests/web.rs`) in Node.js.
  `WASM_BINDGEN_USE_BROWSER=1 wasm-pack test --headless --chrome` runs it in
  Chromium. The image has both prepared.
- `cargo test --target x86_64-unknown-linux-gnu` runs native unit tests and the
  duplicate-symbols regression test.
- `tests/js/*.js` hold JS helpers the tests call to build hostile or unusual
  streams; adding a new helper there is the easiest way to write a PoC.
- `tests/tests/fetch_as_stream.rs` fetches a URL from the internet and always
  fails without network. Ignore that failure.
- For `panic=unwind` behavior: `cargo +nightly ... -Zbuild-std` with
  `RUSTFLAGS=-Cpanic=unwind` (see `.github/workflows/ci.yml`).

## How we rate severity

Everything runs inside the WebAssembly sandbox, and the library has no
`unsafe` code, so we do not expect host memory corruption.
- Critical: reading or writing memory outside the intended buffer in a way
  that leaks or corrupts other application data in the wasm instance, reached
  from untrusted stream data alone.
- High: untrusted stream data or a hostile JS stream causes silent data
  corruption (wrong, reordered, duplicated or dropped bytes) that the
  application cannot detect.
- Medium: a panic, trap, infinite loop, or unbounded memory growth reachable
  from untrusted stream data alone (denial of service of the instance).
- Low: the same, but it needs a hostile JS stream object rather than just
  hostile data; resource leaks (closures, locks) on error or drop paths.
- A bug that needs the Rust application itself to misuse the API is at most
  low, and usually just a bug, not a vulnerability.

## Anything to leave alone

- Do not report behavior that the docs (`README.md`, rustdoc) describe as
  intended, such as how locks are released when a reader or writer is
  dropped, as a vulnerability.
- Do not report that the library is "unmaintained" or that dependencies are
  outdated; the MSRV is deliberate.
