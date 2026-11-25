# Core Breath Network — MCP Server

The **Harmony Holistics** knowledge base, exposed to AI agents as an MCP server.

- **Live server (remote):** `https://www.teosharmony.com/mcp` (Streamable HTTP)
- **Official MCP Registry:** `com.teosharmony.www/core-breath-network`
- **Docs & pricing:** https://www.teosharmony.com/mcp-pro

> Educational content only — not medical advice.

## Install

**Claude Code**
```bash
claude mcp add --transport http core-breath https://www.teosharmony.com/mcp
```

**Claude Desktop / Cursor** — add to `mcpServers`:
```json
{ "mcpServers": { "core-breath": { "type": "http", "url": "https://www.teosharmony.com/mcp" } } }
```

## Free tools (no auth required)

- `list_assessments` — 15 free holistic-health self-assessments
- `search_herbs` — 144-record herbal apothecary
- `list_researchers` — 21 cited researchers
- `list_blog_posts` — educational articles (parasites, polyvagal, attachment…)
- `list_wellness_stacks` — 9 condition-specific stacks
- `list_books` — digital guides and books
- `list_parasites` — 24-organism parasite encyclopedia
- `health_check` — liveness probe

## Pro tier ($19/mo)

The deeper corpus: the Core Breath breathwork system, the Longhouse 30-day program, detox and parasite protocols, the biodecoding dictionary, the constellations curriculum, and the world shamanic library. Get an API key at https://www.teosharmony.com/mcp-pro.

## Files in this repo

- `server.json` — official MCP Registry metadata
- `server-card.json` — SEP-1649 server card

## Maintainer

Harmony Holistics · John Hasan Khadiyev · Tumbaco, Quito, Ecuador · support@teosharmony.com
