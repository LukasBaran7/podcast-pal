# 00 — Deep Analysis

## 1. The system as it exists today

```
  Overcast (overcast.fm)
        │  email+password login every run, HTML+OPML scraping
        ▼
  ┌──────────────────────┐
  │ PodcastPal (Python)  │  GitHub Action, daily cron 00:00 UTC
  │  - fetch extended    │  • keeps only episodes played in last 7 days
  │    OPML              │  • regex-scrapes summary + artwork per episode
  │  - process episodes  │  • upserts podcast docs, $push new episodes
  └──────────┬───────────┘
             │  pymongo
             ▼
  ┌──────────────────────┐
  │ MongoDB (collection  │  podcast docs with embedded episodes[]
  │  "listened")         │
  └──────────┬───────────┘
             │  Motor (async), find() → group → sort by last_played_at
             ▼
  ┌──────────────────────┐      ┌─────────────────────────┐
  │ enlightener (FastAPI │─────▶│ enlightener-frontend     │
  │  on Render)          │ HTTP │  (Vue)                   │
  │  GET /podcasts/latest│      └─────────────────────────┘
  │  GET /podcasts/check │
  └──────────────────────┘
```

### What each piece actually does

**PodcastPal** (`podcast_pal/`):
- Auth: re-POSTs `EMAIL`/`PASSWORD` to `overcast.fm/login` on every run
  (`auth/session.py`). Credentials live in `.env` / GitHub Secrets.
- Source: the *extended* OPML export (`/account/export_opml/extended`).
- Filter: `processor.py` keeps an episode **only if** `played == '1'` **and**
  it was played within `DAYS_TO_KEEP = 7` days. Everything else is discarded.
- Enrichment: for each kept episode it fetches the Overcast HTML page twice and
  regex-scrapes `og:description` (summary) and `art fullart` (artwork).
- Storage: upserts one document per podcast into Mongo, `$push`-ing only
  episode IDs not already present (`storage/mongodb.py`).
- Caching: OPML cached to `/tmp/overcast.opml` for 8h; handles Overcast 429s.

**enlightener** (`app/`):
- FastAPI + Motor (`AsyncIOMotorDatabase`).
- `repositories/podcast_repository.py` reads collection **`listened`** with a
  bare `find()` (no filter) and `count_documents({})`.
- `routers/podcast.py`:
  - `GET /podcasts/latest` → `List[Podcast]`, grouped by podcast, sorted by
    `last_played_at` descending.
  - `GET /podcasts/check` → collection health + document count.
- Pydantic models normalise all dates to ISO-8601 UTC.

**enlightener-frontend**: Vue app consuming that API.

### The contract that matters

`enlightener` is coupled to a **document shape**, not to PodcastPal. As long as
the `listened` collection contains podcast documents of this shape, enlightener
neither knows nor cares what produced them:

```jsonc
{
  "podcast_title": "…",
  "artwork_url": "…",
  "source": "overcast",
  "created_at": "<datetime>",
  "category": "…",            // optional
  "episodes": [
    {
      "title": "…",
      "audio_url": "…",
      "overcast_url": "…",
      "overcast_id": "…",
      "published_date": "<datetime>",
      "play_progress": 1234,       // optional int
      "last_played_at": "<datetime>",  // optional
      "summary": "…",
      "duration": 3600              // optional int (seconds)
    }
  ]
}
```

This is the single most important fact for Option A. See
[03-schema-mapping.md](./03-schema-mapping.md) for the exact mapping.

> Note: the project README mentions `MONGODB_COLLECTION=episode_history`, but
> `enlightener` actually reads `db.listened`. **Confirm the live collection name
> before cutover** — the bridge must write to whatever enlightener reads.

## 2. The real problems with the status quo

1. **Lossy by design.** Anything not played in the last 7 days is gone forever.
   You can never build "insight from my listening history" on top of a store
   that only remembers a rolling week.
2. **Thin data.** Summaries are a regex grab of one HTML meta tag. No
   transcripts, no chapters, no full show notes, no real RSS metadata.
3. **Fragile ingestion.** HTML regex scraping breaks whenever Overcast tweaks
   markup. Password re-submitted every run.
4. **Master data lives in a serving DB.** MongoDB is simultaneously the
   archive and the API's read store. There is no canonical raw copy to
   reprocess when you want to extract something new.

## 3. Why Option A (and not B or C)

- **Option B** (cherry-pick features into PodcastPal) keeps you maintaining a
  bespoke scraper forever. Good for a quick win, bad as a foundation for
  "bigger plans."
- **Option C** (full switch, drop Mongo) breaks `enlightener` and
  `enlightener-frontend` immediately. Not acceptable while they're live.
- **Option A** gives you the full-fidelity archive *and* keeps the API working,
  by inserting a thin projection step. It's the only option that both
  (a) stops the data loss today and (b) sets up the knowledge layer tomorrow,
  without a big-bang rewrite of the serving stack.

## 4. What changes vs. what stays

| Component | Under Option A |
|-----------|----------------|
| Overcast scraping | **Replaced** by `overcast-to-sqlite` (cookie auth, full capture) |
| Canonical store | **New**: SQLite `overcast.db` (full history + transcripts + chapters + RSS + FTS) |
| MongoDB `listened` | **Kept**, but now *written by a bridge* instead of PodcastPal |
| Mongo document shape | **Unchanged** (preserved by the bridge) |
| `enlightener` API | **Untouched** |
| `enlightener-frontend` | **Untouched** |
| PodcastPal code | **Retired** (archive the repo or repurpose it as the new home) |
| Knowledge/insight | **New capability**, built on the SQLite transcripts (Phase 3) |

## 5. Risks & how we retire them

| Risk | Mitigation |
|------|-----------|
| Wrong collection name → enlightener returns empty | Verify `db.listened` vs `episode_history` before cutover; bridge targets the confirmed name |
| `overcast-to-sqlite` column names differ from README | Run `.schema` on first real `overcast.db` and pin the mapping (doc 03) against reality, not docs |
| SQLite durability on ephemeral CI | Host the job where the DB persists (Render disk) or back the DB to object storage — see [01-architecture.md](./01-architecture.md) |
| Larger Mongo docs (full history vs 7 days) | Bridge projects only the *listened* subset (`played=1`); optionally cap embedded episodes per podcast |
| Behaviour drift in `/podcasts/latest` | Run old PodcastPal and the new bridge in parallel into a *staging* collection; diff before cutover |
