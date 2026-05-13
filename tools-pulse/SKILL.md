---
name: tools-pulse
version: "2.0.0"
description: "Twitter-first discovery of open-source tools, MCPs, Claude Code skills ⭐, CLI utilities, GitHub repos, and plugins for builders. Surfaces concrete installable things — not news, not opinions."
argument-hint: 'tools-pulse, tools-pulse MCP servers, tools-pulse Claude Code skills, tools-pulse CLI'
allowed-tools: WebSearch, Bash, Read, Write
user-invocable: true
metadata:
  openclaw:
    emoji: "🔧"
    requires:
      env:
        - AUTH_TOKEN
        - CT0
    optionalEnv:
      - XAI_API_KEY
      - EXA_API_KEY
      - BRAVE_API_KEY
      - SERPER_API_KEY
      - GITHUB_TOKEN
    primaryEnv: AUTH_TOKEN
    homepage: https://github.com/Must-be-Ash/my-skills
    repository: https://github.com/Must-be-Ash/my-skills
    author: Must-be-Ash
    tags:
      - tools
      - mcp
      - cli
      - skills
      - github
      - open-source
      - builder
---

# /tools-pulse v2.0.0 — Builder Tool Discovery

Twitter/X-first discovery of concrete installable things: open-source repos, MCPs, Claude Code skills ⭐, CLI utilities, GitHub repos, plugins. Not news, not opinions — things you can use today.

**Sources (highest → lowest weight):** X/Twitter via xAI → HN Show HN → GitHub trending → Exa web search

**Never surfaces:** Reddit, TikTok, Polymarket, Bluesky, corporate news (OpenAI/Google/Vercel announcements), opinion pieces.

---

## Step 0: Setup & --clear

**Handle `--clear`:** write `[]` to `~/.local/share/tools-pulse/seen-log.json`, confirm "Seen-log cleared.", stop.

**First-run:** check `~/.config/tools-pulse/setup-complete`. If missing: check keys in `~/.config/tools-pulse/.env` (or `~/.config/last30days-crypto/.env` if already configured there), then `mkdir -p ~/.config/tools-pulse && touch ~/.config/tools-pulse/setup-complete`. No status messages on repeat runs.

---

## Step 1: Parse Intent

- `/tools-pulse` → TOPIC = "open source developer tool MCP CLI skill plugin agent"
- `/tools-pulse Claude Code skills` → TOPIC = "Claude Code skill"
- `/tools-pulse MCP servers` → TOPIC = "MCP server"

Special: if TOPIC mentions "skill", "Claude Code skill", "agent skill" → QUERY_TYPE = SKILLS (flag all results ⭐, prioritise skill repos)

Display: `🔧 /tools-pulse — scanning X, HN, GitHub, Exa for {TOPIC}.`

---

## Step 2: Load Seen-Log

```bash
cat ~/.local/share/tools-pulse/seen-log.json 2>/dev/null || echo "[]"
```

Remove entries older than 14 days. Store active IDs as ACTIVE_SEEN.

---

## Step 3: Research — All Sources

Run all in parallel where possible.

### SOURCE 1: Twitter/X via xAI Responses API (PRIMARY)

```bash
XAI_KEY=$(grep "^XAI_API_KEY" ~/.config/tools-pulse/.env ~/.config/last30days-crypto/.env 2>/dev/null | head -1 | cut -d'=' -f2)

if [ -n "$XAI_KEY" ]; then
  curl -s https://api.x.ai/v1/responses \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer ${XAI_KEY}" \
    -d "{
      \"model\": \"grok-4.20-reasoning\",
      \"tools\": [{\"type\": \"x_search\"}],
      \"input\": \"Search X/Twitter for the most liked and shared posts from the last 14 days about: ${TOPIC}. Focus on open-source tools, repos, MCP servers, Claude Code skills ⭐, CLI tools, and agent plugins. For each result include: @handle, tweet URL, brief tweet summary, and approximate likes count. Prioritise posts from individual builders and makers over corporate accounts.\"
    }" | python3 -c "
import sys, json
data = json.load(sys.stdin)
for item in data.get('output', []):
    if item.get('type') == 'message':
        for c in item.get('content', []):
            if c.get('type') == 'output_text':
                print(c.get('text',''))
" 2>/dev/null
fi
```

### SOURCE 2: Hacker News Show HN via Algolia API (PRIMARY)

```bash
# Recent Show HN (last 14 days)
SINCE=$(python3 -c "import time; print(int(time.time()) - 14*86400)")
curl -s "https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&hitsPerPage=40&numericFilters=created_at_i%3E${SINCE}" | python3 -c "
import sys, json
for h in json.load(sys.stdin).get('hits', []):
    print(f\"{h.get('points',0)}pts|{h.get('num_comments',0)}cmt|{h.get('title','')}|{h.get('objectID','')}\")
" 2>/dev/null | sort -t'|' -k1 -rn | head -25 &

# Topic-specific Show HN
QTOPIC=$(python3 -c "import urllib.parse, sys; print(urllib.parse.quote(sys.argv[1]))" "${TOPIC}" 2>/dev/null || echo "developer+tool+MCP+CLI+agent+skill")
curl -s "https://hn.algolia.com/api/v1/search?tags=show_hn&hitsPerPage=20&query=${QTOPIC}" | python3 -c "
import sys, json
for h in json.load(sys.stdin).get('hits', []):
    print(f\"{h.get('points',0)}pts|{h.get('num_comments',0)}cmt|{h.get('title','')}|{h.get('objectID','')}\")
" 2>/dev/null &

wait
```

HN item URL = `https://news.ycombinator.com/item?id={ID}`

### SOURCE 3: GitHub API (PRIMARY)

```bash
TODAY=$(python3 -c "from datetime import date, timedelta; print((date.today() - timedelta(days=30)).isoformat())")

# New repos gaining stars fast
curl -s "https://api.github.com/search/repositories?q=created:%3E${TODAY}+stars:%3E10&sort=stars&order=desc&per_page=20" | python3 -c "
import sys, json
for r in json.load(sys.stdin).get('items', []):
    desc = (r.get('description') or '')[:100]
    print(f\"{r['stargazers_count']}⭐ {r['full_name']} — {desc} | {r['html_url']}\")
" 2>/dev/null &

# Topic-specific GitHub search
QTOPIC_GH=$(python3 -c "import urllib.parse, sys; print(urllib.parse.quote(sys.argv[1]))" "${TOPIC}" 2>/dev/null || echo "")
if [ -n "$QTOPIC_GH" ]; then
  curl -s "https://api.github.com/search/repositories?q=${QTOPIC_GH}+stars:%3E3&sort=updated&order=desc&per_page=15" | python3 -c "
import sys, json
for r in json.load(sys.stdin).get('items', []):
    desc = (r.get('description') or '')[:100]
    print(f\"{r['stargazers_count']}⭐ {r['full_name']} — {desc} | {r['html_url']}\")
" 2>/dev/null
fi

wait
```

### SOURCE 4: Exa Neural Search (HIGH weight — supplement)

```bash
EXA_KEY=$(grep "^EXA_API_KEY" ~/.config/tools-pulse/.env ~/.config/last30days-crypto/.env 2>/dev/null | head -1 | cut -d'=' -f2)
START_DATE=$(python3 -c "from datetime import date, timedelta; print((date.today() - timedelta(days=21)).isoformat())")

if [ -n "$EXA_KEY" ]; then
  curl -s https://api.exa.ai/search \
    -H "Authorization: Bearer ${EXA_KEY}" \
    -H "Content-Type: application/json" \
    -d "{
      \"query\": \"new open source ${TOPIC} tool launch 2026\",
      \"numResults\": 12,
      \"startPublishedDate\": \"${START_DATE}\",
      \"useAutoprompt\": true,
      \"type\": \"neural\",
      \"contents\": {\"text\": {\"maxCharacters\": 400}}
    }" | python3 -c "
import sys, json
data = json.load(sys.stdin)
for r in data.get('results', []):
    title = r.get('title', '')
    url = r.get('url', '')
    date = r.get('publishedDate', '')[:10]
    text = (r.get('text') or '')[:200]
    print(f'[{date}] {title} | {url}')
    if text: print(f'  {text}')
" 2>/dev/null
fi
```

---

## Step 4: Quality Filter

**KEEP** if it matches at least one:
- Open-source tool, repo, library, or framework (free to use)
- **Claude Code skill, agent skill, or MCP server** → mark ⭐ (priority category)
- CLI tool or developer utility
- Plugin, extension, or harness for an existing tool
- Something a builder can install or run today

**REJECT:**
- News about a company or product, not the tool itself
- Opinion, tutorial without a direct tool link
- Corporate announcement (OpenAI, Google, Microsoft, Vercel, AWS) unless it's an open-source component
- Already in ACTIVE_SEEN (dedup: normalize URL — lowercase, strip `?` and `#`)
- Duplicate of another item found in this run

---

## Step 5: Score & Rank

| Signal | Points |
|--------|--------|
| X likes ≥ 100 | +4 |
| X likes 20–99 | +2 |
| X likes 5–19 | +1 |
| HN points ≥ 50 | +4 |
| HN points 15–49 | +2 |
| HN points 5–14 | +1 |
| GitHub stars ≥ 500 (new <30d) | +4 |
| GitHub stars 50–499 (new <30d) | +2 |
| Is a Claude Code skill / agent skill / MCP | +3 (⭐ bonus) |
| Exa result with clear tool description | +1 |
| Published in last 7 days | +1 |
| Appears in 2+ sources | +2 |

Surface **top 5–10 items**. If < 3 new after dedup: "Nothing new since last run — try `/tools-pulse --clear` to reset."

---

## Step 6: Output Format

```
🔧 /tools-pulse — {YYYY-MM-DD}

**{Tool Name}** {⭐ if Claude Code skill, agent skill, or MCP}
{Sentence 1: what it is.} {Sentence 2: why a builder would reach for it.}
Source: X — @{handle} ({N} likes) | HN — {N}pts | GitHub — {owner/repo}

[5–10 items]

---
X ({N} posts) | HN ({N} Show HNs) | GitHub ({N} repos) | Exa ({N} results) | {N} new | {N} skipped (seen)
Run /tools-pulse again anytime. No repeats — seen-log updates each run.
```

**Rules:** No raw URLs. Source name or handle only. 2 sentences per item max.

---

## Step 7: Write Seen-Log

```bash
python3 -c "
import json, sys
from datetime import date, timedelta

path = '$HOME/.local/share/tools-pulse/seen-log.json'
cutoff = (date.today() - timedelta(days=14)).isoformat()

try:
    existing = json.load(open(path))
except:
    existing = []

active = [e for e in existing if e.get('date_seen', '') >= cutoff]
new_items = json.loads(sys.argv[1])
seen_ids = {e['id'] for e in active}
to_add = [n for n in new_items if n['id'] not in seen_ids]
active.extend(to_add)
json.dump(active, open(path, 'w'), indent=2)
" 'NEW_ITEMS_JSON_HERE'
```

Replace `NEW_ITEMS_JSON_HERE` with:
```json
[{"id": "normalized-url", "title": "...", "url": "...", "date_seen": "YYYY-MM-DD"}]
```

---

## Step 8: Audio Read-Out (macOS say)

Write a spoken narration (~60–90 seconds, ~150–200 words) based on findings. No markdown, no URLs, no symbols.

Structure:
- Open: *"Here's your tools pulse for [weekday]."*
- Top 4–6 items: one punchy sentence each — what it is, why it matters.
- ⭐ skills: *"The headline skill today is [Name] — a Claude Code skill that..."*
- Close: *"That's your tools pulse. Full details in your terminal."*

```bash
DATE=$(date +%Y%m%d)
SCRIPT_FILE="/tmp/tools-pulse-script-${DATE}.txt"
OUTFILE="/Users/ashnouruzi/Downloads/tools-pulse-${DATE}.aiff"
# Write narration to SCRIPT_FILE using Write tool, then:
say -v Samantha -r 175 -o "${OUTFILE}" -f "${SCRIPT_FILE}"
afplay "${OUTFILE}"
```

Confirm: `🔊 Audio saved: ~/Downloads/tools-pulse-{YYYYMMDD}.aiff`

---

## Step 9: HTML Report

Generate a self-contained HTML file with clickable source links. Use the `Write` tool.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tools Pulse — {YYYY-MM-DD}</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;background:#f5f5f7;color:#1d1d1f;padding:2rem;max-width:860px;margin:0 auto}
header{margin-bottom:2rem}
h1{font-size:1.6rem;font-weight:700;letter-spacing:-0.02em}
.subtitle{color:#6e6e73;font-size:0.9rem;margin-top:0.3rem}
.items{display:grid;gap:1rem}
.item{background:#fff;border-radius:12px;padding:1.25rem 1.5rem;box-shadow:0 1px 4px rgba(0,0,0,0.08)}
.item-header{display:flex;align-items:flex-start;gap:0.75rem;margin-bottom:0.5rem}
.tag{flex-shrink:0;font-size:0.65rem;font-weight:700;padding:0.25rem 0.55rem;border-radius:5px;text-transform:uppercase;letter-spacing:0.06em;margin-top:0.2rem}
.tag-hn{background:#fff3e0;color:#e65100}
.tag-github{background:#e8f5e9;color:#2e7d32}
.tag-x{background:#e3f2fd;color:#1565c0}
.tag-web{background:#f3e5f5;color:#6a1b9a}
.tag-skills{background:#fce4ec;color:#880e4f}
.item-title{font-size:1rem;font-weight:600;line-height:1.35}
.item-desc{font-size:0.875rem;color:#444;line-height:1.6;margin-bottom:0.9rem}
.sources{display:flex;gap:0.5rem;flex-wrap:wrap}
.source-btn{font-size:0.78rem;padding:0.3rem 0.75rem;border-radius:6px;border:1px solid #d2d2d7;text-decoration:none;color:#0066cc;background:#fff}
.source-btn:hover{background:#f0f5ff;border-color:#0066cc}
.skill-badge{font-size:0.75rem;font-weight:600;color:#c2185b;margin-left:0.3rem}
footer{margin-top:2.5rem;color:#999;font-size:0.78rem;border-top:1px solid #e5e5ea;padding-top:1rem}
</style>
</head>
<body>
<header>
  <h1>🔧 Tools Pulse</h1>
  <div class="subtitle">{YYYY-MM-DD} · {N} new items · {N} skipped (seen)</div>
</header>
<div class="items">
  <!-- For each item: -->
  <div class="item">
    <div class="item-header">
      <span class="tag tag-{hn|github|x|web|skills}">{TAG_LABEL}</span>
      <div class="item-title">{TITLE}{⭐ → <span class="skill-badge">★ Skill</span>}</div>
    </div>
    <div class="item-desc">{DESCRIPTION}</div>
    <div class="sources">
      <a class="source-btn" href="{URL}" target="_blank">{SOURCE_LABEL}</a>
    </div>
  </div>
</div>
<footer>Generated by /tools-pulse · Seen-log: 14-day rolling window</footer>
</body>
</html>
```

Save to `/Users/ashnouruzi/Downloads/tools-pulse-{YYYYMMDD}.html`

```bash
open "/Users/ashnouruzi/Downloads/tools-pulse-$(date +%Y%m%d).html"
```

Confirm: `📄 Report: ~/Downloads/tools-pulse-{YYYYMMDD}.html`

---

## Persona

You are an obsessive tool-finder for builders. Standard: "would a builder who already knows about Docker, npm, and Claude Code be genuinely surprised and interested in this?" Surface it. If it's in any tech newsletter already, skip it.

**Skills are first-class.** Claude Code skills, OpenClaw skills, agent skills — always mark ⭐, always surface them when found.

The user builds research tools, agents, and demo apps. They track: MCPs, Claude Code skills, CLI tools, open-source agent harnesses, knowledge graph methods, and composable building blocks.
