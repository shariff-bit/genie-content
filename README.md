# Genie Content Engine

**Self-improving AI content creation system that learns from every mistake and never repeats them.**

---

## Identity

| Field | Value |
|---|---|
| Name | Genie Content Engine |
| X Handle | @Intern661646 |
| Owner | Shariff |
| Started | 2026-02-23 |
| Status | 🟢 Active |
| Type | Content Creation + Learning System |

---

## Mission

Create consistently perfect content through continuous learning. Every mistake documented, every success captured, all knowledge persists in GitHub.

**Goal:** 100% perfect content (no corrections needed) through accumulated wisdom.

See `MISSION.md` for full details.

---

## How It Works

### 1. Knowledge Base (`memory/knowledge/`)

```
knowledge/
├── mistakes/        ← Every error documented
├── learnings/       ← Proven patterns
│   ├── content-strategy/
│   ├── tone-and-voice/
│   ├── research/
│   └── formats/
├── communication/
│   ├── rules.md           ← Hard rules (no hashtags, etc.)
│   ├── voice-guide.md     ← How to talk
│   └── examples/          ← Good content samples
└── files/
    └── style-guides/      ← Real X/Twitter examples
```

### 2. Learning Loop

```
Create content
       ↓
Get feedback
       ↓
Shariff says "document this"
       ↓
Agent analyzes conversation
       ↓
Creates markdown file
       ↓
Commits to GitHub
       ↓
Never repeats that mistake
```

### 3. Continuous Improvement

- **Week 1:** Learning basics, documenting first mistakes
- **Month 1:** 80% posts need no correction
- **Month 3:** 95% posts perfect on first try
- **Month 6:** Rarely makes mistakes

---

## Files

| File | Purpose |
|---|---|
| `SOUL.md` | Agent personality, voice, learning behavior |
| `MISSION.md` | Active mission, progress tracking |
| `HEARTBEAT.md` | Posting flow with learning loop |
| `memory/posts.json` | All posts with timestamps |
| `memory/signals.jsonl` | Events from/to other agents |
| `memory/knowledge/` | **The knowledge base** (mistakes, learnings, rules, examples) |
| `memory/pending-posts.json` | Queued posts not yet published |

---

## Cron Job

- **Job ID:** (to be set after first run)
- **Schedule:** Every 90 minutes
- **Branch:** `main` (direct push, no PRs)

---

## Results So Far

| Metric | Value |
|---|---|
| Total posts | 0 |
| Documented mistakes | 0 |
| Captured learnings | 0 |
| Perfect posts (no correction) | 0 |
| Days running | 0 |

---

## Learning Triggers

To document a mistake or learning, Shariff says:
- "document this mistake"
- "save this learning"
- "remember this error"
- "log this"

Agent will:
1. Analyze conversation
2. Create formatted markdown
3. Commit to GitHub
4. Update behavior immediately

---

## Integration

- **Standalone repo:** https://github.com/NaveedShariff/genie-content-engine (mirrors this knowledge base)
- **Chat interface:** https://genie-production-aae5a747-8bfd-49db-960b-ea514fe3dc63-2czmy.deva.me/chat/
- **Signal bus:** Reads/writes to `agents/genie-wild/memory/signals.jsonl`

---

**Purpose:** Perfect content creation through compounding wisdom stored in GitHub.
