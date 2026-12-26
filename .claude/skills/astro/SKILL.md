---
name: astro
description: Astro 7 conventions for ONE sites — plugin wiring via one.config.ts, OneChat/OneTrack placement, Cloudflare SSR. Invoke when editing .astro files or astro.config.mjs.
---

# Astro in this site

Astro 7 on Cloudflare Workers. Everything below lives in `site/`.

## Config

`one.config.ts` is the control surface: the brand tokens and which plugins mount, through `defineOne({ backend, brand, plugins })`. `astro.config.mjs` loads it as an integration. Add a capability by installing a plugin and adding it to `plugins: []`, not by writing it by hand.

`src/lib/chat-config.ts` holds the workspace, the agent and the on/off switch. Keep the two files apart: `Layout.astro` runs while pages are prerendered, and importing `one.config.ts` there breaks `astro build`.

## Chat and tracking

`Layout.astro` mounts both, once: the chat tag from `embedAttrs(chatConfig)` and `<OneTrack ws={chatConfig.ws} />`. A page never mounts them again. They load from one.ie at runtime, so the site bundles neither.

## Pages and routes

- `output` is `server`, so a page answers per request unless it says `export const prerender = true`. Prerender every page whose words do not change per visitor: it is free and fast.
- An API route is a file in `src/pages/api/` that returns a `Response`. For ONE data use `one()` (skill `sdk`).
- Give every page a title, a description and one H1. The build checks those, the internal links and the image alt text.

## Don't

- Don't import ONE in `src/components/ui/`. shadcn primitives stay pure.
- Don't copy the chat or tracking source in here.
