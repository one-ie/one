---
name: react19
description: React 19 conventions in ONE sites — client islands, @oneie/react hooks, no useEffect for ONE data. Invoke when editing .tsx components.
---

# React 19 in this site

## Islands, not pages

A `.tsx` runs in the browser only when an `.astro` file mounts it with a directive:

```astro
<Counter client:load />     <!-- starts at once -->
<Chart client:visible />    <!-- starts when it scrolls into view -->
```

With no `client:*` directive it renders to plain HTML and nothing on it can be pressed.

## Where the data comes from

- **ONE data:** read it on the server with `one()` (skill `sdk`), in the `.astro` page or an API route, and pass it to the island as props. Don't `fetch` it in a `useEffect`.
- **An app with signed-in people and live records:** `bun add @oneie/react`, then `useRecords` and `useSaveRecord` inside `OneProvider`. It is not installed here; its README shows the sign-in.

## React 19

- Use Actions, `use()` and transitions for waiting states instead of a row of `useState` flags.
- `children` is slot content. Never use it as a data prop on a `client:only` island: it renders nothing and says nothing.
- Every press calls `emitClick` first (`.claude/rules/ui.md`).
