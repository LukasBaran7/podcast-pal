# 01 — Target Architecture

## 1. The shape of the new system

```
  Overcast (overcast.fm)
        │  cookie auth (auth.json) — password never re-sent
        ▼
  ┌─────────────────────────────────────────────────────────┐
  │ INGESTION   overcast-to-sqlite  (vendored dependency)    │
  │   save → extend → transcripts → chapters  (= `all`)      │
  └───────────────────────────┬─────────────────────────────┘
                              │ writes
                              ▼
  ┌─────────────────────────────────────────────────────────┐
  │ CANONICAL ARCHIVE   overcast.db (SQLite)   + transcripts/ │
  │   feeds, episodes, playlists,                            │
  │   feeds_extended, episodes_extended, chapters,          │
  │   episodes_played / _starred / _deleted (views), FTS5   │
  └───────────┬───────────────────────────────┬─────────────┘
              │ project "listened" subset      │ read transcripts + metadata
              ▼                                ▼
  ┌────────────────────────┐      ┌──────────────────────────────────┐
  │ BRIDGE  sqlite→mongo   │      │ KNOWLEDGE LAYER  (Phase 3)        │
  │  idempotent upserts,   │      │  chunk → embed → vector store     │
  │  preserves doc shape   │      │  Claude summaries / insights / RAG│
  └───────────┬────────────┘      └───────────────┬──────────────────┘
              │ pymongo                            │ writes insights
              ▼                                    ▼
  ┌─────────────────────────────────────────────────────────┐
  │ MongoDB:  listened (contract, unchanged)                │
  │           + insights / embeddings (new, additive)       │
  └───────────┬─────────────────────────────────────────────┘
              │ Motor
              ▼
  ┌────────────────────────┐      ┌─────────────────────────┐
  │ enlightener (FastAPI)  │─────▶│ enlightener-frontend    │
  │   UNCHANGED            │ HTTP │   UNCHANGED              │
  └────────────────────────┘      └─────────────────────────┘
```

Three new components, in dependency order:
1. **Ingestion** — `overcast-to-sqlite`, run as-is via its CLI.
2. **Bridge** — the only meaningful code *we* write for the MVP.
3. **Knowledge layer** — additive, Phase 3, doesn't touch the contract.

## 2. Component responsibilities

### Ingestion (zero custom code)
- Install `overcast-to-sqlite` as a pinned dependency.
- Auth once with `overcast-to-sqlite auth` → `auth.json` (cookie only).
- Each run: `overcast-to-sqlite all overcast.db` to refresh feeds, episodes,
  playlists, extended RSS, transcripts, and chapters. Add `-v` for logs.
- Output: `overcast.db` + a `transcripts/` directory of files referenced by
  the DB.

### Bridge (`sqlite → mongo`) — the core of the MVP
A single small Python module. Responsibilities:
- Open `overcast.db` read-only (`sqlite3`).
- Select the **listened** subset (episodes with `played = 1`, or progress past
  a threshold — match the existing `episodes_played` view).
- Group episodes by feed, build podcast documents in the **exact contract
  shape** (see [03-schema-mapping.md](./03-schema-mapping.md)).
- Pull `summary` from `episodes_extended` (real show notes) instead of the old
  HTML-meta regex.
- **Idempotent upsert** into Mongo keyed on `(podcast_title, source)`, merging
  episodes by `overcast_id` — same merge semantics enlightener already expects.
- Be safe to run repeatedly and to backfill the full history on first run.

Design rule: the bridge is *pure projection*. It reads SQLite, writes Mongo,
holds no state of its own. If Mongo is wiped, one run rebuilds it from the
archive.

### Knowledge layer (Phase 3 — see doc 04)
- Reads transcripts + metadata from SQLite.
- Produces embeddings and Claude-generated insight, written to **new** Mongo
  collections (`insights`, `embeddings`) — never mutating `listened`.

## 3. Technology choices (and the reasoning)

| Concern | Choice | Why |
|---------|--------|-----|
| Language | **Python** | Both existing repos are Python; `overcast-to-sqlite` is Python; team familiarity |
| Ingestion | **`overcast-to-sqlite`** (pinned) | Full-fidelity capture, actively maintained, Apache-2.0; we stop owning a scraper |
| Canonical store | **SQLite** (`overcast.db`) | Single-file, zero-ops, exactly what the tool produces; trivially queryable; pairs with Datasette |
| Bridge DB driver | **`pymongo`** (sync) | The bridge is a batch job; no need for async. enlightener keeps Motor |
| Packaging | **`uv`** | `overcast-to-sqlite` uses it; fast, reproducible |
| Orchestration | **Render Cron Job** (primary) | Mongo + enlightener already on Render; one platform; persistent disk solves SQLite durability |
| Orchestration (fallback) | **GitHub Actions** | Zero new infra; needs DB persistence (object storage / data branch) |
| Insight LLM | **Claude** (latest) | Best-in-class synthesis; see model split in doc 04 |
| Embeddings | **Voyage AI** (or OpenAI) | Anthropic doesn't ship an embeddings API; Voyage is the Anthropic-recommended pairing |
| Vector store | **MongoDB Atlas Vector Search** (if on Atlas) | You already run Mongo — no new datastore; otherwise `sqlite-vec` keeps it in the archive |

## 4. Where it runs — durability is the deciding factor

SQLite is a file, so the only real hosting question is **"where does
`overcast.db` live between runs?"**

**Recommended: Render Cron Job + Persistent Disk.**
- Mongo, enlightener, and the frontend are already on Render — consolidate.
- A Render Cron Job mounts a small persistent disk holding `overcast.db`,
  `auth.json`, and `transcripts/`.
- Each run: `overcast-to-sqlite all` → bridge → done. Disk persists between
  runs, so the archive grows naturally.
- Secrets (`auth.json` contents, `MONGODB_*`) via Render env vars.

**Fallback: GitHub Actions** (keep the existing cron muscle memory).
- Ephemeral FS means you must restore/persist the DB each run. Options, simplest
  first: (a) back `overcast.db` to object storage (Cloudflare R2 / S3) at start
  and end; (b) commit it to a dedicated `data` branch (fine at personal scale,
  but the binary grows the repo); (c) `actions/cache` (best-effort, can evict).
- Choose this only if you want zero new infra and accept the persistence chore.

> Decision needed from you: **Render Cron Job** (durable, one platform) vs
> **GitHub Actions + object storage** (free, slightly more plumbing). The plan
> in doc 02 is written to work either way; the only difference is the "where
> does the DB persist" step.

## 5. Repository strategy

You said you're happy to create a new repo. Recommended:

- **Create a new repo `podcast-archive`** (or `overcast-archive`) that owns:
  ingestion config, the bridge, the scheduled job, and later the knowledge
  layer. Clean slate, no legacy scraper baggage.
- **Archive `podcast-pal`** (mark read-only) once the bridge is verified at
  parity. Keep these design docs there as the record of why.
- `enlightener` and `enlightener-frontend` stay exactly as they are.

Alternative (less moving parts now): **repurpose `podcast-pal` in place** —
delete the scraper, add the bridge, rename later. Fine if you'd rather not
spin up a new repo today. Either way, the architecture above is identical.

## 6. Cutover strategy (zero-downtime)

1. Stand up ingestion + bridge writing to a **staging** Mongo collection
   (e.g. `listened_v2`).
2. Run the old PodcastPal job and the new bridge in parallel for a few days.
3. Diff `listened` vs `listened_v2` for the recent window — confirm
   `/podcasts/latest` would return equivalent results (point enlightener at
   `listened_v2` in a preview env if easy).
4. Flip: have the bridge write to the real `listened` collection; disable the
   PodcastPal cron.
5. Backfill: one full bridge run projects the entire archived history into
   Mongo (now you have *all* listened episodes, not just 7 days).
