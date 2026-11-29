# Changelog

All notable changes are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions are CalVer `YYYY.M.N`. Releases before `2026.11.0` were tagged `v0.1.0+<commit>` on every push; their notes are on the GitHub releases page.

## [Unreleased]

## [2026.11.0] - 2026-11-29

### Changed
- Versions are CalVer `YYYY.M.N`; a release is a pushed tag that matches `Cargo.toml` and this changelog, no longer every push to `master`.
- Follows manifest v2026.11.3: `AGENTS.md` lists deviations by rule ID; `SECURITY.md`, `AIRGAP.md`, `THIRD-PARTY-LICENSES` and `deny.toml` added.
- CI actions are pinned to commit SHAs; CI runs cargo-deny and oc-check.
- Dependencies updated within their semver ranges, which clears the open RustSec advisories for rustls and related crates.

### Removed
- Built specs and plans under `docs/superpowers/`; they stay readable in history.
