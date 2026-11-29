# AGENTS.md

effractor is a security architecture analysis workbench (fault trees, attack trees, risk quantification) whose solver runs in the browser as WebAssembly, for analysts and students.

## Rules

This app follows the overcuriousity dev manifest **v2026.11.3**:
https://github.com/overcuriousity/overcuriousity-dev-manifest/tree/v2026.11.3/manifest

- Language: rust (solver, server, wasm) and browser JavaScript (vanilla ES modules). Kind: web. Profile: workbench.
- Read the manifest files in number order before changing UI, security or ops.
- Before declaring work done, run `manifest/99-review-checklist.md` and `oc-check .`.
- Then read, in this order: `CONTRIBUTING.md` (how work lands), `ROADMAP.md` (what is left; delete an item in the change that completes it), `docs/HANDOFF.md` (where things stand and how UI work is verified: the owner looks; do not drive their browser).
- `'wasm-unsafe-eval'` in the CSP is allowed for the WebAssembly solver (SEC-06).

## Deviations

| Rule | Deviation | Why | Status |
|---|---|---|---|
| STK table | Pages are rendered client-side from vanilla modules; no htmx or SSE. | The solver and the model live in the browser. Owner decision. | accepted |
| STK table | rusqlite in `effractor-accounts` instead of sqlx. | Existing code. | accepted |
| COD-06 | Configuration by CLI flags, no TOML file or `config.example.toml`. | Not aligned yet. | planned |
| STK table | No OpenAPI or MCP. | Not built. | accepted |
| STK-11 | `unwrap_used` and `expect_used` not denied; about 57 `unwrap()` outside tests. | Not cleaned up yet. | planned |
| VIS-13 | Inter instead of Atkinson Hyperlegible Next. | Re-skin pending. | planned |
| VIS-16 | Text below 12 px in places (`assets/css/20-workspace.css`, `30-graph.css`). | Re-skin pending. | planned |
| VIS-06 | A few literal `rgb()` colours (`50-editor.css`, a shadow in `20-workspace.css`). | Re-skin pending. | planned |
| SEC-01 | CSP lacks `manifest-src`; no `Cross-Origin-Opener-Policy`. | Not aligned yet. | planned |
| SEC-17 | Vendored ELK (`assets/vendor/elk/`) is EPL-2.0, not on the licence list. | Owner to decide. | planned |
| COD-11 | `docs/HANDOFF.md` and the acceptance records are agent hand-off documents kept in the repo. | Owner to decide. | planned |
| OPS-06, OPS-09 | Releases are static binaries plus `SHA256SUMS`, without the offline bundle or `install.sh --archive`. | Not built yet. | planned |

## Commands

- `npm test`
- `cargo test --workspace`
- `cargo fmt --all --check`
- `cargo clippy --workspace --all-targets -- -D warnings`
- `cargo deny check`
- `node scripts/check-roadmap.js`
- `scripts/build-wasm.sh` must have run once for the server tests.
