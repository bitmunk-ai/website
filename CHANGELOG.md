# Changelog

All notable changes to `bitmunk-ai/website` are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.8.0] - 2027-01-02

### Added
- Added cookie-free, first-party proxied Umami Cloud analytics (`src/umami.bm`) configured via optional `UMAMI_WEBSITE_ID` (dormant when unset), optional `UMAMI_UPSTREAM` (defaults to `https://cloud.umami.is`), and opt-in `UMAMI_SERVER_EVENTS=1` server-side forwarding.
- Added first-party Umami proxy endpoints `GET /a/s.js` (cached 1h) and `POST /a/api/send` (`Cache-Control: no-store`, forwarding `User-Agent`, `X-Forwarded-For`, `Accept-Language`, and `X-Umami-Cache` with graceful error fallbacks).
- Added server-side AI agent & caller telemetry (`src/telemetry.bm`) classifying `User-Agent` families (`claude`, `openai`, `perplexity`, `google_ai`, `apple_ai`, `cursor_ide`, `curl`, `python`, `node`, `go`, `browser`, `bot`, `unknown`), `Accept`, `Sec-Fetch-Mode`/`Sec-Ch-Ua`, `?mode=`, and geo headers into single-line JSON logs on stdout for Google Cloud Logging across HTML pages, funnel routes, and `/api/demo/*` & `/api/acorn/*` calls.
- Added tracked funnel redirect routes `GET /skill.md` and `GET /install.sh` (`302 Found`, `Cache-Control: no-store`).
- Added guarded client-side custom Umami event tracking (`src/client_js.bm`) for `install_copied`, `mode_switched`, `workbench_run`, and `outbound_click`.

### Changed
- Updated Quick Start prompts, CLI snippets, `/llms.txt`, and Agents card links (`src/page_hero.bm`, `src/page_html.bm`, `src/page_sections.bm`) to point to `https://bitmunk.ai/skill.md` and `https://bitmunk.ai/install.sh`.
- Changed `GET /llms.txt` `Cache-Control` from `public, max-age=300, s-maxage=3600` to `public, max-age=60, s-maxage=0` so CDN caching does not hide repeat agent fetches from Cloud Run telemetry.
- Bumped asset cache-busting query strings (`/styles.css?v=0.8.0`, `/app.js?v=0.8.0`).

## [0.7.0] - 2026-12-29

### Added
- Split `bitmunk.ai` into a clean multi-page site with sticky top navigation across `/`, `/compare`, `/benchmarks`, and `/under-the-hood`.
- Added `/compare` (`src/page_compare.bm`) contrasting Bitmunk against AI-era languages Blood (Anomaly/OpenCode) and Rattle (Anthropic), alongside traditional languages (Python, JavaScript, Go, Rust) and container footprint bars.
- Added a 3-card plain-English proof strip (`#proof`) and live server provenance badge (`Served live by Bitmunk · ~3.5 MB · 0 OS packages`) on the homepage linking into `/benchmarks`, `/compare`, and `/under-the-hood`.

### Changed
- Rewrote the homepage hero and builder sections around vibe coders and builders: *"The language where 'make no mistakes' is baked in."* (*"Built for when machines write the code. Point your AI agent at one link — bugs caught, secrets protected, tests enforced."*) with a zero-effort 1-prompt Quick Start.
- Reframed the security section from code auditing to *"Mechanical trust from source to container"* and moved deep compiler pillars, architecture trace, and CLI/API tables onto `/under-the-hood`.
- Updated `/llms.txt` to index all four site routes and the Blood/Rattle comparison.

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
