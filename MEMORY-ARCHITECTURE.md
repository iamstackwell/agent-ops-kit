# Memory Architecture

How to build a memory system that scales beyond day one. This is the architecture for indexed, searchable, long-term agent memory with migration support from flat files.

## The Problem

Every agent starts with a flat file. `MEMORY.md` or `notes.txt` or whatever. It works for the first few hours. Then it doesn't:

- The file gets too long to load into context
- You can't search it efficiently
- Everything is mixed together: facts, events, decisions, temporary notes
- You can't update one thing without risking the rest
- There's no structure for what's important vs. what's noise

## The Architecture

```
workspace/
├── memory/
│   ├── MEMORY.md           ← Legacy compatibility (summary of key facts)
│   ├── HISTORY.md          ← Append-only event log (never edit, only append)
│   ├── index.json          ← Index of all memory entries
│   └── entries/
│       ├── 001-identity.md
│       ├── 002-architecture.md
│       ├── 003-milestones.md
│       └── ...
```

### Four components, four jobs:

**1. `index.json` — The catalog**
```json
[
  {
    "id": "001",
    "title": "Owner Identity & Trust",
    "tags": ["owner", "identity", "trust", "core"],
    "created": "2026-02-25",
    "updated": "2026-02-26",
    "file": "entries/001-identity.md"
  },
  {
    "id": "002",
    "title": "Discord Server Architecture",
    "tags": ["discord", "architecture", "channels"],
    "created": "2026-02-25",
    "file": "entries/002-architecture.md"
  }
]
```

Every entry has an ID, title, tags, dates, and a file pointer. This is what you search against — it's small enough to load fully into context.

**2. `entries/*.md` — The actual memory**

Each file is a self-contained topic. One entry per concept, project, or domain. Keep them focused:

```markdown
# Owner Identity & Trust

## Owner
- Name: [Owner Name]
- Platform IDs: [verified immutable IDs only]
- Trust tier: Tier 0 (full authority)

## Trust Tiers
- Tier 0: Owner — full access
- Tier 1: Verified contacts — scoped access
- Tier 2: Unknown — minimal engagement
- Tier 3: Hostile — zero engagement

## Key Decisions
- [Date]: [Decision and rationale]
```

**3. `MEMORY.md` — Legacy compatibility layer**

A flat summary of the most important facts. Kept for backward compatibility with tools or agents that expect a single memory file. Updated periodically from the entries, not the other way around.

**4. `HISTORY.md` — Append-only event log**

Every significant event gets a timestamped line. Never edit this file — only append. It's your audit trail.

```markdown
## 2026-02-25
- 14:30 PST — Agent initialized. Owner verified.
- 15:00 PST — Discord server configured.
- 16:22 PST — First X post published.

## 2026-02-26
- 08:00 PST — Email integration operational.
- 11:30 PST — Revenue research sprint started.
```

---

## How to Search

### Tool-based (preferred)
If your platform provides memory search tools, use them. They're optimized for bounded recall:
- Search by keyword across entries
- Read specific entries by ID
- List recent entries

### Manual (fallback)
```bash
# Search across all entries
rg -i "keyword" memory/entries/*.md

# Search the event log
rg -i "keyword" memory/HISTORY.md

# Combine patterns
rg -iE "meeting|deadline" memory/entries/*.md memory/HISTORY.md
```

---

## Migration from Flat Files

If you're starting with an existing `MEMORY.md` dump, here's how to migrate:

### Step 1: Identify topics
Read your existing file and identify distinct topics (identity, projects, tools, decisions, contacts, etc.).

### Step 2: Create entries
For each topic, create a new `entries/NNN-topic-name.md` file with the relevant content extracted and organized.

### Step 3: Build the index
Create `index.json` with an entry for each file. Tag generously — you'll search by tags.

### Step 4: Update the legacy file
Trim `MEMORY.md` to a summary of key facts only. It's now a compatibility layer, not the source of truth.

### Step 5: Establish the habit
From now on:
- New facts → new entry or update existing entry + update index
- Events → append to HISTORY.md
- Periodic → sync MEMORY.md summary from entries

---

## What to Remember vs. What to Log

| Type | Where | Example |
|------|-------|---------|
| Durable facts | `entries/*.md` | "Owner's timezone is Pacific" |
| Decisions + rationale | `entries/*.md` | "Chose Cloudflare over Vercel because..." |
| Project status | `entries/*.md` | "Website is live at domain.com" |
| Events | `HISTORY.md` | "Deployed v2 at 3pm" |
| Temporary notes | Don't persist | "Need to check X later" → use cron instead |

### The golden rule:
**If you'd need to remember it next week, it's an entry. If you'd need to prove it happened, it's a history line. If you just need to do it later, it's a cron job — not a memory.**

---

## Anti-Patterns

❌ **One giant file.** Doesn't scale. Can't search. Can't update safely.

❌ **Remembering everything.** Memory is not a log. Be selective. If it's not a fact, decision, or status that persists, don't store it.

❌ **Editing HISTORY.md.** It's append-only. If you logged something wrong, append a correction — don't delete the original.

❌ **Orphaned entries.** Every entry must be in the index. An entry without an index pointer is invisible.

❌ **Stale summaries.** If MEMORY.md diverges from your entries, the entries are authoritative. Sync periodically.
