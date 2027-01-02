# bitmunk-ai/website

Official website and interactive compiler workbench for [Bitmunk](https://github.com/bitmunk-ai/bitmunk), served live by a static musl `FROM scratch` Bitmunk binary at **https://bitmunk.ai**.

## Ecosystem Repositories

- **Core compiler, Acorn CLI, verifier, `bmdock`:** [`bitmunk-ai/bitmunk`](https://github.com/bitmunk-ai/bitmunk)
- **Official Acorn packages & showcase examples:** [`bitmunk-ai/acorns`](https://github.com/bitmunk-ai/acorns)
- **Acorn Registry (`acorns.bitmunk.ai`):** [`bitmunk-ai/registry`](https://github.com/bitmunk-ai/registry)
- **Website (`bitmunk.ai`):** [`bitmunk-ai/website`](https://github.com/bitmunk-ai/website)

## Install Bitmunk & Verify Locally

```sh
curl -fsSL https://github.com/bitmunk-ai/bitmunk/releases/latest/download/install.sh | sh
export PATH="$HOME/.bitmunk/bin:$PATH"

acorn install . --json
acorn verify . --json
acorn test . --json
```

## Live Pages & Endpoints

### Pages
- `GET /` — Dual-mode (Humans / Agents) builder-first homepage, 1-prompt Quick Start, proof strip, interactive workbench, and Manifesto
- `GET /compare` — Side-by-side comparison vs. Blood (Anomaly/OpenCode), Rattle (Anthropic), Python/JS, Go/Rust, and container footprint bars
- `GET /benchmarks` — 6-language interactive throughput, tail latency, memory, and LLM token benchmarks
- `GET /under-the-hood` — 6 language pillars, 3-layer security & TCB, `Stage 2 == 3` self-hosting trace, and CLI/HTTP API reference
- `GET /llms.txt` — Machine-readable index for coding agents (`Cache-Control: public, max-age=60, s-maxage=0`)
- `GET /skill.md` — Tracked `302` redirect (`Cache-Control: no-store`) to canonical `SKILL.md`
- `GET /install.sh` — Tracked `302` redirect (`Cache-Control: no-store`) to the latest Bitmunk installer

### Analytics Proxy & Telemetry
- `GET /a/s.js` — First-party Umami tracker script proxy (proxies `<UMAMI_UPSTREAM>/script.js` with 1h cache when `UMAMI_WEBSITE_ID` is set; returns `404` when unset)
- `POST /a/api/send` — First-party Umami event beacon proxy (`Cache-Control: no-store`, forwards `User-Agent`, `X-Forwarded-For`, `Accept-Language`, and `X-Umami-Cache`; returns `204` when unset or on upstream failure)
- **Environment variables:**
  - `UMAMI_WEBSITE_ID` — Optional Umami website UUID. When unset or empty, script injection and proxy routes stay cleanly dormant.
  - `UMAMI_UPSTREAM` — Optional Umami upstream base URL (default: `https://cloud.umami.is`).
  - `UMAMI_SERVER_EVENTS` — Optional (`1`/`true`) to also forward server-side `/llms.txt`, `/skill.md`, and `/install.sh` hits to Umami `/api/send` with graceful fallback.
- **Structured Agent Logs (Google Cloud Logging):** HTML pages, funnel routes (`/llms.txt`, `/skill.md`, `/install.sh`), and `/api/demo/*` & `/api/acorn/*` endpoints emit single-line JSON telemetry to stdout (`log_type: "bitmunk_telemetry"`, `event`, `path`, `status`, `caller_class`, `agent_family`, `mode`, `has_sec_fetch`, `country`, `accept_kind`, `ua_prefix`) with zero secrets or query-string leakage.

### API & Health
- `GET /health` & `GET /healthz` — Liveness probe (`"engine":"Bitmunk 0.6.1"`)
- `GET /api/runtime` — Runtime provenance, Decimal proof, and capability summary
- `POST /api/demo/check` — 10-gate static analyzer demo (JSON or `?format=html`)
- `POST /api/demo/triage` — Validated AI triage demo (JSON or `?format=html`)
- `GET /api/acorn/packages` & `GET /api/acorn/package` — Embedded Acorn catalog explorer
- `POST /api/acorn/verify` — Capability ceiling and Merkle hash verifier

## Build & Deploy (`bmdock` + Cloud Run)

```sh
SHA="$(git rev-parse --short HEAD)"
IMG="us-east1-docker.pkg.dev/elite-lantern-1g33w/bitmunk/bitmunk-site:${SHA}"
BMDOCK_TOKEN="$(gcloud auth print-access-token --quiet)" \
  bitmunk build . --release --static --docker --push -t "$IMG"
gcloud run deploy bitmunk-ai \
  --image="$IMG" \
  --project=elite-lantern-1g33w \
  --billing-project=elite-lantern-1g33w \
  --region=us-east1 \
  --allow-unauthenticated \
  --quiet
```

See [`AGENTS.md`](AGENTS.md) for contributor conventions and [`CHANGELOG.md`](CHANGELOG.md) for release history.
