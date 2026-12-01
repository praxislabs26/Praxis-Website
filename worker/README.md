# Optional: AI reply scoring

By default, the "Try it" demo scores replies **in the browser** (`praxisEvaluate` in `index.html`). This is free and instant, but it's still rule-based: it recognises patterns rather than truly reading the email.

This folder has a tiny Cloudflare Worker that sends each reply to Claude with the full Praxis rubric, so replies are scored the way a human reader would score them. The site falls back to the in-browser scorer automatically if the Worker is slow or down.

## Set it up (about 10 minutes)

1. Get an API key at https://console.anthropic.com.
2. Install Node.js, then in this folder run:
   ```
   npx wrangler login
   npx wrangler deploy worker.js --name praxis-scorer --compatibility-date 2026-12-01
   npx wrangler secret put ANTHROPIC_API_KEY --name praxis-scorer
   ```
3. Copy the URL that `deploy` prints (e.g. `https://praxis-scorer.<you>.workers.dev`).
4. In `index.html`, set `var EVAL_ENDPOINT='https://praxis-scorer.<you>.workers.dev';` and push.

The report then shows "AI-scored".

## Things to know

- **Cost:** each reply is one small model call (fractions of a penny with Haiku), but anyone can type into the demo. Set a monthly spend limit in the Anthropic console.
- **Abuse:** the Worker only accepts requests from `praxislabs26.github.io` and caps replies at 1,500 characters. For real traffic, add Cloudflare rate limiting (a free rule: e.g. 20 requests per minute per IP).
- **Custom domain:** if you move the site to your own domain, add it to `ALLOWED_ORIGINS` in `worker.js`.
- The API key lives only in Cloudflare. Never put it in `index.html`.
