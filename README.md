<img src="assets/banner.png" alt="Tidy Byte Tools: MCP, AI agent, and data developer tools" width="100%">

# Tidy Byte Tools

Developer tools, linters, and data pipelines for AI agents and MCP servers. Open-source CLIs on GitHub & PyPI, free no-signup browser tools on Hugging Face, and pay-per-use cloud Actors on Apify.

**Try our flagship MCP schema & token linter in 5 seconds:**

```bash
pip install mcp-tool-lint          # or: brew install tidybytetools/tap/mcp-tool-lint
mcp-tool-lint scan tools.json      # 30 rules: broken JSON Schema, token bloat, prompt injection, SARIF
```

Or convert a PDF to clean Markdown with zero setup:

```bash
uvx doc2md-lite report.pdf         # writes report.md with tables kept
```

- **Website:** [tidybytetools.com](https://tidybytetools.com?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools) · [All Tools](https://tidybytetools.com/tools/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools) · [Try in Browser](https://tidybytetools.com/try/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools) · [2027 Guides](https://tidybytetools.com/guides/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools)
- **Hugging Face:** [7 Free Browser Spaces + 2,059-Server MCP Dataset](https://huggingface.co/tidybytetools)
- **PyPI:** [mcp-tool-lint](https://pypi.org/project/mcp-tool-lint/) (Trusted Publishing)
- **Apify Store:** [Pay-per-use Cloud Actors](https://apify.com/tidybytetools?ref=readme)
- **API & Remote MCP:** [api.tidybytetools.com](https://api.tidybytetools.com) · [Docs](https://tidybytetools.com/api/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools) · [Status](https://status.tidybytetools.com/)
- **Community:** [DEV.to](https://dev.to/tidybytetools) · [X (@tidybytetool)](https://x.com/tidybytetool) · [Benchmarks](https://tidybytetools.com/benchmarks/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools) · [Security](https://tidybytetools.com/security/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools)

---

## Flagship: `mcp-tool-lint` v1.1.1 + 2027 MCP Registry Audit

- **[mcp-tool-lint](https://github.com/tidybytetools/mcp-tool-lint)** — 30-rule linter for MCP `tools/list` schemas: catches broken JSON Schema (dangling `$ref`, invalid `additionalProperties`, Gemini/OpenAI/Claude incompatibilities), token bloat, missing safety annotations, and prompt-injection patterns. Zero dependencies, MIT.
  - **Install:** [PyPI](https://pypi.org/project/mcp-tool-lint/) · [Homebrew Tap](https://github.com/tidybytetools/homebrew-tap) · [GitHub Action + SARIF](https://github.com/tidybytetools/mcp-tool-lint-action) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=tidybytetools)
- **[Official MCP Registry Audit Dataset (2027)](https://huggingface.co/datasets/tidybytetools/official-mcp-registry-audit-2027)** — Open Hugging Face dataset auditing **2,059 live MCP servers (25,092 tools)** for schema failures and token cost.

---

## 7 Free Browser Tools (No Signup — Hugging Face Spaces)

| Tool | What it does | Run free in browser |
| --- | --- | --- |
| **MCP Tool Lint** | 30-rule MCP `inputSchema` & token-cost auditor | [Open Space](https://huggingface.co/spaces/tidybytetools/mcp-tool-lint) |
| **SKILL.md & AGENTS.md Validator** | Lint `SKILL.md`, `AGENTS.md`, and `CLAUDE.md` frontmatter & rules | [Open Space](https://huggingface.co/spaces/tidybytetools/skill-md-validator) |
| **PDF Table Pull** | Preview clean PDF table extraction to JSON & CSV for RAG | [Open Space](https://huggingface.co/spaces/tidybytetools/pdf-table-pull) |
| **Markdown RAG Chunker** | Heading-aware, code-safe Markdown splitter for LLMs | [Open Space](https://huggingface.co/spaces/tidybytetools/markdown-rag-chunker) |
| **llms.txt Validator** | Validate `llms.txt` structure, links, and AI readability | [Open Space](https://huggingface.co/spaces/tidybytetools/llms-txt-validator) |
| **SEO Meta & JSON-LD Audit** | Audit page titles, meta tags, Open Graph, and JSON-LD | [Open Space](https://huggingface.co/spaces/tidybytetools/seo-meta-jsonld-audit) |
| **Website Contact Extractor** | Pull public emails, phones, and social links from HTML | [Open Space](https://huggingface.co/spaces/tidybytetools/website-contact-extractor) |

---

## Free Local CLIs & MCP Servers

Run locally with no API key. Every tool works as both a CLI and an MCP server (listed on the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=tidybytetools) and rated A on [Glama](https://glama.ai/mcp/servers?query=author%3A%40tidybytetools)):

- [pdf-table-pull-lite](https://github.com/tidybytetools/pdf-table-pull-lite) — pull tables out of text PDFs into CSV.
- [doc2md-lite](https://github.com/tidybytetools/doc2md-lite) — turn text PDFs and web pages into clean Markdown.
- [md-chunk-lite](https://github.com/tidybytetools/md-chunk-lite) — split Markdown by heading with path & line metadata for RAG.
- [json-repair-lite](https://github.com/tidybytetools/json-repair-lite) — repair broken or cut-off JSON from LLMs and logs.
- [json-shaper-lite](https://github.com/tidybytetools/json-shaper-lite) — turn notes, CSV, and Markdown tables into typed JSON.
- [link-check-lite](https://github.com/tidybytetools/link-check-lite) — check URL lists for 404s and redirect chains.
- [base64-lite](https://github.com/tidybytetools/base64-lite) & [hash-lite](https://github.com/tidybytetools/hash-lite) — local Base64 and SHA-256/SHA-512 checksums.

---

## Framework Integrations & Agent Skills

- [agent-skills](https://github.com/tidybytetools/agent-skills) — task-focused Agent Skills for Claude Code, Cursor, and Codex.
- [n8n-apify-workflows](https://github.com/tidybytetools/n8n-apify-workflows) & [n8n-nodes-tidybytetools](https://github.com/tidybytetools/n8n-nodes-tidybytetools) — production n8n workflows and community node.
- [langchain-tidybytetools](https://github.com/tidybytetools/langchain-tidybytetools) — document loaders and Markdown splitter for LangChain.
- [llama-index-tidybytetools](https://github.com/tidybytetools/llama-index-tidybytetools) — readers and node parsers for LlamaIndex.

---

## Hosted API, Remote MCP & Apify Actors

- **Hosted API & Remote MCP:** `https://api.tidybytetools.com/mcp` ([Docs](https://tidybytetools.com/api/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools)) · [![mcptry](https://mcptry.com/badge/com.tidybytetools/api)](https://mcptry.com/servers/com.tidybytetools/api)
- **Pay-per-use on Apify:** [PDF Text Extractor & PDF to Markdown](https://apify.com/tidybytetools/doc-to-markdown?ref=readme) · [Broken Link Checker](https://apify.com/tidybytetools/broken-link-checker?ref=readme) · [JSON to CSV Converter](https://apify.com/tidybytetools/json-to-csv-flattener?ref=readme) · [Dataset Merge & Dedupe](https://apify.com/tidybytetools/dataset-merge-dedupe?ref=readme) · [CSV Cleaner](https://apify.com/tidybytetools/csv-excel-data-cleaner?ref=readme) · [HTML Table Extractor](https://apify.com/tidybytetools/html-table-extractor?ref=readme) · [All Actors →](https://apify.com/tidybytetools?ref=readme)
- **Offline Paid Bundles:** [Gumroad](https://tidybyte.gumroad.com?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools) · Support: `support@tidybytetools.com`

---

## Remote MCP Setup & Configuration (`com.tidybytetools/api`)

Connect any MCP-compatible client directly to the hosted Streamable HTTP server at `https://api.tidybytetools.com/mcp` — no local install or API key required to start (19 stateless, read-only developer & data tools including JSON repair, YAML/XML conversion, Markdown RAG chunking, HTML sanitization, JWT decode, cron parsing, and URL-to-Markdown).

### Claude Code
```bash
claude mcp add --transport http tidy-byte-tools https://api.tidybytetools.com/mcp
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "tidy-byte-tools": {
      "url": "https://api.tidybytetools.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "tidy-byte-tools": {
      "type": "http",
      "url": "https://api.tidybytetools.com/mcp"
    }
  }
}
```

### Optional Free API Key (Higher Rate Limits)
Anonymous calls work out of the box. For higher daily limits, mint a free key and pass it as a Bearer token:
```bash
curl -sS -X POST https://api.tidybytetools.com/keys
# Then send: Authorization: Bearer <your-key>
```

### Verify Connection
```bash
curl -sS -X POST https://api.tidybytetools.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

- **MCP Discovery:** `https://api.tidybytetools.com/.well-known/mcp.json`
- **OpenAPI Spec:** `https://api.tidybytetools.com/openapi.json`
- **License:** MIT (see [`LICENSE`](./LICENSE))
