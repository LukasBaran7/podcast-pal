# 04 — Future Knowledge & Insight Layer

This is the "bigger plans" payoff: extracting knowledge and insight from
everything you've listened to. It's only possible *because* Option A keeps a
full-fidelity archive (especially transcripts) instead of a 7-day Mongo slice.

Everything here is **additive** — new collections and jobs that read the SQLite
archive and write new data. The `listened` contract and `enlightener` are never
disturbed.

## 1. What the archive gives us to work with

`overcast-to-sqlite` already captures the substrate:
- **Transcripts** — full episode text (the gold).
- **Chapters** — timestamped structure within an episode.
- **Extended RSS** — complete show notes, descriptions, metadata.
- **Full history** — every listened episode, not a rolling week.

The knowledge layer turns this into searchable, queryable, synthesised insight.

## 2. The pipeline

```
  overcast.db (transcripts, chapters, metadata)
        │
        ▼
  ┌──────────────────┐   clean, timestamp-aligned plain text per episode
  │ 1. Normalise     │
  └───────┬──────────┘
          ├───────────────────────────────┐
          ▼                                ▼
  ┌──────────────────┐            ┌──────────────────────┐
  │ 2. Per-episode   │            │ 3. Chunk + embed     │
  │    insight       │            │    (Voyage)          │
  │    (Claude)      │            └─────────┬────────────┘
  └───────┬──────────┘                      ▼
          │                       ┌──────────────────────┐
          │                       │ Vector store         │
          │                       │ (Atlas Vector /      │
          │                       │  sqlite-vec)         │
          │                       └─────────┬────────────┘
          ▼                                 ▼
  ┌──────────────────┐            ┌──────────────────────┐
  │ insights (Mongo) │            │ 4. RAG: "ask my      │
  │ per overcast_id  │            │    podcasts" (Claude)│
  └──────────────────┘            └──────────────────────┘
          │
          ▼
  ┌──────────────────┐
  │ 5. Cross-episode │  themes across weeks/months (Claude)
  │    synthesis     │
  └──────────────────┘
```

### Step 1 — Normalise transcripts
Parse transcript files (paths live in the DB) into clean text, aligned to
chapter timestamps where available. One normalised document per episode.

### Step 2 — Per-episode insight (Claude)
For each episode, ask Claude for a **structured** extraction:
- one-line TL;DR
- 3–7 key points / takeaways
- named entities (people, companies, books, papers)
- themes / topics (controlled-ish vocabulary so they're aggregatable)
- 1–3 notable quotes with timestamps

Store in an `insights` collection keyed by `overcast_id`. Idempotent: re-run
only for episodes without insight (or when the prompt/model version changes —
stamp each insight with the model + prompt version).

### Step 3 — Embeddings + semantic search
Chunk transcripts (by chapter, or ~500–1000 token windows with overlap), embed
each chunk, store vectors with metadata (`overcast_id`, chapter, timestamp
range). Enables "find every episode where they discussed X" by meaning, not
keywords.

### Step 4 — RAG: "ask my podcasts"
Retrieve top-k chunks for a question → Claude answers, **citing** the source
episode + timestamp. This is the headline feature: a personal, queryable memory
of everything you've heard.

### Step 5 — Cross-episode synthesis
Periodic Claude jobs over the insight/embedding corpus: recurring themes, what
you returned to this month, contradictions between shows, a "your listening,
summarised" digest.

## 3. Model & tooling choices (use the latest Claude)

This is an AI application — default to the latest, most capable Claude models,
and split by job to balance cost and depth:

| Job | Model | Why |
|-----|-------|-----|
| Bulk per-episode tagging / entity extraction | **Claude Haiku 4.5** (`claude-haiku-4-5-20251001`) | High volume, cheap, fast, structured output |
| Per-episode summaries / insight | **Claude Sonnet 4.6** (`claude-sonnet-4-6`) | Strong quality at workhorse cost |
| RAG answers & cross-episode synthesis | **Claude Opus 4.8** (`claude-opus-4-8`) | Deepest reasoning where it matters most |
| Embeddings | **Voyage AI** (e.g. `voyage-3`) | Anthropic doesn't ship embeddings; Voyage is the recommended pairing. OpenAI `text-embedding-3` is a fine alternative |

Implementation notes:
- Use the **Anthropic SDK** with structured/tool-style outputs for the
  extraction steps so insights land as clean JSON.
- Use **prompt caching** for the large, repeated system prompt across the bulk
  per-episode jobs — meaningful cost savings at history scale.
- Batch the backfill (you have a whole history to process once); then it's
  incremental — only new episodes per run.
- Version every generated artifact with `{model, prompt_version}` so you can
  re-generate selectively when you improve a prompt.

> Before building this phase, pull the current model IDs, pricing, and SDK
> patterns from the `claude-api` reference rather than relying on these notes —
> they drift.

## 4. Where the vectors live

- **If your Mongo is Atlas:** use **Atlas Vector Search** — no new datastore,
  vectors sit next to `insights`, one query surface.
- **Otherwise:** keep vectors in the archive with **`sqlite-vec`** — stays
  next to the transcripts, zero new infra, and the whole knowledge base remains
  a couple of files you can back up together.

Pick based on whether you're already on Atlas. Don't introduce a dedicated
vector DB (Pinecone/Weaviate/etc.) unless scale genuinely demands it — at
personal-listening scale it won't.

## 5. Surfacing insight (optional, when you want it)

- Add read-only endpoints to **enlightener** (`/podcasts/{id}/insight`,
  `/search`, `/ask`) backed by the new collections.
- Render in **enlightener-frontend**: per-episode insight cards, a semantic
  search box, an "ask my podcasts" chat, a periodic digest view.
- This is purely additive to the existing API — the `listened` contract and
  `/podcasts/latest` keep working throughout.

## 6. Why this only works because of Option A

The current system forgets everything after 7 days and never had transcripts.
You cannot build a memory of what you've listened to on top of a store that
doesn't remember it. Option A's full-fidelity SQLite archive **is** the
knowledge base — this phase just mines it.
