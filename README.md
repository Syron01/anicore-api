```
       _______________
      /               \
     |-----|-----|-----|
     |     |     |     |
     |     |     |     |
     |     |     |     |
     |     |     |     |
     |     |     |     |
     |     |     |     |
     |-----|     |-----|
          |     |
          |     |
```

# AniCore API

Free, open-source, multilingual anime and manga metadata API. No API keys,
no paid tier. You host it, you own it.

Unlike Jikan, AniCore scrapes nothing and stores no copyrighted content. It
aggregates open community APIs (AniList, Kitsu) into one normalized schema.

## Quick start

```bash
npm install
npm start        # http://localhost:3000/docs
```

Requires Node.js >= 18. Only dependency is `express`.

## Why not Jikan

Jikan proxies MyAnimeList by scraping, has tight shared rate limits, single
provider data and limited multilingual titles. AniCore aggregates two open
APIs with per-provider rate-limit handling (semaphore + Retry-After backoff),
cross-provider ID resolution (AniList, MAL, Kitsu) and multilingual titles.

## Power mode: local mirror

```bash
curl -X POST localhost:4000/v1/sync/anime   # mirror the full AniList anime DB (~21k) to local SQLite
```

Run once, then:

- Zero rate limit. Search, top, season and detail queries are served from
  the local mirror (`X-Served-By: mirror` header).
- Millisecond speed. FTS5 full-text search answers in ~4 ms, including
  Japanese, Hebrew and Chinese titles. gzip and ETag are built in.
- Bulk endpoint: `GET /v1/anime/bulk?ids=1,2,3...` returns 500 records per
  request.
- Resumable sync. Restarting picks up where it stopped. Check progress with
  `GET /v1/sync/status`.

## Endpoints

```
POST /v1/sync/anime | /v1/sync/manga    # mirror the full database locally (resumable)
GET  /v1/sync/status                    # mirror progress
GET /v1/anime/search?q=frieren          # search (mirror: FTS5, ms-speed)
GET /v1/anime/:id                       # detail (mirror-first)
GET /v1/anime/bulk?ids=1,2,3            # 500 records per request
GET /v1/anime/top?by=score|popularity
GET /v1/anime/trending                  # live trends, always current
GET /v1/anime/season/2024/fall          # winter|spring|summer|fall
GET /v1/anime/:id/characters            # cast + roles
GET /v1/anime/:id/relations             # franchise graph (sequels, spin-offs)
GET /v1/anime/:id/recommendations       # "if you liked this"
GET /v1/manga/search?q=berserk
GET /v1/manga/top | /v1/manga/:id
GET /v1/character/:id
GET /v1/kitsu/anime/:id                 # direct Kitsu id lookup
GET /health                             # health + cache + mirror stats
```

Every response carries `X-Data-Providers` and `X-Attribution` headers showing
where the data came from. Responses include cross-provider IDs (AniList,
MAL, Kitsu), multilingual titles (romaji, english, native), genres, weighted
tags, scores, studios and provider attribution.

## Rate limiting

- Per-provider concurrency semaphores (`ANILIST_CONCURRENCY`,
  `KITSU_CONCURRENCY`).
- Automatic retry with exponential backoff, honoring upstream `Retry-After`.
- TTL-cached responses so repeated traffic never re-hits providers.

## Copyright safety

AniCore stores, generates and distributes no copyrighted content. It caches
only short-lived factual metadata, hotlinks images from the providers' own
CDNs and attributes every response via the `providers` field and the
`X-Attribution` header. See `docs/COPYRIGHT-SAFE.md` for details.

## Limitations

- Live mode depends on AniList and Kitsu uptime and their rate limits.
- Images are not hosted; clients must load them from provider CDNs.
- Data belongs to AniList, Kitsu and the original rights holders.

## License

MIT for the code. Data belongs to AniList, Kitsu and the original rights
holders.
