# claude-temporal-memory

Persistent, time-horizon-aware memory for Claude Code + Obsidian.

Claude loses context between sessions. This fixes it — without bloating your memory file with stale noise.

---

## The Problem

Claude Code's project memory (`MEMORY.md`) is flat. Everything lives at the same level of importance. Over time it becomes:
- Too long to fit in context
- Full of outdated details mixed with stable facts
- Noisy — "worked on auth.ts at 2pm" drowning out "auth uses JWT, refresh tokens stored in httpOnly cookies"

## The Solution: Tiered Temporal Memory

A cascading memory system living in your Obsidian vault. Six tiers, each scoped to a time horizon. Recent context is detailed. Older context is distilled to what actually matters.

```
Now.md         → last ~1h     (full context, current task)
Recent.md      → last ~6h     (active threads, next steps)
Today.md       → last 12-24h  (day summary, key outcomes)
This Week.md   → last 7 days  (digest, patterns)
This Month.md  → last 30 days (major features, architecture)
Archive.md     → older        (stable lessons, never expires)
```

Claude reads `Now.md` first. If it's stale, it cascades down. The system stays dense with signal and light on noise.

---

## Design Principles

**Cascade up, not duplicate** — when a task completes, its essence moves `Now → Recent → Today`, not copied everywhere.

**Prune aggressively** — only keep what future-you actually needs. Delete anything that won't matter tomorrow.

**Concepts over timestamps** — "implemented JWT refresh token rotation" beats "worked on auth.ts at 2:30pm".

**Link to source** — reference file paths, PRs, vault notes when relevant so Claude can navigate.

---

## Setup

### 1. Clone or download the templates

```bash
git clone https://github.com/troypastorel/claude-temporal-memory
```

Copy the `templates/` folder into your Obsidian vault. Recommended location:

```
YourVault/
└── Memory/
    ├── Memory Index.md
    ├── Now.md
    ├── Recent.md
    ├── Today.md
    ├── This Week.md
    ├── This Month.md
    └── Archive.md
```

### 2. Add the memory snippet to Claude Code

Copy the contents of `claude-setup/MEMORY.md` and add it to your project's Claude Code memory file.

By default, Claude Code looks for memory at:
```
~/.claude/projects/<project-path>/memory/MEMORY.md
```

Update the vault path in the snippet to match your Obsidian vault location.

### 3. Start using it

When you start a session, Claude will read `Now.md` first. If the context is stale (>1h old), it cascades down through the tiers automatically.

At the end of sessions, tell Claude to update the memory files. Cascade completed work upward: `Now → Recent → Today`.

---

## Reading Order

```
Now → Recent → Today → This Week → This Month → Archive
```

Stop as soon as you have enough context. You rarely need to go past `Today`.

---

## Update Cadence

| File | When to Update |
|---|---|
| `Now.md` | Every session — overwrite with current task |
| `Recent.md` | Every few sessions — promote from Now, trim stale threads |
| `Today.md` | End of day — summarize what actually got done |
| `This Week.md` | End of week — digest the days, surface patterns |
| `This Month.md` | End of month — major features, architectural shifts |
| `Archive.md` | As needed — stable lessons that never go stale |

---

## Why Obsidian?

- Wikilinks (`[[Now]]`) make navigation instant
- Files stay human-readable and editable
- Vault lives locally — no cloud sync required
- Works alongside your existing notes

Any markdown-based note system works. Obsidian is just what this was built for.

---

## Files

```
claude-temporal-memory/
├── README.md
├── templates/
│   ├── Memory Index.md     # System overview + reading order
│   ├── Now.md              # Last ~1h template
│   ├── Recent.md           # Last ~6h template
│   ├── Today.md            # Last 12-24h template
│   ├── This Week.md        # Last 7d template
│   ├── This Month.md       # Last 30d template
│   └── Archive.md          # Long-term distilled lessons
└── claude-setup/
    └── MEMORY.md           # Drop-in Claude Code memory snippet
```

---

Built for Claude Code + Obsidian. Adapt freely.
