# 02 — Implementation Plan (step by step)

A phased build order. Each phase is independently shippable and leaves the
system working. Phases 0–2 are the MVP (swap ingestion, keep enlightener
running). Phase 3 is the "bigger plans" knowledge layer.

Effort markers are rough: 🟢 small (hours), 🟡 medium (a day-ish), 🔴 large
(multiple days).

---

## Phase 0 — Lock the contract (no code yet) 🟢

**Goal:** know exactly what we must reproduce before we change anything.

1. Confirm the **live collection name** enlightener reads (`db.listened`) and
   the connection string / database name in Render env.
2. Export 2–3 real documents from that collection. This is the golden sample
   the bridge output is diffed against.
3. Freeze the contract doc ([03-schema-mapping.md](./03-schema-mapping.md))
   against those real documents — especially `episode.title` vs
   `episode_title`, date formats, and which fields are optional.

**Done when:** you have real sample docs and a confirmed collection name.

---

## Phase 1 — Stand up ingestion 🟡

**Goal:** a real `overcast.db` with full history + transcripts, on a box where
it persists.

1. Create the new repo (`podcast-archive`) or a feature branch in `podcast-pal`.
2. Add `overcast-to-sqlite` as a pinned dependency (`uv add overcast-to-sqlite`).
3. Authenticate once: `overcast-to-sqlite auth` → commit the *mechanism*, never
   the resulting `auth.json` (it's a secret; store its contents as an env var /
   Render secret file).
4. First full pull: `overcast-to-sqlite all overcast.db -v`.
5. **Inspect reality:** run `.schema` on the produced DB and reconcile actual
   column names against doc 03. Pin the mapping to what's really there.
6. Sanity-check: row counts in `feeds`, `episodes`, `episodes_played`,
   `chapters`; confirm transcripts landed on disk.

**Done when:** `overcast.db` exists with your full listening history and the
schema is pinned in doc 03.

---

## Phase 2 — The bridge (MVP core) 🔴

**Goal:** `overcast.db` → Mongo `listened` in the exact contract shape, swappable
for PodcastPal with no enlightener change.

1. **Read layer:** open `overcast.db` read-only; query the listened subset
   (reuse the `episodes_played` view) joined to `feeds` and `episodes_extended`
   for show notes/artwork.
2. **Transform layer:** map rows → contract documents (doc 03). Group episodes
   by feed; coerce dates to the format enlightener expects; carry
   `duration`, `play_progress`, `last_played_at`.
3. **Write layer:** idempotent upsert keyed on `(podcast_title, source)`;
   merge episodes by `overcast_id` (mirror PodcastPal's existing `$push`-new
   semantics so re-runs don't duplicate).
4. **Parity test:** run the bridge into a **staging** collection
   (`listened_v2`); diff against the golden sample from Phase 0. Assert the
   recent window matches what PodcastPal produced.
5. **Parallel run:** let PodcastPal and the bridge run side by side for a few
   days (bridge → staging). Watch for drift.
6. **Cutover:** point the bridge at the real `listened` collection; disable the
   PodcastPal daily-sync workflow.
7. **Backfill:** one bridge run projects the *entire* archived history → Mongo.
   You now serve full listened history, not a 7-day window.

**Done when:** enlightener's `/podcasts/latest` is served from bridge-written
data, PodcastPal's cron is off, and history is fully backfilled.

---

## Phase 3 — Knowledge & insight layer (the bigger plans) 🔴

Additive only — new collections, never mutating `listened`. Full detail in
[04-future-knowledge-layer.md](./04-future-knowledge-layer.md). Build order:

1. **Transcript normalisation** 🟡 — parse transcript files referenced by the
   DB into clean, timestamped plain text.
2. **Per-episode insight** 🟡 — Claude generates a structured summary
   (TL;DR, key points, entities, themes, notable quotes) per episode →
   `insights` collection, keyed by `overcast_id`.
3. **Embeddings + semantic search** 🔴 — chunk transcripts, embed (Voyage),
   store vectors (Atlas Vector Search or `sqlite-vec`). Enables
   "find episodes about X."
4. **RAG — "ask my podcasts"** 🔴 — retrieve top chunks → Claude answers with
   citations back to episode + timestamp.
5. **Cross-episode synthesis** 🟡 — periodic Claude jobs that surface themes
   across weeks/months ("what you kept coming back to").
6. **Surface it** 🟡 — expose insights via a new enlightener endpoint; render
   in the frontend. Optional, when you want it user-facing.

**Done when:** you can semantically search your transcripts and get
Claude-generated insight per episode and across episodes.

---

## Cross-cutting (do alongside, not after)

- **Idempotency & re-runnability:** every job must be safe to run twice. The
  whole system should be rebuildable from `overcast.db` alone.
- **Secrets:** `auth.json` contents and `MONGODB_*` as platform secrets; never
  commit `auth.json` or `overcast.db`. Add both to `.gitignore`.
- **Observability:** log row counts in / docs out per run; alert on zero.
- **Scheduling:** start at the existing daily cadence; tighten only if needed.
  Respect Overcast rate limits (the old 429 handling lesson still applies).

## Suggested first PRs (small, reviewable)

1. `docs/option-a/*` (this dossier) — shared understanding. **← you are here**
2. Repo skeleton + pinned `overcast-to-sqlite` + ingestion script + `.gitignore`.
3. Bridge read+transform with a unit test against committed SQLite fixtures.
4. Bridge write layer + staging parity check.
5. Scheduler (Render Cron Job or GH Action) wiring.
6. Cutover + disable PodcastPal cron.

## Decisions you owe before Phase 1

- **Hosting:** Render Cron Job vs GitHub Actions + object storage (doc 01 §4).
- **Repo:** new `podcast-archive` vs repurpose `podcast-pal` (doc 01 §5).
- **Collection name:** confirm `listened` (vs `episode_history`).
- **Listened threshold:** `played = 1` only, or include "5+ minutes progress"
  like `overcast-to-sqlite`'s `episodes_played` view?
