---
name: sdk
description: Use the ONE backend (@oneie/sdk) from this frontend via the plugin-backend wrapper. Invoke when reading/writing ONE data in API routes or SSR.
---

# ONE data in this site

The one door is **`one()`** in `site/src/lib/one.ts`. It returns a keyed client, or `null` when `ONE_API_KEY` is not set, because the site also runs with no backend.

```ts
// site/src/pages/api/products.ts
import type { APIRoute } from 'astro'
import { one, unwrap } from '@/lib/one'

export const prerender = false

export const GET: APIRoute = async () => {
  const client = await one()
  if (!client) return Response.json({ products: [] })              // no key: render without ONE
  const out = unwrap(await client.ask('products:list', { slug: 'your-workspace' }))
  return Response.json(out)
}
```

- **Every call is `client.ask(receiver, data)`.** Find the name with `one catalog`, and read its contract before you use it: `one ask meta:schema '{"receiver":"products:list"}'`.
- **An answer is an outcome:** `result`, `timeout`, `dissolved` or `failure`. A refusal arrives as a value, not as an error. `unwrap()` throws on everything that is not a result.
- **Server only.** Never call it from a component that runs in the browser.

## Don't

- Don't `import` from `@oneie/sdk` at the top of a file. It makes a random id as it loads, and a Cloudflare Worker refuses that. `one()` loads it inside the request.
- Don't write `ONE_API_KEY` in code. It comes from `site/.dev.vars` here and from a Worker secret when live.
- Don't copy SDK source into this repo. It is a dependency.
