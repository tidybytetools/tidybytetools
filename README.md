<img src="assets/banner.png" alt="Tidy Byte Tools: small tools that clean up messy data" width="100%">

# Tidy Byte Tools

Small tools that clean up messy data. Each one does one job and does it well.

**Try one now, no install and no signup:**

```bash
uvx doc2md-lite report.pdf    # writes report.md: clean Markdown, tables kept
```

Prefer your browser? Use the [free browser tools](https://tidybytetools.com/tools/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools).

- Website: [tidybytetools.com](https://tidybytetools.com?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools)
- About, security and how we test: [About](https://tidybytetools.com/about/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools) · [Security](https://tidybytetools.com/security/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools) · [AI agents](https://tidybytetools.com/agents/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools)
- API: [api.tidybytetools.com](https://api.tidybytetools.com) · [Docs](https://tidybytetools.com/api/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools) · [Status](https://status.tidybytetools.com/)
- Pay-per-use on [Apify](https://apify.com/tidybytetools?ref=readme)
- Paid downloads on [Gumroad](https://tidybyte.gumroad.com?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools)
- Benchmark: [tidybytetools.com/benchmarks](https://tidybytetools.com/benchmarks/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools), our tools vs Docling, Unstructured, LangChain and more, wins and losses
- Free browser tools: [tidybytetools.com/tools](https://tidybytetools.com/tools/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools)

## Free tools

These run on your computer. No API key. They also work as MCP servers for AI helpers.

- [json-shaper-lite](https://github.com/tidybytetools/json-shaper-lite) turns notes, CSV and Markdown tables into clean JSON.
- [pdf-table-pull-lite](https://github.com/tidybytetools/pdf-table-pull-lite) pulls tables out of text PDFs into CSV.
- [doc2md-lite](https://github.com/tidybytetools/doc2md-lite) turns text PDFs and web pages into clean Markdown.
- [link-check-lite](https://github.com/tidybytetools/link-check-lite) checks a list of links and shows which ones are broken or redirect.
- [md-chunk-lite](https://github.com/tidybytetools/md-chunk-lite) splits Markdown by heading so an AI can read it.
- [base64-lite](https://github.com/tidybytetools/base64-lite) encodes or decodes Base64 for text and local files.
- [json-repair-lite](https://github.com/tidybytetools/json-repair-lite) repairs broken or incomplete JSON.
- [hash-lite](https://github.com/tidybytetools/hash-lite) hashes text or local files with SHA-256, SHA-1, MD5 and SHA-512.

Install any of them with one line, like `pip install pdf-table-pull-lite`. PyPI releases are published with [Trusted Publishing](https://docs.pypi.org/trusted-publishers/), so you can check the provenance on each package's Security tab. They are also listed on the [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=tidybytetools) and rated A on [Glama](https://glama.ai/mcp/servers?query=author%3A%40tidybytetools).

## Use them in your stack

The same jobs, inside the tools you already build with.

- [langchain-tidybytetools](https://github.com/tidybytetools/langchain-tidybytetools): PDF table, PDF and HTML to Markdown loaders, and a Markdown splitter for LangChain.
- [llama-index-tidybytetools](https://github.com/tidybytetools/llama-index-tidybytetools): the same readers and splitter for LlamaIndex.
- [n8n-nodes-tidybytetools](https://github.com/tidybytetools/n8n-nodes-tidybytetools): an n8n node that repairs JSON, chunks Markdown, normalizes dates and more. It also works as an AI Agent tool.
- MCP servers for Claude, Cursor and other AI helpers: listed on the [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=tidybytetools) and rated A on [Glama](https://glama.ai/mcp/servers?query=author%3A%40tidybytetools).

## Benchmark

We run our free tools and popular free tools on the same messy files, and we publish every result, wins and losses. From the Dec 21, 2026 run:

- PDF to Markdown starts in 0.08 s with doc2md-lite, vs 8 s for Docling, and leaves 0 of 12 running headers, footers and watermarks (Docling leaves 3).
- PDF tables: 100% of cells in the right place, vs 83.3% for Docling.
- Markdown chunking: 0 broken tables and 0 broken code blocks, vs 20 and 10 for LangChain's header + recursive splitter.

Full results and method: [tidybytetools.com/benchmarks](https://tidybytetools.com/benchmarks/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools) · code and data: [github.com/tidybytetools/benchmarks](https://github.com/tidybytetools/benchmarks).

## Our API

A simple HTTPS API and remote MCP for the same kinds of jobs, such as JSON repair, hashing and Base64.

- Docs and pricing: [tidybytetools.com/api](https://tidybytetools.com/api/?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools)
- Endpoint: [api.tidybytetools.com](https://api.tidybytetools.com)
- Remote MCP: `https://api.tidybytetools.com/mcp`
- Live status and score: [![mcptry](https://mcptry.com/badge/com.tidybytetools/api)](https://mcptry.com/servers/com.tidybytetools/api)

You can try it without a key, with a small daily limit. A free key raises that limit. Paid plans are listed on the API page.

## Pay-per-use on Apify

Small Actors you can call from the Apify Store or from Apify MCP. You pay only for saved results.

- [PDF Table Extractor](https://apify.com/tidybytetools/pdf-table-pull?ref=readme) — PDF tables to CSV, Excel or JSON.
- [Doc to Markdown](https://apify.com/tidybytetools/doc-to-markdown?ref=readme) — PDF, Word and web pages to Markdown.
- [Broken Link Checker](https://apify.com/tidybytetools/broken-link-checker?ref=readme) — status codes, redirects and sitemaps.
- [CSV & Excel Data Cleaner](https://apify.com/tidybytetools/csv-excel-data-cleaner?ref=readme) — dedupe and fix dates, emails and phones.
- [Base64 Encode or Decode](https://apify.com/tidybytetools/base64-encode-decode?ref=readme) — encode or decode Base64.
- [HTML Table Extractor](https://apify.com/tidybytetools/html-table-extractor?ref=readme) — web tables to CSV and JSON.
- [Markdown Chunker for RAG](https://apify.com/tidybytetools/markdown-rag-chunker?ref=readme) — split Markdown by headings.
- [JSON to CSV Converter](https://apify.com/tidybytetools/json-to-csv-flattener?ref=readme) — flatten nested JSON.

All Actors: [apify.com/tidybytetools](https://apify.com/tidybytetools?ref=readme).

## Paid downloads

Bigger versions that run on your computer are on [Gumroad](https://tidybyte.gumroad.com?utm_source=github&utm_medium=readme&utm_campaign=tidybytetools). If something you bought does not work, email support@tidybytetools.com and we will help.

## Help

Found a bug? Open an issue on the tool's repo and we will take a look.
Bought a paid tool? Reply to your Gumroad receipt email.
