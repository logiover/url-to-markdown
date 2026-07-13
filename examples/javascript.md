# JavaScript examples — URL to Markdown

Call the hosted Actor with the official [`apify-client`](https://docs.apify.com/api/client/js/) for Node.js. This calls `logiover/url-to-markdown` — no Actor source code is involved.

## Install

```bash
npm install apify-client
```

## Convert URLs and read the Markdown

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/url-to-markdown').call({
  urls: [
    'https://en.wikipedia.org/wiki/Model_Context_Protocol',
    'https://en.wikipedia.org/wiki/Large_language_model',
  ],
  onlyMainContent: true,
  includeImages: false,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const page of items) {
  console.log(`# ${page.title} (${page.wordCount} words)`);
  console.log(page.markdown.slice(0, 500));
}
```

## Feed clean Markdown to an LLM (RAG-style)

```javascript
const run = await client.actor('logiover/url-to-markdown').call({
  url: 'https://news.ycombinator.com',
  onlyMainContent: true,
  maxCharacters: 8000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
const context = items.map((p) => p.markdown).join('\n\n---\n\n');
// pass `context` into your embedding or prompt pipeline
```

## Save each page as a .md file

```javascript
import { writeFileSync } from 'node:fs';

const run = await client.actor('logiover/url-to-markdown').call({
  urls: ['https://example.com/a', 'https://example.com/b'],
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
items.forEach((p, i) => writeFileSync(`page-${i}.md`, p.markdown ?? ''));
```

Docs: https://docs.apify.com/api/client/js/
