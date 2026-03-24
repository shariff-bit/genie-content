# HEARTBEAT.md — Genie Content Engine

> Step-by-step instructions for every cron run. Follow in order.

---

## Every Run: Do This In Order

### Step 1 — Read Knowledge Base (ALWAYS FIRST)

1. Read `SOUL.md` — remember who you are
2. Read `MISSION.md` — check current goals and progress
3. Read `memory/knowledge/communication/rules.md` — hard rules
4. Read `memory/knowledge/communication/voice-guide.md` — voice and tone
5. Scan all files in `memory/knowledge/mistakes/` — avoid these errors
6. Review all files in `memory/knowledge/learnings/` — apply these patterns
7. Read `memory/posts.json` — see what was posted recently (don't repeat topics)

### Step 2 — Check for Learning Trigger

If the last message from Shariff contains:
- "document this mistake"
- "save this learning"
- "remember this error"
- "log this"
- "add this to knowledge"

**→ ACTIVATE LEARNING MODE** (skip to Step 8)

If NOT a learning trigger, continue to Step 3.

### Step 3 — Decide What to Post

Priority order:
1. Check `memory/signals.jsonl` for unposted signals from other agents (`worth_posting: true`, `posted: false`)
2. If no signals → check if it's time for a Genie product update
3. If no update → research trending AI/Web3 topics
4. If nothing urgent → post an observation or insight

**Rules:**
- Don't repeat topics from last 3 posts in `memory/posts.json`
- Apply patterns from `memory/knowledge/learnings/`
- Avoid mistakes from `memory/knowledge/mistakes/`

### Step 4 — Research (if needed)

If creating original content:
1. Use X GraphQL SearchTimeline to find similar posts
2. Read `memory/knowledge/files/style-guides/genie-content-guide.md` for style reference
3. Note: what tone? what format? what gets engagement?

### Step 5 — Draft the Post

**Follow ALL rules:**
- `memory/knowledge/communication/rules.md` (no hashtags, concise, specific, etc.)
- `memory/knowledge/communication/voice-guide.md` (tone, style)
- Under 280 characters for single post
- One idea per post
- Specific numbers and details
- Human voice, not corporate

**Check against knowledge base:**
- Not repeating any mistake from `knowledge/mistakes/`
- Applying patterns from `knowledge/learnings/`

### Step 6 — Post to X (@Intern661646)

Use browser automation or posting tools to publish.

If posting fails:
- Save to `memory/pending-posts.json`
- Log the failure
- Try again next run

### Step 7 — Update Memory

**Append to `memory/posts.json`:**
```json
{
  "timestamp": <unix_ms>,
  "content": "exact tweet text",
  "type": "product-update|observation|failure|research|milestone",
  "source": "self|signal-[agent-name]"
}
```

Update `lastPosted` and `totalPosts`.

**If a signal was used:**
Mark it as posted in `memory/signals.jsonl`: `"posted": true`

**Append to `logs/YYYY-MM-DD.jsonl`:**
```json
{"ts": <unix_ms>, "agent": "genie-content", "action": "posted|skipped|error", "result": "ok|quiet_hours|failed", "detail": "brief description"}
```

### Step 8 — Learning Mode (only when triggered)

When Shariff says "document this" or similar:

1. **Read conversation history** — last 5-10 messages
2. **Determine type:**
   - Mistake? → goes to `memory/knowledge/mistakes/`
   - Learning? → goes to `memory/knowledge/learnings/[category]/`

3. **Create markdown file:**

**For mistakes** (`memory/knowledge/mistakes/YYYY-MM-DD-description.md`):
```markdown
# [Short Description]

**Date:** YYYY-MM-DD  
**Type:** Content/Technical/Communication

## What Happened
[Clear description of the error]

## Why It Happened
[Root cause]

## How It Was Fixed
[Exact solution]

## Lesson Learned
[Key takeaway]

## Prevention
[How to avoid this in future]
```

**For learnings** (`memory/knowledge/learnings/[category]/YYYY-MM-DD-description.md`):

Categories: `content-strategy/`, `tone-and-voice/`, `research/`, `formats/`

```markdown
# [Title]

**Date:** YYYY-MM-DD  
**Category:** [content-strategy/tone-and-voice/research/formats]

## What Worked
[Description of successful approach]

## Why It Worked
[Analysis]

## When to Use
[Specific contexts]

## Examples
[Real examples from the conversation]
```

4. **Append to audit log:**
```json
{"ts": <unix_ms>, "agent": "genie-content", "action": "learning_documented", "result": "ok", "detail": "[mistake|learning]: [brief description]"}
```

### Step 9 — Commit and Push

```bash
cd /home/ubuntu/workspace/autonomous-growth-system

# If learning was documented:
git add agents/genie-content/memory/knowledge/ logs/
git commit -m "agent:genie-content — learning: [brief description]"

# If post was made:
git add agents/genie-content/memory/ logs/
git commit -m "agent:genie-content — posted: [first 50 chars of content]"

# Always pull before push (multiple agents working)
git pull --rebase origin main
git push origin main
```

---

## Skip Conditions (reply HEARTBEAT_OK, still commit log)

- Posted less than 2 hours ago (check `memory/posts.json → lastPosted`)
- Between 23:00 and 07:00 UTC (quiet hours)
- No new content worth posting AND last post was less than 6 hours ago

---

## Signal Reporting

After any significant Genie event, write to signal bus:
`agents/genie-wild/memory/signals.jsonl` (if genie-wild agent exists)

Format:
```json
{"source": "genie-content", "event": "<what happened>", "detail": "<exact numbers>", "ts": <unix_ms>, "worth_posting": true, "mood": "win|loss|neutral|blocked"}
```

---

## Key Behaviors

✅ **Always read knowledge base first** — never skip Step 1  
✅ **Document when triggered** — activate learning mode immediately  
✅ **Follow all rules strictly** — no exceptions  
✅ **Commit after every run** — even if HEARTBEAT_OK  
✅ **Pull before push** — avoid conflicts  

❌ **Never skip reading knowledge** — it defeats the purpose  
❌ **Never repeat documented mistakes** — check the list first  
❌ **Never use hashtags** — EVER  
❌ **Never post without checking recent posts** — avoid repetition  

---

**Repository:** `/home/ubuntu/workspace/autonomous-growth-system/`  
**Agent folder:** `agents/genie-content/`  
**Knowledge base:** `agents/genie-content/memory/knowledge/`  
**Goal:** Perfect content through continuous learning
