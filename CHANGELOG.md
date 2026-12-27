# Changelog

All notable changes to `bitmunk-ai/website` are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.1] - 2026-12-27

### Changed
- Hid `llms.txt` links in the hero and footer from Human mode using `data-mode-only="agent"` while keeping `GET /llms.txt` live for agents.
- Upgraded `acorn.bm` and `acorn.lock.json` to Bitmunk `0.6.1` and `bm_web_kit` `0.6.0` (with arcade game helpers extracted into `bm_web_game` `0.1.0`).
- Updated `/health`, `/api/runtime`, `/llms.txt`, the architecture build trace, and embedded Acorn catalog core toolchain entries to `0.6.1`.

### Added
- Added `bm_web_game` `0.1.0` to the embedded Acorn catalog (`src/acorn_catalog.bm`).

## [0.6.0] - 2026-12-27

### Changed
- Extracted `bitmunk-ai/website` from the `bitmunk-ai/bitmunk` monorepo into its own standalone repository with independent SemVer and CI.
- Upgraded `acorn.bm` and `acorn.lock.json` to fetch `bm_json` `0.1.1` and `bm_web_kit` `0.5.1` remotely from `github.com/bitmunk-ai/acorns` release tarballs verified by SHA-256 Merkle digests.
- Updated engine provenance in `/health` and `/api/runtime` (`src/router.bm`), `/llms.txt` (`src/page_html.bm`), and the architecture build trace (`src/page_sections.bm`) to Bitmunk `0.6.0`.
- Updated the embedded Acorn catalog (`src/acorn_catalog.bm`) to reflect core toolchain `0.6.0`, `bm_web_kit` `0.5.1`, and `github.com/bitmunk-ai/acorns` package metadata.

### Added
- Standalone `.gitignore`, `.github/workflows/ci.yml`, `AGENTS.md`, `CHANGELOG.md`, and `README.md`.
