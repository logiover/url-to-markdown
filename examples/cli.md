# Apify CLI examples — URL to Markdown

Run the hosted Actor from your terminal with the [Apify CLI](https://docs.apify.com/cli). These commands call `logiover/url-to-markdown` — no Actor source code is needed.

## Install & log in

```bash
npm i -g apify-cli
apify login   # paste your Apify API token from https://console.apify.com/account/integrations
```

## Convert a single page (token-capped for an agent)

```bash
apify call logiover/url-to-markdown --input '{
  "url": "https://news.ycombinator.com",
  "onlyMainContent": true,
  "maxCharacters": 8000
}'
```

## Convert a batch of pages for RAG ingestion

```bash
apify call logiover/url-to-markdown --input '{
  "urls": [
    "https://en.wikipedia.org/wiki/Model_Context_Protocol",
    "https://en.wikipedia.org/wiki/Large_language_model"
  ],
  "onlyMainContent": true,
  "includeLinks": true,
  "includeImages": false,
  "concurrency": 5
}'
```

## Bot-walled site via residential proxy

```bash
apify call logiover/url-to-markdown --input '{
  "urls": ["https://example.com/protected-article"],
  "onlyMainContent": true,
  "proxyGroups": ["RESIDENTIAL"]
}'
```

## Download the last run's dataset

```bash
# JSON (best for reading the markdown field)
apify datasets get-items --dataset=default --format=json > pages.json
# CSV
apify datasets get-items --dataset=default --format=csv > pages.csv
```
