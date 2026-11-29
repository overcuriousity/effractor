# Airgapped install

effractor is one static binary with the WebAssembly solver embedded, so it runs without network access.

## What to carry across

From the release page: `effractor-<target>` for your architecture and `SHA256SUMS`. Check them on the connected machine with `sha256sum -c SHA256SUMS --ignore-missing`.

## Install

```sh
install -m 0755 effractor-<target> ~/.local/bin/effractor
effractor --bind 127.0.0.1:8080
```

`install.sh` downloads from GitHub and has no offline mode yet.

## Update and rollback

Replace the binary; keep the previous one to roll back.

## TLS

effractor speaks plain HTTP. Put a reverse proxy in front with a certificate from a local CA or a self-signed one.

## Offline build

Vendor the dependencies on a connected machine (`cargo vendor`), copy the tree, and build with `cargo build --release --offline --locked` after `scripts/build-wasm.sh`.
