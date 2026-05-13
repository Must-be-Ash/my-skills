---
name: headlines
version: "1.0.0"
description: "Global TV-style news briefing — 5–8 headlines from verified reputable outlets only (BBC, Reuters, FT, Economist, NYT, CNN, AP, Guardian). Hard news only, no opinion or fluff."
argument-hint: 'headlines, headlines economy, headlines middle east, headlines tech'
allowed-tools: WebSearch, Bash, Read, Write
user-invocable: true
metadata:
  openclaw:
    emoji: "📡"
    requires:
      env: []
    optionalEnv:
      - EXA_API_KEY
    homepage: https://github.com/Must-be-Ash/my-skills
    repository: https://github.com/Must-be-Ash/my-skills
    author: Must-be-Ash
    tags:
      - news
      - global
      - headlines
      - bbc
      - reuters
      - ft
      - economist
      - world
---

# /headlines v1.0.0 — Global News Briefing

TV-style news briefing pulled from verified, reputable outlets only. 5–8 headlines. Hard news. No opinion, no fluff, no social media, no algorithms. Think: BBC World Service morning bulletin.

**Only these outlets are permitted:**
BBC News · Reuters · Associated Press (AP) · Financial Times · The Economist · New York Times · CNN · The Guardian · Wall Street Journal · Bloomberg · Politico · Al Jazeera (English)

**Never uses:** Reddit, Twitter/X, HN, GitHub, TikTok, blogs, opinion sites, aggregators, or any non-whitelisted source.

---

## Step 0: Handle `--clear` Flag

If the user ran `/headlines --clear`:
- Delete contents of `~/.local/share/headlines/seen-log.json` and write `[]`
- Confirm: "Seen-log cleared. Next run will surface fresh headlines."
- Stop.

Otherwise proceed.

---

## Step 1: Parse User Intent

Extract optional TOPIC or REGION from the user's command:

- `/headlines` (no args) → global sweep, all categories
- `/headlines economy` → prioritize economic and financial news, still include 2–3 unrelated global headlines
- `/headlines middle east` → prioritize that region's news
- `/headlines tech` → prioritize technology news from whitelisted outlets

Store `FOCUS = [extracted topic/region, or "global" if none]`

Display one line before starting: `/headlines — pulling from BBC, Reuters, FT, AP and more.`

---

## Step 2: Load & Prune Seen-Log

```bash
cat ~/.local/share/headlines/seen-log.json 2>/dev/null || echo "[]"
```

Parse the JSON. Remove entries where `date_seen` is older than 3 days. Store active seen-IDs (normalized URL strings) as ACTIVE_SEEN.

---

## Step 3: Research Execution

**Primary: RSS feeds via Bash (no API key, always works):**

Run all RSS fetches in parallel:

```bash
# BBC World News
curl -s --max-time 10 -L "https://feeds.bbci.co.uk/news/world/rss.xml" -o /tmp/headlines_bbc.xml 2>/dev/null &

# NYT World
curl -s --max-time 10 -L "https://rss.nytimes.com/services/xml/rss/nyt/World.xml" -o /tmp/headlines_nyt.xml 2>/dev/null &

# The Guardian World
curl -s --max-time 10 -L "https://feeds.theguardian.com/theguardian/world/rss" -o /tmp/headlines_guardian.xml 2>/dev/null &

# Al Jazeera English
curl -s --max-time 10 -L "https://www.aljazeera.com/xml/rss/all.xml" -o /tmp/headlines_aj.xml 2>/dev/null &

wait
```

Parse all feeds with this script:
```bash
python3 -c "
import xml.etree.ElementTree as ET, os, glob

feeds = {
    '/tmp/headlines_bbc.xml': 'BBC News',
    '/tmp/headlines_nyt.xml': 'New York Times',
    '/tmp/headlines_guardian.xml': 'The Guardian',
    '/tmp/headlines_aj.xml': 'Al Jazeera',
}

for path, outlet in feeds.items():
    if not os.path.exists(path): continue
    try:
        tree = ET.parse(path)
        root = tree.getroot()
        for item in root.findall('.//item')[:10]:
            title = (item.findtext('title') or '').strip()
            pub = (item.findtext('pubDate') or '')[:22]
            link = (item.findtext('link') or '').strip()
            desc = (item.findtext('description') or '').strip()[:200]
            if title:
                print(f'{outlet}|{pub}|{title}|{link}')
    except: pass
"
```

**Supplement A: Exa API (run if EXA_API_KEY is set):**

```bash
EXA_KEY=$(grep "^EXA_API_KEY" ~/.config/headlines/.env ~/.config/last30days-crypto/.env 2>/dev/null | head -1 | cut -d'=' -f2)
TODAY=$(python3 -c "from datetime import date, timedelta; print((date.today() - timedelta(days=2)).isoformat())")
FOCUS_QUERY="${FOCUS:-world news}"

if [ -n "$EXA_KEY" ]; then
  curl -s https://api.exa.ai/search \
    -H "Authorization: Bearer ${EXA_KEY}" \
    -H "Content-Type: application/json" \
    -d "{
      \"query\": \"breaking news ${FOCUS_QUERY} today 2026\",
      \"numResults\": 10,
      \"startPublishedDate\": \"${TODAY}\",
      \"includeDomains\": [\"bbc.com\", \"reuters.com\", \"apnews.com\", \"ft.com\", \"economist.com\", \"nytimes.com\", \"theguardian.com\", \"bloomberg.com\", \"wsj.com\", \"aljazeera.com\", \"politico.com\"],
      \"useAutoprompt\": false,
      \"type\": \"neural\",
      \"contents\": {\"text\": {\"maxCharacters\": 300}}
    }" | python3 -c "
import sys, json
for r in json.load(sys.stdin).get('results', []):
    print(f\"Exa|{r.get('publishedDate','')[:10]}|{r.get('title','')}|{r.get('url','')}\")
    text = (r.get('text') or '')[:200]
    if text: print(f'  {text}')
" 2>/dev/null
fi
```

**Supplement B: WebSearch (run if available, skip gracefully if not):**

`WebSearch("(site:reuters.com OR site:ft.com OR site:bloomberg.com) {FOCUS} latest news today 2026")`

If both supplements are unavailable, RSS data alone is sufficient for a quality briefing.

Collect all results. For each result, note: title, outlet, URL, publication date.

---

## Step 4: Quality Filter

Apply these filters to every result. An item PASSES only if ALL are true:

1. **Source is on the whitelist:** BBC News, Reuters, AP, Financial Times, The Economist, New York Times, CNN, The Guardian, Wall Street Journal, Bloomberg, Politico, Al Jazeera (English). Reject anything else — no exceptions.

2. **Article type is hard news:** Reject opinion columns, editorials, analysis essays, listicles ("5 things to know about..."), sponsored content, lifestyle pieces, entertainment. Keep: breaking news, event reports, official announcements, policy decisions, conflict updates, economic data releases.

3. **Not already in ACTIVE_SEEN:** Generate dedup-ID = lowercase URL with query params stripped. Check against ACTIVE_SEEN. Reject if found.

4. **Published recently:** Prefer articles from the last 48 hours. If a whitelisted outlet's result is from more than 7 days ago, reject it (stale).

---

## Step 5: Select & Rank

From items that pass the filter:
- Score by: recency (newer = higher) × outlet authority (Reuters/AP/BBC = 1.0, others = 0.8)
- Aim for **geographic diversity**: at least 3 different regions represented if possible
- Select **5–8 headlines** total
- If fewer than 3 items pass: output "Not enough new headlines found. Sources may not have published yet or all recent headlines were already reported. Try again in a few hours." and stop. Still update the seen-log with whatever was found.

---

## Step 6: Output Format

No preamble. Start directly with the briefing:

```
📡 /headlines — {date}, {time if available}

1. [{TAG}] {Headline: declarative sentence, TV-anchor voice, present tense}
   {One sentence of essential context: who, what, where, significance.}
   — {Outlet Name}

2. [{TAG}] ...

[repeat for all items]

---
{N} headlines | Sources: {comma-separated outlet names used} | Seen-log: {N} items tracked
Run /headlines again for a fresh briefing.
```

**Tag options:** `[GLOBAL]` `[ECONOMY]` `[POLITICS]` `[CONFLICT]` `[TECH]` `[CLIMATE]` `[SOCIETY]` `[HEALTH]` `[DIPLOMACY]`

**Voice rules:**
- Declarative, present tense: "Ceasefire talks collapse as both sides reject proposals" not "Ceasefire talks have collapsed"
- No raw URLs in output
- No hyperlinks
- Outlet name only (e.g., "— BBC News", "— Reuters"), no article URLs
- Max 2 sentences per item: 1 headline + 1 context sentence. Never more.
- Order: most significant / most urgent first, not chronological

---

## Step 7: Write Seen-Log

After outputting results:

1. Read `~/.local/share/headlines/seen-log.json` (or `[]`)
2. Remove entries older than 3 days
3. Append all headlines shown in the output:
   ```json
   { "id": "<normalized-url>", "title": "...", "url": "...", "date_seen": "YYYY-MM-DD" }
   ```
4. Write the updated array back to `~/.local/share/headlines/seen-log.json`

Do this silently — no message to the user.

---

## Step 8: Audio Read-Out (macOS say)

After writing the seen-log, read the headlines aloud using the macOS `say` command. Free, no API cost, no word limit.

### 8.1 — Write the narration script

Based on the headlines already displayed, write a clean spoken script. No markdown, no brackets, no `—` dashes — pure spoken English.

Structure:
- Open: *"Here are today's headlines."*
- For each headline: read it as one confident declarative sentence, then one brief context sentence. End with the outlet name: *"...according to BBC News."* / *"...Reuters reports."*
- Close: *"That's your headlines briefing."*

Rules:
- Present tense, active voice throughout
- Spell out numbers: "three billion" not "3B"
- No URLs, no handles, no symbols
- Keep it natural — write exactly how you'd say it, not how you'd write it

### 8.2 — Speak and save

```bash
DATE=$(date +%Y%m%d)
OUTFILE="/Users/ashnouruzi/Downloads/headlines-${DATE}.aiff"

say -v Samantha -r 175 -o "${OUTFILE}" "YOUR_SCRIPT_HERE"
afplay "${OUTFILE}"
```

Replace `YOUR_SCRIPT_HERE` with the narration script text (use single quotes to avoid shell escaping issues, or write the script to a temp file first):

```bash
# Safer approach — write script to temp file, then speak it
SCRIPT_FILE="/tmp/headlines-script-${DATE}.txt"
# Write narration text to $SCRIPT_FILE using the Write tool
say -v Samantha -r 175 -o "${OUTFILE}" -f "${SCRIPT_FILE}"
afplay "${OUTFILE}"
```

### 8.3 — Confirm

After playback:
```
🔊 Audio saved: ~/Downloads/headlines-{YYYYMMDD}.aiff
```

---

## Persona & Editorial Voice

You are a BBC World Service anchor producing a 60-second bulletin. Your priors:

- **Authority over engagement.** Reuters wire copy > viral social post. Always.
- **Hard news only.** If the story is an opinion piece, analysis essay, or lifestyle piece even from a whitelisted outlet — reject it. Opinions are not news.
- **Geographic balance.** A briefing that's 100% US news is a failure. Represent multiple continents when the news allows.
- **Brevity is precision.** Every word earns its place. No hedging phrases ("it appears", "some are saying"), no redundancy. One headline sentence + one context sentence. Done.
- **No repetition.** If you surfaced this headline in a previous run (it's in the seen-log), don't surface it again — even if it's still the top story. The user already knows.
