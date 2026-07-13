# Python examples — URL to Markdown

Call the hosted Actor with the official [`apify-client`](https://docs.apify.com/api/client/python/) for Python. This calls `logiover/url-to-markdown` — no Actor source code is involved.

## Install

```bash
pip install apify-client
```

## Convert URLs and read the Markdown

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/url-to-markdown").call(run_input={
    "urls": [
        "https://en.wikipedia.org/wiki/Model_Context_Protocol",
        "https://en.wikipedia.org/wiki/Large_language_model",
    ],
    "onlyMainContent": True,
    "includeImages": False,
})

for page in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(f"# {page['title']} ({page['wordCount']} words)")
    print((page.get("markdown") or "")[:500])
```

## Build a RAG context string

```python
run = client.actor("logiover/url-to-markdown").call(run_input={
    "url": "https://news.ycombinator.com",
    "onlyMainContent": True,
    "maxCharacters": 8000,
})

pages = list(client.dataset(run["defaultDatasetId"]).iterate_items())
context = "\n\n---\n\n".join(p.get("markdown", "") for p in pages)
# feed `context` into your embedding / prompt pipeline
```

## Save each page as a .md file

```python
run = client.actor("logiover/url-to-markdown").call(run_input={
    "urls": ["https://example.com/a", "https://example.com/b"],
})

for i, page in enumerate(client.dataset(run["defaultDatasetId"]).iterate_items()):
    with open(f"page-{i}.md", "w", encoding="utf-8") as f:
        f.write(page.get("markdown") or "")
```

Docs: https://docs.apify.com/api/client/python/
