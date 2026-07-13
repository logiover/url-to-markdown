# URL to Markdown — Clean Web Reader for AI Agents & RAG (No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Run%20Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/url-to-markdown)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/url-to-markdown)
[![Pricing](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/url-to-markdown)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/url-to-markdown)

> ### ▶️ [**Run URL to Markdown on Apify →**](https://apify.com/logiover/url-to-markdown)
> This repository is **documentation only**. The converter runs as a hosted Actor on the Apify platform — no install, no server, no API key.

**Turn any URL into clean, LLM-ready Markdown in a single call.** Give it a web page (or up to 500), and it returns the article as tidy **Markdown** plus structured metadata — with navigation, headers, footers, sidebars, ads and cookie banners stripped away. It's a fast, **keyless [Firecrawl](https://apify.com/logiover/url-to-markdown) and Jina Reader alternative**: no third-party API key, no headless browser and no setup. Point it at a URL and get back content your LLM can actually read.

Built for **AI agents, RAG pipelines and MCP workflows**, it's the missing "read this page for me" tool. Each result is one structured record per URL, so you can feed the `markdown` field straight into chunking, embeddings or a summarization prompt.

---

## ✨ What you get

One structured record per URL. The dataset includes:

| Field | Description |
|-------|-------------|
| `markdown` | The clean, LLM-ready Markdown of the page (main content by default) |
| `title` | Page title |
| `description` | Meta description |
| `author` | Byline / author when available |
| `siteName` | Source site name |
| `publishedDate` | Publish time when available |
| `lang` | Detected page language |
| `canonicalUrl` | Canonical URL of the page |
| `image` | Lead / social image URL |
| `wordCount` | Word count of the extracted content |
| `readingTimeMin` | Estimated reading time in minutes |
| `links` | In-content links as structured `{ text, url }` objects |
| `images` | In-content images as structured objects |
| `url` / `finalUrl` | Requested URL and final URL after redirects |
| `statusCode` | HTTP status code |
| `error` | Error message if a page could not be fetched |
| `fetchedAt` | ISO timestamp of the fetch |

Two dataset **views** are pre-configured: **Overview** (scan pages at a glance) and **Markdown content** (full Markdown per page).

## 💡 Use cases

- **RAG ingestion** — convert documentation, blogs and news into Markdown before chunking and embedding into a vector store.
- **AI agents & MCP tools** — give an agent a "read this URL" tool it can call mid-conversation and pay per page.
- **Research & summarization** — feed clean article text to an LLM for summaries, Q&A or extraction, without HTML noise.
- **Content monitoring** — snapshot pages as Markdown for diffing and change detection over time.
- **Knowledge bases** — bulk-convert a list of URLs into a tidy Markdown corpus for docs search.
- **Newsletter & digest building** — pull article bodies as Markdown to assemble briefings.

## 🚀 Quick start

Give the Actor at least one URL (a batch list or a single field). Everything else is optional; an **empty input** converts a sample page so you can see the output shape.

### Option 1 — Apify Console (no code)

1. Open [URL to Markdown](https://apify.com/logiover/url-to-markdown) and click **Try for free**.
2. Paste one or more URLs into **URLs** (or a single URL into **Single URL**). Keep **Only main content** on to strip menus and ads.
3. Click **Start** and export the results as JSON, CSV, JSONL or Excel — or read the `markdown` live via the API.

### Option 2 — Apify CLI

```bash
npm i -g apify-cli
apify login
apify call logiover/url-to-markdown \
  --input '{ "url": "https://news.ycombinator.com", "onlyMainContent": true, "maxCharacters": 8000 }'
```

### Option 3 — API (curl)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~url-to-markdown/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "urls": ["https://en.wikipedia.org/wiki/Model_Context_Protocol"], "onlyMainContent": true, "includeImages": false }'
```

### Option 4 — JavaScript & Python

See [`examples/javascript.md`](examples/javascript.md) and [`examples/python.md`](examples/python.md) for `apify-client` snippets, plus [`examples/cli.md`](examples/cli.md) and [`examples/api-curl.md`](examples/api-curl.md).

## 📥 Input

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| `urls` | array | Page URLs to convert (batch up to 500). | `[]` |
| `url` | string | A single page URL (use this or the list above). | – |
| `onlyMainContent` | boolean | Strip nav/header/footer/sidebars/ads/cookie banners — keep just the article. | `true` |
| `includeLinks` | boolean | Keep hyperlinks in the Markdown as `[text](url)`. | `true` |
| `includeImages` | boolean | Keep images in the Markdown as `![alt](url)`. | `true` |
| `maxCharacters` | integer | Cap Markdown length per page (0 = no cap). Controls LLM token cost. | `0` |
| `concurrency` | integer | How many URLs to fetch in parallel (1–20). | `5` |
| `useApifyProxy` | boolean | Route through the Apify proxy. Recommended. | `true` |
| `proxyGroups` | array | Override proxy group (e.g. `RESIDENTIAL`) for bot-walled sites. | `[]` |

> **Tip:** it reads server-rendered HTML, which is fast and cheap and covers the vast majority of articles, docs and blogs. For heavy JavaScript apps, use a browser-based scraper; switch to a `RESIDENTIAL` proxy group only for bot-walled sites.

## 📤 Output

A realistic (trimmed) sample dataset item:

```json
{
  "url": "https://en.wikipedia.org/wiki/Model_Context_Protocol",
  "finalUrl": "https://en.wikipedia.org/wiki/Model_Context_Protocol",
  "statusCode": 200,
  "title": "Model Context Protocol",
  "description": "An open standard for connecting AI assistants to tools and data.",
  "author": null,
  "siteName": "Wikipedia",
  "publishedDate": null,
  "lang": "en",
  "canonicalUrl": "https://en.wikipedia.org/wiki/Model_Context_Protocol",
  "image": null,
  "markdown": "# Model Context Protocol\n\nThe **Model Context Protocol (MCP)** is an open standard...",
  "wordCount": 1240,
  "readingTimeMin": 6,
  "links": [{ "text": "Anthropic", "url": "https://www.anthropic.com" }],
  "images": [],
  "error": null,
  "fetchedAt": "2026-07-06T12:00:00.000Z"
}
```

## 🔗 Integrations & automation

Everything runs on the Apify platform, so you can:

- **Schedule** the Actor to refresh a Markdown corpus daily or weekly.
- Call it as an **MCP tool** inside your AI agent (Claude, Cursor or any MCP client) — one charge per converted URL.
- Fire **webhooks** on completion, or push results to a **vector DB, Google Sheets, S3 or a database**.
- Connect it to **Make, n8n, Zapier or Pipedream** to build content-ingestion pipelines.
- Pair it with a sitemap/URL crawler to expand a whole site into a URL list, then convert each page.

## 📦 Export formats

CSV · JSON · JSON Lines (JSONL) · Excel (`.xlsx`) · XML — from the run's **Export** button or via the Apify API dataset endpoints.

## ❓ FAQ

### Is this a Firecrawl or Jina Reader alternative?
Yes. It covers the core "URL → clean Markdown" job those tools are used for, without requiring their API keys. You run it on Apify and pay per converted page.

### Do I need an API key?
No. It's fully keyless and works out of the box. Switch to a `RESIDENTIAL` proxy group only for bot-walled sites.

### Can I convert URLs to Markdown without an API or login?
Yes — no third-party API key or account is required beyond an Apify account. It reads publicly reachable pages.

### Does it render JavaScript?
It reads server-rendered HTML, which keeps it fast and cheap and covers the vast majority of articles, docs and blogs. For heavy JavaScript apps, use a browser-based scraper.

### How much can I convert at once?
Batch up to 500 URLs per run, with configurable concurrency. Run it on a schedule or call it repeatedly for larger corpora.

### How do I control LLM token cost?
Turn off `includeLinks` / `includeImages` and set `maxCharacters` to cap the Markdown length per page.

### Can it handle non-English pages?
Yes — it detects the page language (`lang`) and converts content regardless of language.

### How do I use it as an MCP tool for an AI agent?
Because it uses pay-per-event pricing, an agent can discover and call it through the Apify MCP server, converting URLs to Markdown on demand and paying per page.

### How do I export the Markdown to CSV or JSON?
Run the Actor, then export the dataset as JSON, JSONL, CSV or Excel — or read it live via the Apify API.

## 🧭 Related actors by logiover

- [Website Text & Markdown Crawler](https://apify.com/logiover/website-text-markdown-crawler) — crawl a whole site to Markdown/text.
- [Sitemap to URL Crawler](https://apify.com/logiover/sitemap-to-url-crawler) — expand sitemaps into URL lists to feed this Actor.
- [JSON-LD Schema & Meta Tag Extractor](https://apify.com/logiover/json-ld-schema-meta-tag-extractor) — structured data & metadata from pages.
- [Bulk URL Status Checker](https://apify.com/logiover/bulk-url-status-checker) — HTTP status & response times at scale.

Browse the full catalog on the [logiover Apify Store profile](https://apify.com/logiover).

---

📄 **Documentation only** — this repository contains no Actor source code. The converter runs on the Apify platform. ▶️ **Run it:** https://apify.com/logiover/url-to-markdown

Licensed under the [MIT License](LICENSE) · © 2026 logiover.
