---
name: openserp
description: Use when the user asks to search the web, check SERP positions, analyze search results, find competitors, or needs real-time search data from Google, Yandex, Bing, Baidu, or DuckDuckGo. Triggers on SERP, поисковая выдача, позиции в поиске, найди в гугле, погугли.
---

# OpenSERP — Web Search API

Self-hosted SERP API at **https://serp.equity.su** — real-time search results from 5 engines without API keys.

## Engines

google, yandex, bing, baidu, duckduckgo

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /mega/search?text=QUERY` | Search all engines at once |
| `GET /mega/image?text=QUERY` | Image search all engines |
| `GET /mega/engines` | List available engines |
| `GET /{engine}/search?text=QUERY` | Search specific engine |
| `GET /{engine}/image?text=QUERY` | Image search specific engine |

**Base URL:** `https://serp.equity.su`

## Query Parameters

| Param | Description | Example |
|-------|-------------|---------|
| `text` | Search query (required) | `text=equity.su` |
| `limit` | Max results | `limit=10` |
| `lang` | Language | `lang=ru` |
| `date` | Date range | `date=m` (month) |
| `site` | Restrict to site | `site=github.com` |

## Response Format

```json
[
  {
    "rank": 1,
    "url": "https://example.com",
    "title": "Page Title",
    "description": "Snippet text...",
    "ad": false,
    "engine": "google"
  }
]
```

`/mega/search` adds `"engine"` field. Single-engine endpoints omit it.

## Usage Examples

**Search Google for a keyword:**
```bash
curl "https://serp.equity.su/google/search?text=fintrack+app&limit=10&lang=ru"
```

**Check positions across all engines:**
```bash
curl "https://serp.equity.su/mega/search?text=equity.su&limit=20"
```

**Find competitors for a keyword:**
```bash
curl "https://serp.equity.su/google/search?text=personal+finance+tracker&limit=20"
```

## Common Tasks

- **SERP position check:** Search for keyword, find target URL in results, note rank
- **Competitor analysis:** Search for target keywords, collect top URLs
- **Content research:** Search for topic, analyze titles and descriptions
- **Multi-engine comparison:** Use `/mega/search` to compare results across engines

## Notes

- No authentication required
- Yandex may return empty results for some queries (captcha protection)
- Rate limit yourself — real browser-based scrapes, not cached
- For bulk operations, add 1-2s delay between requests
