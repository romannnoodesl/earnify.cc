# SEO & GEO Operations (operator notes)

Internal notes for maintaining earnify.cc search visibility. This file was moved out of the README so the front page stays focused on using the miners; the content is unchanged.

## Google Search Console
- Already verified. Submit the sitemap at: `https://earnify.cc/sitemap.xml`.

## Bing Webmaster Tools
- Verified via `BingSiteAuth.xml` at the site root. Submit `https://earnify.cc/sitemap.xml` in Bing Webmaster Tools.

## IndexNow (instant Bing/Edge indexing)
- Key file: `5dc532e98f46c3ddcbd4f5df7c71e9c4.txt` (and `IndexNow_<key>.txt`) at the site root.
- `scripts/update-feeds.js` automatically pings `api.indexnow.org` after each blog publish — no manual action needed.

## AI / LLM crawlers (GEO)
- All major AI crawlers (GPTBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended, CCBot, Applebot-Extended, YouBot, Amazonbot, Bytespider) are explicitly allowed in `robots.txt`.
- `llms.txt` at the site root is the machine-readable guide for LLM crawlers — keep it in sync when pages change.

## New blog posts
1. Add topic to `scripts/topics.json` (`"used": false`).
2. Run `node scripts/generate-blog.js && node scripts/update-feeds.js` (or push and let the GitHub Actions workflow run).
