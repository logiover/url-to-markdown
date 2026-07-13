# API / curl examples — URL to Markdown

Call the hosted Actor over the [Apify API](https://docs.apify.com/api/v2). Replace `YOUR_APIFY_TOKEN` with a token from [Apify Console → Integrations](https://console.apify.com/account/integrations).

## Convert and get results in one request

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~url-to-markdown/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["https://en.wikipedia.org/wiki/Model_Context_Protocol"],
    "onlyMainContent": true,
    "includeImages": false
  }'
```

## Single URL, capped length

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~url-to-markdown/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://news.ycombinator.com", "maxCharacters": 8000 }'
```

## Get JSON Lines (stream-friendly for pipelines)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~url-to-markdown/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=jsonl" \
  -H "Content-Type: application/json" \
  -d '{ "urls": ["https://example.com/a", "https://example.com/b"] }' \
  -o pages.jsonl
```

## Start an async run (large batches)

```bash
# 1) Start
curl -X POST "https://api.apify.com/v2/acts/logiover~url-to-markdown/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "urls": ["https://example.com/1", "https://example.com/2"], "concurrency": 10 }'

# 2) Poll status
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"

# 3) Download items when SUCCEEDED
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json" -o pages.json
```

Reference: https://docs.apify.com/api/v2/act-run-sync-get-dataset-items-post
