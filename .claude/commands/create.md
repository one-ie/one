# /create

Start a new ONE site from this starter.

```bash
npx oneie create my-app
cd my-app && bun install
cd site && bun run dev        # http://localhost:4321, no key needed
```

Never `npm create one-app`: that package belongs to somebody else.

For a client's site with the front desk wired to their workspace: `npx oneie create site <name> --ws <slug>`. For a shop and nothing else: `npx oneie create shop my-shop`.

## Make it yours

1. **Brand:** `brand.tokens` in `site/one.config.ts`, six colours, space-separated HSL. No hex in components.
2. **Workspace:** `ws` in `site/src/lib/chat-config.ts`. The same file turns the front desk on or off.
3. **Backend:** put `ONE_API_KEY` in `site/.dev.vars` (copy `site/.dev.vars.example`). Without it the site runs on its own.
4. **Plugins:** add a plugin to `plugins` in `site/one.config.ts`. A key alone mounts nothing.
5. **Pages:** add `.astro` files in `site/src/pages/`.
