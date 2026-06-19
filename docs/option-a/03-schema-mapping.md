# 03 — Schema & Contract Mapping

This is the spec the **bridge** implements: how to turn rows in `overcast.db`
into the MongoDB documents `enlightener` already reads.

> ⚠️ **Verify against reality first.** The `overcast-to-sqlite` column names
> below are taken from its README. Before writing the bridge, run `.schema` on
> a real `overcast.db` (Phase 1, step 5) and reconcile. Treat any mismatch here
> as "fix the doc to match the DB," not the other way round.

---

## 1. The target contract (what enlightener reads)

Collection: **`listened`** (confirm — see doc 00 note). One document per
podcast, episodes embedded.

```jsonc
{
  "podcast_title": "string",          // REQUIRED — group key with source
  "artwork_url":   "string",
  "source":        "overcast",        // constant
  "created_at":    "<datetime>",      // sync timestamp
  "category":      "string|null",     // optional
  "episodes": [
    {
      "title":          "string",     // NOTE: enlightener model field is
                                      //   episode_title — confirm alias/mapping
      "audio_url":      "string",
      "overcast_url":   "string",
      "overcast_id":    "string",     // episode merge key
      "published_date": "<datetime>",
      "play_progress":  123,          // optional int (seconds into episode)
      "last_played_at": "<datetime>", // optional — drives /podcasts/latest sort
      "summary":        "string",
      "duration":       3600          // optional int (seconds)
    }
  ]
}
```

**Merge keys:** podcast = `(podcast_title, source)`; episode = `overcast_id`.
These match PodcastPal's existing upsert/`$push` behaviour — keep them.

---

## 2. SQLite → Mongo field mapping

### Podcast document (one per `feeds` row that has listened episodes)

| Mongo field | SQLite source | Notes |
|-------------|---------------|-------|
| `podcast_title` | `feeds.title` | group key |
| `artwork_url` | `feeds_extended` image/artwork, else `episodes.*` artwork | real RSS image beats old HTML scrape |
| `source` | constant `"overcast"` | |
| `created_at` | bridge run time (UTC) | when this projection was written |
| `category` | `feeds_extended` category tag (if present) | optional |
| `episodes[]` | listened `episodes` for this `feedId` | see below |

### Episode subdocument (from `episodes` ⨝ `episodes_extended`)

| Mongo field | SQLite source | Notes |
|-------------|---------------|-------|
| `title` | `episodes.title` | confirm enlightener expects `title` vs `episode_title` |
| `audio_url` | `episodes.enclosureUrl` | the playable URL |
| `overcast_url` | `episodes.overcastUrl` | |
| `overcast_id` | `episodes.overcastId` | episode merge key |
| `published_date` | `episodes.pubDate` | coerce to enlightener's date format |
| `play_progress` | `episodes.progress` | optional int |
| `last_played_at` | `episodes.userUpdatedDate` | optional; sort key for `/latest` |
| `summary` | `episodes_extended.description` (HTML-unescaped) | **upgrade** over old `og:description` regex |
| `duration` | `episodes.duration` or `episodes_extended` `itunes:duration` | seconds; normalise `HH:MM:SS` → int |

---

## 3. Which episodes count as "listened"?

PodcastPal: `played == '1'` AND within 7 days.
`overcast-to-sqlite` ships an `episodes_played` **view** = completed **or**
5+ minutes of progress.

**Recommendation:** drop the 7-day window (that was the data-loss bug) and
define listened as the `episodes_played` view. This gives enlightener the full
listened history, sorted by `last_played_at`, which is strictly more than it
has today. If document size becomes a concern, cap embedded episodes per
podcast (e.g. most recent N) — a bridge config knob, not a contract change.

**Open question for you:** strict `played = 1` only, or include the
"5+ minutes progress" partials? (Decision listed in doc 02.)

---

## 4. New, additive fields available from the archive

These exist in SQLite but **not** in the current contract. Don't add them to
`listened` yet (it would change the contract). They're the raw material for
Phase 3, surfaced via separate collections:

- `episodes.userRecommendedDate` → **starred** episodes
- `episodes.userDeleted` → **deleted** episodes
- `chapters` → per-episode chapter markers + timestamps
- transcript file paths → full episode text
- `feeds_extended` / `episodes_extended` → complete RSS metadata, full show
  notes, GUIDs, etc.
- FTS5 indexes → keyword search across titles/descriptions/chapters

When you later decide to enrich `listened` (e.g. add `is_starred`), do it as a
**deliberate, versioned contract change** with enlightener updated in lockstep —
not as a silent bridge tweak.

---

## 5. Date handling

enlightener normalises all dates to ISO-8601 UTC in its Pydantic models, so the
bridge can write native datetimes (pymongo stores BSON dates) or ISO strings —
match whatever the golden sample documents from Phase 0 use. The one date that
must be correct is `last_played_at`: it drives the `/podcasts/latest` ordering.
