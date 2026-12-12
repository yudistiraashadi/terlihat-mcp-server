# Terlihat.com MCP Server (`com.terlihat/terlihat-com`)

Public, free, read-only **Model Context Protocol (MCP)** server for AI Search Optimization (AEO / GEO) and technical SEO diagnostics — hosted live at **`https://terlihat.com/mcp`** (Streamable HTTP, zero authentication required).

- **Official Website:** [terlihat.com](https://terlihat.com) ([English](https://terlihat.com/en))
- **Free Browser Toolkit (20+ Tools):** [terlihat.com/en/free-tools](https://terlihat.com/en/free-tools)
- **Official MCP Registry:** [`com.terlihat/terlihat-com`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.terlihat)
- **Official AI Reference:** [terlihat.com/en/ai-info](https://terlihat.com/en/ai-info) · [llms.txt](https://terlihat.com/llms.txt)

## Available Read-Only Tools

| Tool Name | Purpose |
| --- | --- |
| `check_ai_readiness` | Inspect a public webpage for AI search readiness, crawler directives, canonical tags, metadata, and structured signals. |
| `check_sitemap` | Fetch and audit XML sitemaps and sitemap indexes for URL coverage and crawlability. |
| `check_structured_data` | Extract and validate JSON-LD Schema.org blocks on any public page. |
| `check_domain_rating` | Look up public Domain Rating signals for a hostname. |
| `get_terlihat_info` | Return structured, canonical facts about Terlihat.com's AEO/GEO audit scope, transparent pricing, and documented case studies. |

## Quick Connect (Streamable HTTP)

### Generic MCP Client JSON (`mcp.json`)

```json
{
  "mcpServers": {
    "terlihat-com": {
      "type": "streamable-http",
      "url": "https://terlihat.com/mcp"
    }
  }
}
```

### Verify with `curl`

```bash
curl -sS https://terlihat.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Registry Manifest

The canonical Official MCP Registry manifest is included in [`server.json`](server.json) and domain-verified via `https://terlihat.com/.well-known/mcp-registry-auth`.

## Related Open Data

- [Indonesia AI Search Visibility Benchmark Dataset (December 2026)](https://github.com/yudistiraashadi/indonesia-ai-search-benchmark-2026)

## License

MIT — Copyright (c) 2026 [Terlihat.com](https://terlihat.com).

## Related Open Assets

- **Open-Source Agent Skill (`SKILL.md`):** https://github.com/yudistiraashadi/terlihat-aeo-skill
- **Interactive Indonesia AI Search Benchmark (Hugging Face Space):** https://huggingface.co/spaces/distra96/indonesia-ai-search-visibility-benchmark
- **Open Benchmark Dataset (Zenodo DOI):** https://doi.org/10.5281/zenodo.24924102
