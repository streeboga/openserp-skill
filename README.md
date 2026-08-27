# OpenSERP Skill for OpenClaw

> An open source project by [EQ Platform](https://eq.team) — [project page](https://eq.team/open-source/oss-openserp-skill/)

Agent skill for using [OpenSERP](https://github.com/karust/openserp) — self-hosted SERP API.

Provides real-time search results from Google, Yandex, Bing, Baidu, and DuckDuckGo.

## Installation

Copy the `SKILL.md` to your OpenClaw workspace skills directory:

```bash
mkdir -p ~/.openclaw/workspace/skills/openserp
cp SKILL.md ~/.openclaw/workspace/skills/openserp/
```

## Configuration

Set your OpenSERP instance URL in the skill file (default: `https://serp.equity.su`).

## API Endpoints

- `/mega/search?text=QUERY` — Search all engines
- `/mega/image?text=QUERY` — Image search all engines  
- `/{engine}/search?text=QUERY` — Search specific engine
- `/mega/engines` — List engines

Engines: google, yandex, bing, baidu, duckduckgo
