# RevLens — Claude Code Project Instructions

## What this project is
End-to-end revenue intelligence platform for a fictional PLG SaaS ("NotionClone").
Unifies product telemetry + CRM (HubSpot-shaped) + billing (Stripe-shaped) into
dbt-modeled marts enabling closed-loop revenue attribution, with identity
resolution, event contracts, data quality, Dagster orchestration, a Redpanda
streaming path, and two AI features (NL->SQL copilot, DQ triage agent).

## Architecture principles — do not violate
1. **Contract-first telemetry**: every event validates against `contracts/*.schema.json`.
   Invalid events go to a dead-letter table with the validation error. Never drop silently.
2. **Identity resolution lives in dbt**, not ingestion. Raw events keep anonymous_id/user_id
   as-is; stitching happens in `dbt/revlens/models/identity/`.
3. **Medallion layering**: `raw` (as-landed) → `staging` (typed, deduped, 1:1 with
   sources) → `identity` → `marts` (business logic). No mart reads raw directly.
4. **Idempotent loads**: batch loads are full-refresh (`CREATE OR REPLACE`); the streaming
   consumer is append-only and at-least-once, so duplicates are possible in `raw` and are
   removed in `stg_events` (dedup on `event_id`). Nothing downstream of staging may
   double-count on a re-run.
5. **DuckDB is the only supported warehouse today.** Models use DuckDB-specific SQL
   (JSON `->>` operators, `date_diff`, `read_json_auto`). Snowflake is a goal, not a
   current property: `profiles.yml.example` sketches a target but nothing runs on it.
   When porting, put warehouse-specific SQL behind dispatch macros in `macros/`
   (the directory does not exist yet).
6. **Docs are load-bearing**: every model and column gets a description — the AI copilot
   builds its semantic context from dbt docs (`ai/semantic_context.py`). An undocumented
   mart column is a copilot accuracy regression; re-run the evals after changing docs.
7. **AI proposes, human disposes**: the copilot is SELECT-only over the marts whitelist
   (`ALLOWED_MODELS`) on a read-only connection; the triage agent only writes issue drafts.
   Neither may gain write access to models or data.

## Repo layout
- `data_simulator/` — generates the world. Deterministic via --seed. Don't "fix" the chaos
  (late events, dupes, malformed, CRM domain typos) — it's intentional DQ test material.
- `contracts/` — JSON Schema event contracts. Versioned. Breaking change = new major version file.
- `ingestion/` — batch loader (NDJSON → DuckDB `raw`), streaming producer/consumer
  (Redpanda), and the contract validator.
- `dbt/revlens/` — the dbt project: `models/staging/`, `models/identity/`, `models/marts/`.
- `orchestration/` — Dagster asset graph (simulator → bronze → dbt) and the daily schedule.
- `ai/` — copilot, semantic context builder, triage agent, golden-set evals.
- `docs/` — architecture diagram and phase plan.
- `sample_data/` — generated output (gitignored; regenerate with `make data`).

## Conventions
- Python 3.11+, type hints, no pandas in ingestion hot paths (use warehouse COPY/INSERT).
- dbt: staging models `stg_<source>__<object>`, marts `fct_`/`dim_`, tests on every PK.
- The DuckDB file is single-writer: open connections sequentially, close before the next
  one opens, and resolve the path from `REVLENS_DB_PATH` (absolute) rather than cwd.
- Before considering a change done:
  - `make data && make validate` (simulator + contract gate)
  - `cd dbt/revlens && dbt build` (models + data tests)
  - `python ai/run_evals.py --backend echo` (copilot plumbing; must score 100%)
  - after any prompt or dbt-docs change: `python ai/run_evals.py` against a real model
- Secrets via env vars only (`ANTHROPIC_API_KEY`), never committed.
- Never commit generated artifacts: `*.duckdb`, `sample_data/`, dbt `target/` and `logs/`,
  `ai/triage_out/`.

## Known gaps (good next work)
- No Python unit tests (guardrails in `ai/copilot.py`, the eval grader, the stream consumer).
- CI runs the Dagster materialization and the contract gate only; the echo evals are not
  wired in yet.
- `ingestion/stream_consumer.py`, `ai/semantic_context.py` and `orchestration/definitions.py`
  build the DB path from the repo root instead of reading `REVLENS_DB_PATH`.
- One golden-set question (`unattributed_accounts`) still fails; see README.

## Phase status
- [x] Phase 1: scaffold + simulator + contracts
- [x] Phase 2: dbt staging + identity resolution + core marts
- [x] Phase 3: Dagster orchestration + Redpanda streaming path
- [x] Phase 4: AI copilot ("Chat with RevLens") — semantic layer + evals
- [x] Phase 5: AI DQ triage agent
