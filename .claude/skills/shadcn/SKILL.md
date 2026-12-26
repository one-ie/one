---
name: shadcn
description: shadcn/ui under the ONE 6-token design system — CSS var tokens only, no hex, add components via the CLI. Invoke when editing src/components/ui/ or adding a primitive.
---

# shadcn/ui on six tokens

The primitives in `site/src/components/ui/` are vendored shadcn, restyled to read the six tokens in `Layout.astro`.

## The token rule

Use `bg-background`, `text-font`, `bg-primary text-on-primary` and the rest of `.claude/rules/design.md`. Muted text is `text-font/60`, faint is `text-font/40`, a border is `border-font/10`. Never a hex colour, a raw `hsl()` or a Tailwind palette class like `bg-zinc-500`: the build strips that palette, so the class emits no CSS.

## Adding a component

```bash
cd site && bunx shadcn@latest add dialog
```

There is no `components.json` yet, so the first run asks to make one: components in `@/components/ui`, helpers in `@/lib/utils`. Then read the new file and swap every palette class and fixed colour for a token before you commit.

## Don't

- Don't import ONE or the SDK in `ui/`. Primitives stay pure.
- Don't add a seventh colour token. Compose from the six and the invariants (white, black, transparent, destructive, success).
