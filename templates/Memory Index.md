---
tags: [memory, index, system]
---

# Temporal Memory System

Claude Code's persistent memory — organized by time horizon. Recent context is detailed, older context is distilled to key concepts.

## How It Works

| Tier | Scope | Detail Level | Updated |
|---|---|---|---|
| [[Now]] | Last 1h | Full context — current task, blockers, decisions | Every session |
| [[Recent]] | Last 6h | Active threads — what's in progress, next steps | Every few sessions |
| [[Today]] | Last 12-24h | Day summary — tasks completed, key outcomes | End of day |
| [[This Week]] | Last 7 days | Weekly digest — projects touched, patterns noticed | Weekly |
| [[This Month]] | Last 30 days | Monthly arc — major features, architectural shifts | Monthly |
| [[Archive]] | Older | Distilled lessons — stable patterns, preferences, decisions | As needed |

## Reading Order

When resuming work, read **Now** first. If context is stale (>1h old), cascade down: Now → Recent → Today → This Week.

Stop as soon as you have enough context. You rarely need to go past Today.

## Design Principles

- **Cascade up, not duplicate** — when a task completes, its essence moves from Now → Recent → Today, not copied everywhere
- **Prune aggressively** — only keep what future-you actually needs
- **Concepts over timestamps** — "implemented JWT refresh token rotation" > "worked on auth.ts at 2:30pm"
- **Link to source** — reference file paths, PRs, vault notes when relevant
