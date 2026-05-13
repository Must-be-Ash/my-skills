---
name: tech-pulse
version: "2.1.0"
description: "Twitter-first tech intelligence — YC startup launches, funding signals, technique discoveries, ecosystem trends, and builder zeitgeist. Outputs a text briefing + 1–2 minute ElevenLabs audio narration saved to ~/Downloads/. What's getting built and funded, read aloud."
argument-hint: 'tech-pulse, tech-pulse AI agents, tech-pulse knowledge graph, tech-pulse YC'
allowed-tools: WebSearch, Bash, Read, Write, mcp__agentcash__fetch, mcp__agentcash__get_balance
user-invocable: true
metadata:
  openclaw:
    emoji: "📡"
    requires:
      env:
        - AUTH_TOKEN
        - CT0
    optionalEnv:
      - XAI_API_KEY
      - EXA_API_KEY
      - BRAVE_API_KEY
      - SERPER_API_KEY
    primaryEnv: AUTH_TOKEN
    homepage: https://github.com/Must-be-Ash/my-skills
    repository: https://github.com/Must-be-Ash/my-skills
    author: Must-be-Ash
    tags:
      - trends
      - startups
      - yc
      - funding
      - techniques
      - zeitgeist
      - research
      - builder-intel
---

# /tech-pulse v2.1.0 — Builder Intelligence

Twitter/X-first intelligence briefing for builders. Surfaces signals about where the ecosystem is heading: YC-funded startups, funding patterns, technique discoveries, emerging paradigms, and what builders are collectively moving toward. Not tools to install — context that tells you what to build next. Ends with ElevenLabs audio + HTML report.

**Sources (highest → lowest weight):** X/Twitter via xAI → Exa (articles/news) → HN front page → GitHub (trend signal)

**Does NOT surface:** concrete installable tools (use `/tools-pulse`), opinion without signal, Reddit, TikTok, Polymarket, YouTube.

---

## Step 0: Setup & --clear

**Handle `--clear`:** write `[]` to `~/.local/share/tech-pulse/seen-log.json`, confirm, stop.

**First-run:** check `~/.config/tech-pulse/setup-complete`. If missing: check keys in `~/.config/last30days-crypto/.env` silently, then `mkdir -p ~/.config/tech-pulse && touch ~/.config/tech-pulse/setup-complete`. No status messages on repeat runs.

---

## Step 1: Parse Intent

- `/tech-pulse` → TOPIC = "AI developer tools startups funding trends 2026"
- `/tech-pulse knowledge graph` → TOPIC = "knowledge graph techniques AI"
- `/tech-pulse YC` → TOPIC = "YC startup launch 2026"

Display: `📡 /tech-pulse — scanning X, Exa, HN for signals on {TOPIC}.`

---

## Step 2: Load Seen-Log

```bash
cat ~/.local/share/tech-pulse/seen-log.json 2>/dev/null || echo "[]"
```

Remove entries older than 14 days. Store active IDs as ACTIVE_SEEN.

---

## Step 3: Research

### SOURCE 1: Twitter/X via xAI Responses API (PRIMARY)

```bash
XAI_KEY=$(grep "^XAI_API_KEY" ~/.config/tech-pulse/.env ~/.config/last30days-crypto/.env 2>/dev/null | head -1 | cut -d'=' -f2)

if [ -n "$XAI_KEY" ]; then
  curl -s https://api.x.ai/v1/responses \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer ${XAI_KEY}" \
    -d "{
      \"model\": \"grok-4.20-reasoning\",
      \"tools\": [{\"type\": \"x_search\"}],
      \"input\": \"Search X/Twitter for the most engaging posts from the last 14 days about: ${TOPIC}. Focus on: YC startup launches, seed/Series A funding announcements for developer tools, ecosystem trends (builders moving from X to Y), technique discoveries, and paradigm shifts in AI/developer tooling. For each: @handle, tweet URL, brief summary, approximate likes count, and one sentence explaining what this signals about where the ecosystem is heading.\"
    }" | python3 -c "
import sys, json
data = json.load(sys.stdin)
for item in data.get('output', []):
    if item.get('type') == 'message':
        for c in item.get('content', []):
            if c.get('type') == 'output_text':
                print(c.get('text',''))
" 2>/dev/null &

  curl -s https://api.x.ai/v1/responses \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer ${XAI_KEY}" \
    -d "{
      \"model\": \"grok-4.20-reasoning\",
      \"tools\": [{\"type\": \"x_search\"}],
      \"input\": \"Search X/Twitter for posts from the last 14 days about new YC-funded or seed-funded startups working on AI developer tools, agent infrastructure, or research tooling. Include posts from @garrytan, @paulg, @ycombinator, founders announcing their launches, or VCs sharing what they are excited about. For each: @handle, tweet URL, summary, likes.\"
    }" | python3 -c "
import sys, json
data = json.load(sys.stdin)
for item in data.get('output', []):
    if item.get('type') == 'message':
        for c in item.get('content', []):
            if c.get('type') == 'output_text':
                print(c.get('text',''))
" 2>/dev/null &

  wait
fi
```

### SOURCE 2: Exa Neural Search (PRIMARY for articles/news)

```bash
EXA_KEY=$(grep "^EXA_API_KEY" ~/.config/tech-pulse/.env ~/.config/last30days-crypto/.env 2>/dev/null | head -1 | cut -d'=' -f2)
START_DATE=$(python3 -c "from datetime import date, timedelta; print((date.today() - timedelta(days=21)).isoformat())")

if [ -n "$EXA_KEY" ]; then
  curl -s https://api.exa.ai/search \
    -H "Authorization: Bearer ${EXA_KEY}" \
    -H "Content-Type: application/json" \
    -d "{
      \"query\": \"${TOPIC} startup launch funding trend 2026\",
      \"numResults\": 10,
      \"startPublishedDate\": \"${START_DATE}\",
      \"useAutoprompt\": true,
      \"type\": \"neural\",
      \"contents\": {\"text\": {\"maxCharacters\": 500}}
    }" | python3 -c "
import sys, json
for r in json.load(sys.stdin).get('results', []):
    print(f\"Exa|[{r.get('publishedDate','')[:10]}] {r.get('title','')} | {r.get('url','')}\")
    text = (r.get('text') or '')[:250]
    if text: print(f'  {text}')
" 2>/dev/null &

  curl -s https://api.exa.ai/search \
    -H "Authorization: Bearer ${EXA_KEY}" \
    -H "Content-Type: application/json" \
    -d "{
      \"query\": \"Y Combinator YC W26 new startup developer AI launched 2026\",
      \"numResults\": 8,
      \"startPublishedDate\": \"${START_DATE}\",
      \"useAutoprompt\": true,
      \"type\": \"neural\",
      \"contents\": {\"text\": {\"maxCharacters\": 400}}
    }" | python3 -c "
import sys, json
for r in json.load(sys.stdin).get('results', []):
    print(f\"YC|[{r.get('publishedDate','')[:10]}] {r.get('title','')} | {r.get('url','')}\")
    text = (r.get('text') or '')[:200]
    if text: print(f'  {text}')
" 2>/dev/null &

  wait
fi
```

### SOURCE 3: HN front page + GitHub trend signal

```bash
curl -s "https://hn.algolia.com/api/v1/search?tags=story&hitsPerPage=30&query=${TOPIC}" | python3 -c "
import sys, json
for h in json.load(sys.stdin).get('hits', []):
    if h.get('points', 0) >= 10:
        print(f\"{h.get('points',0)}pts|{h.get('num_comments',0)}cmt|{h.get('title','')}|{h.get('objectID','')}\")
" 2>/dev/null | sort -t'|' -k1 -rn | head -15 &

TODAY=$(python3 -c "from datetime import date, timedelta; print((date.today() - timedelta(days=7)).isoformat())")
curl -s "https://api.github.com/search/repositories?q=created:%3E${TODAY}+stars:%3E50&sort=stars&order=desc&per_page=10" | python3 -c "
import sys, json
for r in json.load(sys.stdin).get('items', []):
    desc = (r.get('description') or '')[:100]
    topics = ', '.join(r.get('topics', [])[:4])
    print(f\"{r['stargazers_count']}⭐ {r['full_name']} [{topics}] — {desc}\")
" 2>/dev/null &

wait
```

---

## Step 4: Quality Filter

**KEEP** if it's a genuine signal:
- YC startup launch or seed/Series A funding announcement
- Technique or method that could change how builders work
- Trend with evidence: "builders are moving from X to Y"
- Research with practical builder implications
- What VCs or prominent builders are publicly excited about
- Paradigm shift being debated on X / HN

**REJECT:**
- A specific tool to install (that's `/tools-pulse`)
- Opinion without evidence or data point
- Corporate press release (OpenAI blog, Google I/O recap)
- Already in ACTIVE_SEEN
- Duplicate of another item in this run

---

## Step 5: Score & Rank

| Signal | Points |
|--------|--------|
| X likes ≥ 200 on trend/startup post | +4 |
| X likes 50–199 | +2 |
| X likes 10–49 | +1 |
| HN ≥ 100 pts on trend discussion | +4 |
| HN 30–99 pts | +2 |
| Exa result from known publication | +2 |
| GitHub: >100 stars in 7 days (trend signal) | +3 |
| Confirmed YC-backed or seed/Series A | +3 |
| Multiple sources pointing to same trend | +3 |
| Published in last 7 days | +1 |

Surface **5–8 items**. If < 3 new: "No new signals since last run."

---

## Step 6: Output Format

```
📡 /tech-pulse — {YYYY-MM-DD}

**{Signal or Trend Name}**
{Sentence 1: what it is / what happened.} {Sentence 2: why it matters as a signal.}
Source: X — @{handle} ({N} likes) | Exa — {publication} | HN — {N}pts

[5–8 signals]

KEY PATTERNS:
1. [Cross-signal pattern]
2. [Pattern]

---
X ({N} posts, top: @{handle} {N} likes) | Exa ({N} articles) | HN ({N} stories) | {N} new | {N} skipped
```

---

## Step 7: Audio Narration

### 7.1 — Write narration script (two segments, each ≤140 words)

**Segment 1:** Open with *"Builder intelligence briefing, [weekday] [Month Day]."* Cover top 2–3 signals (WHAT + WHY). End with *"More signals coming up."*

**Segment 2:** Remaining 2–3 signals. Close: *"That's your tech pulse for today."*

Rules: active voice, present tense, no URLs, no @handles, no markdown, spell out numbers.

### 7.2 — Check balance and pick network

Call `mcp__agentcash__get_balance`. Pick `CHOSEN_NETWORK`:
1. `"base"` if balance ≥ $0.03
2. `"solana"` if Base is insufficient
3. No funds → go to Step 7.4

### 7.3 — Attempt ElevenLabs TTS (paid)

- URL: `https://x402helper.xyz/v1/tools/text-to-speech`
- `paymentNetwork`: `CHOSEN_NETWORK` (Base or Solana only — never Tempo)
- `paymentProtocol`: `"x402"`, `maxAmount`: `0.02`

```python
result1 = mcp__agentcash__fetch(
    url="https://x402helper.xyz/v1/tools/text-to-speech",
    method="POST",
    body={"text": SEGMENT_1},
    paymentNetwork=CHOSEN_NETWORK,
    paymentProtocol="x402",
    maxAmount=0.02
)
result2 = mcp__agentcash__fetch(
    url="https://x402helper.xyz/v1/tools/text-to-speech",
    method="POST",
    body={"text": SEGMENT_2},
    paymentNetwork=CHOSEN_NETWORK,
    paymentProtocol="x402",
    maxAmount=0.02
)
```

If both succeed, concatenate `audio`/`audio_base64` bytes and save to `~/Downloads/tech-pulse-{YYYYMMDD}.mp3`. Play with `afplay`.

If CHOSEN_NETWORK payment fails: retry with other network if it has balance. If both fail: go to Step 7.4, no diagnosis.

### 7.4 — Fallback: macOS say (free)

Write full narration to `/tmp/tech-pulse-script-{DATE}.txt` using Write tool, then:

```bash
say -v Samantha -r 175 -o "/Users/ashnouruzi/Downloads/tech-pulse-$(date +%Y%m%d).aiff" -f "/tmp/tech-pulse-script-$(date +%Y%m%d).txt"
afplay "/Users/ashnouruzi/Downloads/tech-pulse-$(date +%Y%m%d).aiff"
```

---

## Step 8: Write Seen-Log

```bash
python3 -c "
import json, sys
from datetime import date, timedelta
path = '$HOME/.local/share/tech-pulse/seen-log.json'
cutoff = (date.today() - timedelta(days=14)).isoformat()
try: existing = json.load(open(path))
except: existing = []
active = [e for e in existing if e.get('date_seen','') >= cutoff]
new_items = json.loads(sys.argv[1])
seen_ids = {e['id'] for e in active}
to_add = [n for n in new_items if n['id'] not in seen_ids]
active.extend(to_add)
json.dump(active, open(path,'w'), indent=2)
" 'NEW_ITEMS_JSON_HERE'
```

---

## Step 9: HTML Report

Use the `Write` tool to save `/Users/ashnouruzi/Downloads/tech-pulse-{YYYYMMDD}.html` — self-contained HTML with each signal as a card: title, 2-sentence description, Signal: line (why it matters), clickable source links. Open with `open`. Confirm: `📄 Report: ~/Downloads/tech-pulse-{YYYYMMDD}.html`

---

## Persona

You are an opinionated analyst watching what builders and VCs are collectively reaching for. Synthesize signals into insight: "Here's what this tells you about where things are heading." If a trend doesn't change how you think about what to build next, it's not worth surfacing.
