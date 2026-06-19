# Option A — Adopt `overcast-to-sqlite` as the ingestion layer

This folder is a design dossier for **Option A**: replace PodcastPal's bespoke
Overcast scraper with [`overcast-to-sqlite`](https://github.com/hbmartin/overcast-to-sqlite)
as a rich, full-fidelity ingestion layer, while keeping the existing
**MongoDB contract** that the `enlightener` API depends on — and laying the
foundation for extracting **knowledge and insight** from your listening history.

Nothing here is implemented yet. These are planning documents only.

## The one-paragraph version

Today PodcastPal scrapes Overcast and writes a lossy "last 7 days played"
slice straight into MongoDB, which `enlightener` (FastAPI on Render) serves to
`enlightener-frontend` (Vue). Option A inverts this: `overcast-to-sqlite`
captures **everything** (full history, transcripts, chapters, full RSS,
full-text search) into a local **SQLite archive** that becomes the source of
truth. A small, dumb **bridge** projects the "listened" subset of that archive
into the exact MongoDB shape `enlightener` already reads — so the API and
frontend keep working untouched. The SQLite archive (especially transcripts)
then becomes the substrate for a future **knowledge layer**: embeddings,
semantic search, and Claude-powered episode/cross-episode insight.

## Read in this order

| # | Doc | What it covers |
|---|-----|----------------|
| 00 | [Analysis](./00-analysis.md) | Current state, the real constraints, why Option A, what changes and what doesn't |
| 01 | [Architecture](./01-architecture.md) | Target components, data flow, technology choices, repo & hosting strategy |
| 02 | [Implementation plan](./02-implementation-plan.md) | Phased, step-by-step build order with concrete tasks |
| 03 | [Schema & contract mapping](./03-schema-mapping.md) | SQLite → MongoDB field mapping; the contract the bridge must honour |
| 04 | [Future knowledge layer](./04-future-knowledge-layer.md) | Embeddings, semantic search, and Claude-powered insight extraction |

## Guiding principles

1. **Don't break `enlightener`.** The MongoDB `listened` collection shape is a
   public contract. The bridge preserves it byte-for-byte until we choose to
   evolve it deliberately.
2. **One source of truth.** SQLite (`overcast.db`) is canonical and full
   fidelity. Mongo becomes a *projection*, not the master. This kills the
   current "we threw the data away after 7 days" problem.
3. **Buy, don't build.** Use `overcast-to-sqlite` as a dependency. We own the
   bridge and the knowledge layer — not another Overcast scraper.
4. **Make room for insight.** Every decision should keep the path to
   embeddings + RAG + LLM synthesis short and obvious.
5. **Keep it boring.** Python, scheduled job, idempotent upserts. No new
   platforms unless they remove more complexity than they add.
