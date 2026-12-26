# agents/templates/

Generic starter org. Copy, rename, push. Every file here is a template
showing the format and a reasonable system prompt — not tied to any specific
business.

## The org chart

```
                        ceo
                         │
        ┌────────────────┴────────────────┐
        │                                 │
 marketing/                          community/
 director                            director
   ├── writer                          ├── support  (customer service)
   ├── seo                             └── moderator
   ├── social
   └── ads
```

Beside the org: `code-reviewer`, `marketing-strategist`, `sales-discovery`,
`support-tier1` and `travel-planner`. `booking-consultation` and
`classroom-session` are outlines of a workflow, not agents: each has a
`trigger:` and no `model:`. They run only once you add a fenced `graph` block
with the steps and move them to `ai/workflows/`.

## How to use

1. **Copy the folder** to your own group name:
   ```bash
   cp -r ai/agents/templates ai/agents/<your-org>
   ```

2. **Rename the group** in each frontmatter:
   ```diff
   - group: template
   + group: <your-org>
   ```

3. **Customize prompts** — keep the structure, replace the body with your
   voice, brand, constraints, and boundaries.

4. **Put them live.** Read the plan first, then push:
   ```bash
   one push --dry-run
   one push
   ```

5. **Wire channels**: add a Telegram or Discord token for an agent that
   needs a direct channel.

## The hiring chain

- **Person → CEO**: you hire the CEO
- **CEO → Directors**: the CEO hires the marketing and community directors
- **Directors → Specialists**: each director routes to their team
- **Specialists → Tools**: the leaves do the work

Each link is a membership with a role. What an agent may do follows from its
role; how much work it gets follows from how its past work turned out.

## Pricing

Skills are priced modestly ($0.01-$0.05 per call) as defaults. When you
copy, set prices to what your market will bear.

## Sensitivity

Each agent has a `sensitivity` field (0.0-1.0): how closely it follows the
paths that worked before.

| Role          | Default sensitivity | Why |
|---------------|--------------------:|-----|
| CEO           | 0.8 | Trust-weighted; consequential decisions |
| Director      | 0.7 | Balance of exploration and exploitation |
| Specialist    | 0.5-0.6 | Room to try new approaches |
| Support       | 0.4 | Prefer stable, proven paths |

## Don't

- Don't keep `group: template` in production — collisions are silent
- Don't wire the same Telegram token to two templates — only one gets messages
- Don't expect CEO to do the work. CEO routes; specialists execute
