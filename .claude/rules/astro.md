---
paths:
  - "site/src/**/*.astro"
---

# Astro rules

Astro 7 on Cloudflare Workers. Applies to every `.astro` file under `site/src/`.

- **Type the props.** `interface Props { title: string }`, then `const { title } = Astro.props`.
- **Import with `@/`**, never `../../../`.
- **`output` is `server`.** A page answers per request unless it says `export const prerender = true`. Prerender every
  page whose words do not change per visitor.
- **Ship no JavaScript by default.** A component needs a `client:*` directive only when somebody can press it:

| Directive | Use it for |
|---|---|
| none | everything that only shows something |
| `client:visible` | below the fold |
| `client:idle` | a widget nobody waits for |
| `client:load` | above the fold, and pressed at once |
| `client:only="react"` | a component that cannot render on the server |

- **An island ships everything it imports.** Load a heavy part with `lazy()` when it is first needed, as
  `site/src/components/payments/BuyBox.tsx` does with the card form.
- **Colours come from the tokens** (`.claude/rules/design.md`). Dark mode lightens the brand colours, so a label on a
  brand fill uses `text-on-primary` and never plain white.
- **Give every page a title, a description and one H1.** The build checks those, the internal links and the image alt text.
