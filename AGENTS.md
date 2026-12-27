# AGENTS.md — bitmunk-ai/website Instructions

This repository contains the official Bitmunk website and interactive compiler workbench served at `https://bitmunk.ai` (Cloud Run service `bitmunk-ai`, GCP project `elite-lantern-1g33w`, region `us-east1`).

## Mandatory Conventions

1. **Git Commit Identity**: Always author and commit as `David Tabachnikov <618947+nethunter@users.noreply.github.com>`, never `noreply@github.com`.
2. **Git Commit Messages (7 Rules)**: Blank line after subject, subject <= 50 chars, capitalized, imperative mood, no trailing period, body wrapped at 72 chars explaining *what* and *why* (no `feat:`/`fix:`/`M1` prefixes).
3. **Bitmunk `.bm` & `acorn.bm` Rules**:
   - Zero prose comments (`//` or `/* */`); use `@intent("...")` and `@desc("...")` attributes only.
   - Explicit `let` vs `var`, explicit `return` on non-`Unit` paths, explicit `yield` in multi-statement value blocks, and explicit `Map.new<Str, V>()`.
   - Mandatory non-tautological inline `test "..." { ... }` blocks covering every non-`main` function.
   - Architecture budgets: `max_file_lines: 500`, `max_file_ast_nodes: 3500`, `max_fn_lines: 100`, `max_clone_stmts: 8`.
4. **Independent Versioning & Changelog**:
   - Maintain SemVer in `acorn.bm`, engine provenance in `src/router.bm` (`/health` and `/api/runtime`), version copy in `src/page_html.bm` and `src/page_sections.bm`, and release notes in `CHANGELOG.md` (`## [X.Y.Z] - YYYY-MM-DD`).
   - Core toolchain lives in `bitmunk-ai/bitmunk` and Acorn packages (`bm_json`, `bm_web_kit`, `bm_odm`, `bm_base64`, `bm_nb3`) live in `bitmunk-ai/acorns` with independent SemVer releases.
   - Never run `make promote-stage0` for website or package updates.

## Verification & Deployment

```bash
acorn install . --json
acorn verify . --json
acorn test . --json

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
curl -fsSL https://bitmunk.ai/health
```
