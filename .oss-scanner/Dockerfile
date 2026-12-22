# Build environment for Anthropic's OSS Scanner (https://red.anthropic.com/oss-scanner/).
# The scanner builds this with the repository root as build context, then runs
# everything after it with no network access. So this file fetches every
# toolchain, crate and test-runner binary that the tests need.
#
# Build and test it locally:
#   docker build -f .oss-scanner/Dockerfile -t wasm-streams-oss-scanner .
#   docker run --rm -it --network none wasm-streams-oss-scanner
FROM rust:1-bookworm

ARG NODE_MAJOR=26
ARG WASM_PACK_VERSION=0.15.1

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git xz-utils chromium chromium-driver \
    && rm -rf /var/lib/apt/lists/*

# Node.js, for `wasm-pack test --node` (CI uses Node 26).
RUN cd /tmp \
    && curl -fsSLO "https://nodejs.org/dist/latest-v${NODE_MAJOR}.x/SHASUMS256.txt" \
    && file="$(grep -o "node-v${NODE_MAJOR}\.[0-9.]*-linux-x64\.tar\.xz" SHASUMS256.txt | head -n1)" \
    && curl -fsSLO "https://nodejs.org/dist/latest-v${NODE_MAJOR}.x/${file}" \
    && grep " ${file}\$" SHASUMS256.txt | sha256sum -c - \
    && tar -xJf "${file}" -C /usr/local --strip-components=1 --no-same-owner \
    && rm -f "${file}" SHASUMS256.txt \
    && node --version

# Rust: stable with the wasm target, plus rust-src for -Zbuild-std panic=unwind tests on nightly.
RUN rustup target add wasm32-unknown-unknown \
    && rustup toolchain install nightly --profile minimal \
         --target wasm32-unknown-unknown --component rust-src

# wasm-pack, the test driver.
RUN curl -fsSL "https://github.com/wasm-bindgen/wasm-pack/releases/download/v${WASM_PACK_VERSION}/wasm-pack-v${WASM_PACK_VERSION}-x86_64-unknown-linux-musl.tar.gz" \
      | tar -xz -C /usr/local/bin --strip-components=1 --wildcards '*/wasm-pack' \
    && wasm-pack --version

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Fetch every crate (Cargo.lock is not committed, so this also resolves it),
# including the nested crate used by tests/duplicate_symbols.rs.
RUN cargo fetch \
    && cargo fetch --manifest-path tests/duplicate-symbols/Cargo.toml

# Build the library and tests for both the wasm target and the host target.
RUN cargo build --target wasm32-unknown-unknown --all-targets \
    && cargo build --target x86_64-unknown-linux-gnu --all-targets \
    && cargo build --target wasm32-unknown-unknown --manifest-path tests/duplicate-symbols/Cargo.toml \
    && cargo +nightly build --target wasm32-unknown-unknown -Zbuild-std

# The wasm-bindgen CLI must match the wasm-bindgen version in Cargo.lock.
# wasm-pack would otherwise download it on first use, so fetch it now and put it
# on PATH, where wasm-pack picks it up.
RUN version="$(cargo metadata --format-version 1 --filter-platform wasm32-unknown-unknown \
      | python3 -c 'import json,sys; print(next(p["version"] for p in json.load(sys.stdin)["packages"] if p["name"] == "wasm-bindgen"))')" \
    && curl -fsSL "https://github.com/wasm-bindgen/wasm-bindgen/releases/download/${version}/wasm-bindgen-${version}-x86_64-unknown-linux-musl.tar.gz" \
      | tar -xz -C /usr/local/bin --strip-components=1 --wildcards '*/wasm-bindgen*' \
    && wasm-bindgen --version

# From here on, everything must work without network.
ENV CARGO_NET_OFFLINE=true \
    CHROMEDRIVER=/usr/bin/chromedriver

# Run the tests so you know the image works. A failing test does not fail the image build.
RUN (cargo test --target x86_64-unknown-linux-gnu \
      || echo "WARNING: native cargo test reported failures") \
    && (wasm-pack test --node \
      || echo "WARNING: wasm-pack test --node reported failures") \
    && (WASM_BINDGEN_USE_BROWSER=1 wasm-pack test --headless --chrome \
      || echo "WARNING: wasm-pack test --chrome reported failures")
