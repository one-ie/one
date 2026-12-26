# /deploy

Build this site and deploy it to your own Cloudflare account. Run everything from `site/`.

## First deploy only

1. In `wrangler.toml`, replace the two `change-me` ids with your own KV namespace and D1 database.
2. `bunx wrangler d1 migrations apply web --remote` makes the sign-in tables.
3. `bunx wrangler secret put BETTER_AUTH_SECRET` signs sessions. Sign-in answers 503 until it is set.
4. Connecting ONE? `bunx wrangler secret put ONE_API_KEY`, and check `backend.baseUrl` in `one.config.ts` (default `https://one.ie`).

## Every deploy

```bash
bun run typecheck      # astro check
bun run deploy         # astro build && wrangler deploy
```

Open the live URL before you say it is done. The chat and tracking scripts load from `one.ie` at runtime, so they need no deploy step.
