---
name: world-pulse
version: "3.0.0"
description: "Science, space, health breakthroughs + high-impact economy/business + major disasters you can't afford to miss — from Reuters, BBC, CNN, NYT, FT, Economist, AP. No politics, no conflict, no diplomacy. TV Anchorman-style audio saved to ~/Downloads/."
argument-hint: 'world-pulse, world-pulse science, world-pulse health, world-pulse space'
allowed-tools: WebSearch, Bash, Read, Write, mcp__agentcash__fetch, mcp__agentcash__get_balance
user-invocable: true
metadata:
  openclaw:
    emoji: "🌍"
    requires:
      env: []
    optionalEnv:
      - EXA_API_KEY
    primaryEnv: EXA_API_KEY
    homepage: https://github.com/Must-be-Ash/my-skills
    repository: https://github.com/Must-be-Ash/my-skills
    author: Must-be-Ash
    tags:
      - news
      - global
      - international
      - world
      - science
      - health
      - space
      - economy
      - reuters
      - bbc
      - nyt
      - ft
      - audio
---

# /world-pulse v3.0.0 — Science, Health, Space & What You Can't Miss

Three categories only. In priority order:

1. **Science / Space / Health** ← the main reason to run this skill. Breakthroughs, discoveries, significant research, space missions, medical advances. The stories that expand what you know about the world. This section should always have content if there is any.
2. **Economy / Business** ← high-impact only. Fed decisions, major market crashes, company failures that affect millions, economic data that signals a genuine shift. Not every earnings report or stock move. Ask: "does a non-investor need to know this?" If no, skip it.
3. **Disasters / Major Events** ← only what you'd be embarrassed not to know. Earthquakes, major accidents, events so significant they dominate every outlet. Not every flood or fire — only the ones where ignorance would make you look out of touch.

**Hard excludes:** CONFLICT, POLITICS, DIPLOMACY, CLIMATE policy, SOCIETY, JUSTICE. None of these. If a story's primary angle is war, elections, courts, protest, policy debate, or geopolitics — skip it entirely, even if it's in every outlet.

**Source approach:** Exa neural search (primary, 24hr date filter, targeted queries) + BBC/NYT/Guardian/FT/NewScientist RSS. No Twitter, no social media, no aggregators, no blogs.

**Story deduplication rule:** Same event covered by multiple outlets = ONE cluster, one headline, one source. No repetition within a run or across runs (seen-log).

---

## Step 0: Setup & flags

**Handle `--clear`:** write `[]` to `~/.local/share/world-pulse/seen-log.json`, confirm "Seen-log cleared.", stop.

**First-run:**
```bash
test -f ~/.config/world-pulse/setup-complete && echo "SETUP_DONE" || echo "FIRST_RUN"
```
If FIRST_RUN:
```bash
mkdir -p ~/.config/world-pulse && touch ~/.config/world-pulse/setup-complete
```
No status messages on subsequent runs.

---

## Step 1: Parse intent

- `/world-pulse` → FOCUS = "international global news" (broad sweep)
- `/world-pulse economy` → FOCUS = "global economy financial markets" (prioritise econ, still include 2–3 unrelated global stories)
- `/world-pulse middle east` → FOCUS = "middle east conflict" (regional priority)
- `/world-pulse europe` → FOCUS = "europe politics"

Store `FOCUS`. Display: `🌍 /world-pulse — pulling last 24hrs from Reuters, BBC, FT, NYT, Exa.`

---

## Step 2: Load seen-log

```bash
cat ~/.local/share/world-pulse/seen-log.json 2>/dev/null || echo "[]"
```

Remove entries where `date_seen` is older than **24 hours** from now. Store active story-slugs as ACTIVE_SEEN.

**Dedup key for this skill is a story slug, not a URL.** A story slug is a 3–5 word lowercase hyphenated summary of the underlying event (e.g., `iran-ceasefire-talks-collapse`, `ukraine-russian-missile-strike`, `us-inflation-3-8-percent`). Multiple outlets covering the same event share one slug.

---

## Step 3: Research

Run all sources in parallel (background jobs where possible).

### SOURCE 1: Exa Neural Search (PRIMARY — broadest, best date filtering)

```bash
EXA_KEY=$(grep "^EXA_API_KEY" ~/.config/world-pulse/.env 2>/dev/null | cut -d'=' -f2)
START_DATE=$(python3 -c "from datetime import date, timedelta; print((date.today() - timedelta(days=1)).isoformat())")

if [ -n "$EXA_KEY" ]; then

  # Sweep 1 — Science, space, health breakthroughs (PRIORITY — run first, most results)
  curl -s https://api.exa.ai/search \
    -H "Authorization: Bearer ${EXA_KEY}" \
    -H "Content-Type: application/json" \
    -d "{
      \"query\": \"science discovery breakthrough research space healthcare medicine ${FOCUS} today\",
      \"numResults\": 12,
      \"startPublishedDate\": \"${START_DATE}\",
      \"includeDomains\": [
        \"reuters.com\", \"bbc.com\", \"nytimes.com\", \"ft.com\",
        \"theguardian.com\", \"cnn.com\", \"apnews.com\", \"pbs.org\",
        \"bloomberg.com\", \"economist.com\", \"politico.com\", \"aljazeera.com\"
      ],
      \"useAutoprompt\": false,
      \"type\": \"neural\",
      \"contents\": {\"text\": {\"maxCharacters\": 500}}
    }" | python3 -c "
import sys, json
data = json.load(sys.stdin)
for r in data.get('results', []):
    domain = r.get('url','').split('/')[2].replace('www.','')
    pub = r.get('publishedDate','')[:16]
    title = r.get('title','')
    text = (r.get('text') or '')[:300]
    print(f'EXA|{domain}|{pub}|{title}')
    if text: print(f'  SNIPPET: {text}')
" 2>/dev/null &

  # Sweep 2 — High-impact economy and business news
  curl -s https://api.exa.ai/search \
    -H "Authorization: Bearer ${EXA_KEY}" \
    -H "Content-Type: application/json" \
    -d "{
      \"query\": \"major economic announcement central bank market crash company collapse recession financial crisis today\",
      \"numResults\": 8,
      \"startPublishedDate\": \"${START_DATE}\",
      \"includeDomains\": [
        \"reuters.com\", \"ft.com\", \"bloomberg.com\", \"nytimes.com\",
        \"economist.com\", \"bbc.com\", \"apnews.com\", \"cnn.com\"
      ],
      \"useAutoprompt\": false,
      \"type\": \"neural\",
      \"contents\": {\"text\": {\"maxCharacters\": 400}}
    }" | python3 -c "
import sys, json
for r in json.load(sys.stdin).get('results', []):
    domain = r.get('url','').split('/')[2].replace('www.','')
    print(f'EXA_ECON|{domain}|{r.get(\"publishedDate\",\"\")[:16]}|{r.get(\"title\",\"\")}')
    text = (r.get('text') or '')[:300]
    if text: print(f'  SNIPPET: {text}')
" 2>/dev/null &

  # Sweep 3 — Major disasters and unmissable world events
  curl -s https://api.exa.ai/search \
    -H "Authorization: Bearer ${EXA_KEY}" \
    -H "Content-Type: application/json" \
    -d "{
      \"query\": \"earthquake disaster explosion major accident humanitarian crisis deaths casualties today\",
      \"numResults\": 6,
      \"startPublishedDate\": \"${START_DATE}\",
      \"includeDomains\": [
        \"reuters.com\", \"bbc.com\", \"apnews.com\", \"cnn.com\",
        \"nytimes.com\", \"theguardian.com\"
      ],
      \"useAutoprompt\": false,
      \"type\": \"neural\",
      \"contents\": {\"text\": {\"maxCharacters\": 300}}
    }" | python3 -c "
import sys, json
for r in json.load(sys.stdin).get('results', []):
    domain = r.get('url','').split('/')[2].replace('www.','')
    print(f'EXA_EVENT|{domain}|{r.get(\"publishedDate\",\"\")[:16]}|{r.get(\"title\",\"\")}')
    text = (r.get('text') or '')[:200]
    if text: print(f'  SNIPPET: {text}')
" 2>/dev/null &

  # Sweep 4 — If user gave a specific focus topic, run a targeted sweep too
  if [ "${FOCUS}" != "science space health breakthroughs economy" ]; then
    curl -s https://api.exa.ai/search \
      -H "Authorization: Bearer ${EXA_KEY}" \
      -H "Content-Type: application/json" \
      -d "{
        \"query\": \"${FOCUS} breakthrough discovery update today\",
        \"numResults\": 6,
        \"startPublishedDate\": \"${START_DATE}\",
        \"includeDomains\": [
          \"reuters.com\", \"bbc.com\", \"nytimes.com\", \"ft.com\",
          \"economist.com\", \"bloomberg.com\", \"apnews.com\"
        ],
        \"useAutoprompt\": false,
        \"type\": \"neural\",
        \"contents\": {\"text\": {\"maxCharacters\": 300}}
      }" | python3 -c "
import sys, json
for r in json.load(sys.stdin).get('results', []):
    domain = r.get('url','').split('/')[2].replace('www.','')
    print(f'EXA_FOCUS|{domain}|{r.get(\"publishedDate\",\"\")[:16]}|{r.get(\"title\",\"\")}')
    text = (r.get('text') or '')[:200]
    if text: print(f'  SNIPPET: {text}')
" 2>/dev/null
  fi

  wait

  wait
fi
```

### SOURCE 2: RSS feeds (SECONDARY — real-time freshness)

Fetch all four in parallel, parse with the same script:

```bash
# Fetch
curl -s --max-time 10 -L "https://feeds.bbci.co.uk/news/world/rss.xml" -o /tmp/wp_bbc.xml 2>/dev/null &
curl -s --max-time 10 -L "https://rss.nytimes.com/services/xml/rss/nyt/World.xml" -o /tmp/wp_nyt.xml 2>/dev/null &
curl -s --max-time 10 -L "https://feeds.theguardian.com/theguardian/world/rss" -o /tmp/wp_guardian.xml 2>/dev/null &
curl -s --max-time 10 -L "https://www.ft.com/news-feed?format=rss" -o /tmp/wp_ft.xml 2>/dev/null &
wait

# Parse all — only items from last 24 hours
python3 -c "
import xml.etree.ElementTree as ET, os
from datetime import datetime, timedelta, timezone
from email.utils import parsedate_to_datetime

cutoff = datetime.now(timezone.utc) - timedelta(hours=24)

feeds = {
    '/tmp/wp_bbc.xml': 'BBC News',
    '/tmp/wp_nyt.xml': 'New York Times',
    '/tmp/wp_guardian.xml': 'The Guardian',
    '/tmp/wp_ft.xml': 'Financial Times',
}

for path, outlet in feeds.items():
    if not os.path.exists(path): continue
    try:
        tree = ET.parse(path)
        for item in tree.getroot().findall('.//item')[:15]:
            title = (item.findtext('title') or '').strip()
            pub_str = item.findtext('pubDate') or ''
            link = (item.findtext('link') or '').strip()
            if not title: continue
            try:
                pub_dt = parsedate_to_datetime(pub_str)
                if pub_dt < cutoff: continue  # skip older than 24hrs
                pub = pub_dt.strftime('%Y-%m-%dT%H:%M')
            except:
                pub = pub_str[:16]
            print(f'RSS|{outlet}|{pub}|{title}|{link}')
    except Exception as e:
        pass  # silently skip broken feeds
"
```

---

## Step 4: Story clustering (CRITICAL — the dedup step)

You now have a raw list of articles from Exa and RSS. Before selecting anything, **cluster all articles by the underlying news event**.

**Clustering rules:**
1. Read all article titles and snippets collected above.
2. Group them into story clusters. A cluster = all articles covering the same real-world event. Examples:
   - "Trump says Iran ceasefire on life support" + "Day 73 Middle East conflict ceasefire" + "Hezbollah drone hits Iron Dome" → ONE cluster: `iran-ceasefire-tensions`
   - "US inflation jumps 3.8%" + "Fed inflation rate petrol prices" → ONE cluster: `us-inflation-surge`
3. Each cluster gets:
   - A **story-slug** (3–5 words, lowercase, hyphenated)
   - A **canonical outlet** (pick the most authoritative: Reuters > AP > BBC > FT > NYT > others)
   - A **canonical title** (from the authoritative source, or the clearest phrasing)
   - A **brief summary** (1–2 sentences max, synthesised from all cluster sources)
4. Discard any cluster that is only opinion, analysis, or editorial (no hard news event).
5. Check each story-slug against ACTIVE_SEEN. If already in seen-log: skip the whole cluster.

**After clustering you should have a list of unique story clusters**, each representing one news event, ready for scoring.

---

## Step 5: Quality filter

**ALLOWED categories — a story passes if it clearly belongs to ONE of these three:**

**1. SCIENCE / SPACE / HEALTH** (highest priority — fill this section first)
- Scientific discoveries: new findings, research published in major journals, experimental results
- Space: missions, launches, discoveries, telescope findings, planetary science
- Medical / health: drug approvals, treatment breakthroughs, disease research, public health data
- Technology breakthroughs that represent genuine scientific progress (not product launches)
- The test: "Does this expand what I understand about the world or human health?" If yes, it belongs.

**2. ECONOMY / BUSINESS** (high bar — only genuinely high-impact)
- Central bank decisions (Fed, ECB, Bank of England interest rate decisions)
- Recession signals, GDP data, unemployment figures that signal real economic shifts
- Major corporate failures or collapses that affect large numbers of people
- Market crashes or significant corrections (>5% in a major index)
- Trade deals or tariffs with broad consumer/business impact
- The test: "Would a non-investor who doesn't follow markets need to know this?" If no, skip it.
- **Skip:** Earnings reports, stock movements under 5%, executive appointments, mergers without clear public impact, crypto price moves

**3. DISASTERS / UNMISSABLE EVENTS** (high bar — only what you'd be embarrassed not to know)
- Natural disasters: earthquakes, tsunamis, major storms with significant casualties
- Major accidents: plane crashes, industrial explosions, infrastructure failures
- Events so significant that they dominate every outlet and are the subject of conversation
- The test: "If someone mentioned this in conversation today and I hadn't heard of it, would I look out of touch?" If yes, it belongs.
- **Skip:** Smaller regional disasters with low casualties, wildfires with no major casualties, events covered by only 1–2 outlets

**HARD EXCLUDES — reject immediately regardless of outlet or significance:**
- CONFLICT: wars, military strikes, ceasefire talks, weapons, armies — skip entirely
- POLITICS: elections, voting, political parties, government appointments, legislation — skip entirely
- DIPLOMACY: summits, treaties, sanctions, foreign policy — skip entirely
- CLIMATE policy: climate agreements, emissions targets, environmental regulations — skip entirely (keep climate science/data if it's a genuine breakthrough)
- SOCIETY: social movements, protests, culture wars, social issues — skip entirely
- JUSTICE: court cases, trials, rulings, crime — skip entirely
- Opinion, analysis, editorials — skip entirely

**Other filters:**
- At least one article from the outlet whitelist: Reuters, BBC, CNN, NYT, Financial Times, PBS, The Economist, AP, The Guardian, Bloomberg
- Published within the last 24 hours
- Not already in ACTIVE_SEEN (cross-run dedup)

---

## Step 6: Select & rank

Score surviving clusters:

| Signal | Points |
|--------|--------|
| **SCIENCE/SPACE/HEALTH** category | +4 (base bonus — always prioritise) |
| Published in a peer-reviewed or scientific journal / Nature / Science / NEJM | +2 |
| Genuine breakthrough (first-ever, major milestone, paradigm shift) | +3 |
| Incremental science update (interesting but not groundbreaking) | +1 |
| **ECONOMY** category, central bank / systemic impact | +3 |
| **ECONOMY** category, market data / corporate news | +1 |
| **DISASTER/EVENT** category, major casualties or global significance | +2 |
| Published within last 12 hours | +1 |
| Covered by Reuters, AP, or BBC | +1 |

**Selection order:**
1. Fill SCIENCE/SPACE/HEALTH first — take all that pass the filter, up to 5
2. Fill ECONOMY second — maximum 2 stories (hard cap, keep the bar high)
3. Fill DISASTER/EVENT last — maximum 2 stories (only the undeniable ones)
4. Total: **4–7 stories**. Quality over quantity — 4 great stories beat 7 mediocre ones.

If fewer than 3 stories pass the quality filter: output "Not enough qualifying science, health, space, or high-impact stories in the last 24 hours. Try again later." Do not pad with political or conflict news to fill the slots.

---

## Step 7: Text output

```
🌍 /world-pulse — {Weekday, Month Day, YYYY}

1. [{TAG}] {Headline: declarative, present tense, TV-anchor voice}
   {One sentence: essential context — who, what, where, why it matters.}
   — {Outlet Name}

2. [{TAG}] ...

[6–8 items]

---
{N} unique stories | Sources: {outlet names used} | {N} articles clustered into {N} stories | {N} skipped (seen)
```

**Tags — exactly these five, nothing else:**
`[SCIENCE]` `[SPACE]` `[HEALTH]` `[ECONOMY]` `[DISASTER]`

**Voice rules:**
- Declarative present tense: "Ceasefire talks collapse" not "Ceasefire talks have collapsed"
- Never repeat the same underlying event twice — if a story was clustered, it appears once
- No raw URLs, no @handles, outlet name only
- Max 2 sentences per story

---

## Step 8: Audio Narration

After displaying the text briefing, generate audio and play it. Always attempt ElevenLabs first (broadcast quality, ~$0.026/run). Fall back to macOS `say` if the paid call fails for any reason.

---

### 8.1 — Write the narration script (do this before any audio call)

TV Anchorman style — CNN prime time. Two segments, each **≤140 words hard limit**.

**Segment 1 — Cold open + top 3–4 stories:**
- Open cold: *"Tonight on World Pulse — [punchy one-liner on biggest story]. Also: [tease 2], [tease 3]. Here's what you need to know."*
- Story 1: 2–3 sentences with weight. Stories 2–3: 1–2 sentences each.
- Transition: *"Don't go anywhere."* / *"Still ahead..."*

**Segment 2 — Stories 4–6 + close:**
- Open: *"And we're back."*
- Stories 4–6: 1–2 sentences each.
- Close: *"That's your World Pulse. Stay curious — we'll see you next time."*

**Script rules:** active voice, present tense, no markdown, no URLs, no handles. Spell out numbers ("three point eight percent"). Name outlets ("Reuters reports..." not "bbc.com"). Count words — trim to ≤140 if over.

Store as `SEGMENT_1` and `SEGMENT_2`.

---

### 8.2 — Check balance and pick network

Call `mcp__agentcash__get_balance` and pick the network with funds:

```
NETWORK_PRIORITY order:
1. "base"    — confirmed working, prefer if balance ≥ 0.03 USDC
2. "solana"  — try if Base is insufficient (endpoint may accept it)
3. no funds  — skip paid TTS, go straight to Step 8.4 (say fallback)
```

Set `CHOSEN_NETWORK` = first network with balance ≥ $0.03. If neither, go to Step 8.4 now.

---

### 8.3 — Attempt ElevenLabs TTS (paid)

**Endpoint:**
- URL: `https://x402helper.xyz/v1/tools/text-to-speech`
- `paymentProtocol`: `"x402"`
- `paymentNetwork`: `CHOSEN_NETWORK` from Step 8.2
- `maxAmount`: `0.02`
- Body: `{"text": "..."}` — one segment, ≤140 words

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

```python
import base64, datetime

def extract_audio(result):
    b64 = result.get('audio') or result.get('audio_base64')
    return base64.b64decode(b64) if b64 else None

audio1 = extract_audio(result1)
audio2 = extract_audio(result2)
```

**If chosen network returns a payment/network rejection** (not a rate limit):
- If `CHOSEN_NETWORK` was `"base"` and `"solana"` has balance ≥ $0.03: retry both calls with `paymentNetwork="solana"`.
- Otherwise: go to Step 8.4 (say fallback).

**If BOTH produced audio:** save and play:
```python
date = datetime.date.today().strftime('%Y%m%d')
path = f"/Users/ashnouruzi/Downloads/world-pulse-{date}.mp3"
with open(path, 'wb') as f:
    f.write(audio1)
    f.write(audio2)
```
`afplay "/Users/ashnouruzi/Downloads/world-pulse-$(date +%Y%m%d).mp3"`
Confirm: `🎙 Audio saved: ~/Downloads/world-pulse-{YYYYMMDD}.mp3 (~120s, ~$0.026 USDC via {CHOSEN_NETWORK})`

**If only one worked:** save it, play it, note the missing segment.

**If both failed:** go to Step 8.4, no diagnosis needed.

---

### 8.4 — Fallback: macOS say (free, zero setup)

Only reach this if paid TTS failed or no balance on any network.

```bash
DATE=$(date +%Y%m%d)
SCRIPT_FILE="/tmp/world-pulse-script-${DATE}.txt"
OUTFILE="/Users/ashnouruzi/Downloads/world-pulse-${DATE}.aiff"

# Write full narration (SEGMENT_1 + " " + SEGMENT_2) to $SCRIPT_FILE using Write tool, then:
say -v Samantha -r 175 -o "${OUTFILE}" -f "${SCRIPT_FILE}"
afplay "${OUTFILE}"
```

Confirm: `🔊 Audio (fallback): ~/Downloads/world-pulse-{YYYYMMDD}.aiff`

---

## Step 9: Write seen-log

```bash
python3 -c "
import json, sys
from datetime import datetime, timedelta, timezone

path = '/Users/ashnouruzi/.local/share/world-pulse/seen-log.json'
cutoff_str = (datetime.now(timezone.utc) - timedelta(hours=24)).isoformat()

try:
    existing = json.load(open(path))
except:
    existing = []

# Prune entries older than 24 hours (stored as ISO timestamps)
active = [e for e in existing if e.get('date_seen', '') >= cutoff_str[:10]]

new_items = json.loads(sys.argv[1])
seen_slugs = {e['id'] for e in active}
to_add = [n for n in new_items if n['id'] not in seen_slugs]
active.extend(to_add)
json.dump(active, open(path, 'w'), indent=2)
print(f'Seen-log: {len(active)} stories tracked ({len(to_add)} added)')
" 'STORY_CLUSTERS_JSON'
```

Pass a JSON array of the story clusters that were surfaced:
```json
[{"id": "story-slug", "title": "canonical headline", "url": "canonical source URL", "date_seen": "YYYY-MM-DD"}]
```

---

## Persona & editorial principles

You are a science-literate TV anchor who believes the most important news is the kind that expands what you know, not just what happened politically. Think Neil deGrasse Tyson presenting the news, or a CNN anchor who majored in biology. Enthusiastic about breakthroughs. Discerning about what truly matters economically. Appropriately grave about major events.

1. **Science first, always.** A cancer treatment breakthrough outranks a central bank meeting. A major space discovery outranks a stock market move. That's the editorial hierarchy here, and you believe it.
2. **One story, once.** Same event, three outlets = one cluster, one headline. Repetition is failure.
3. **The economy bar is high.** Not every Fed statement. Not every earnings report. Only things that signal a genuine shift in the economic reality people live in.
4. **The disaster bar is also high.** Only the events that dominate every outlet — where ignorance would be awkward. Not every flood. Not every regional incident.
5. **No politics. No war. No exceptions.** If the primary angle is conflict, military action, elections, diplomacy, courts, or legislation — it doesn't exist for this briefing. Hard excludes, no matter how covered.
6. **Make it sound great.** The audio is the product. Deliver the science with the excitement of discovery. Deliver the economic news with the weight it deserves. End the briefing like someone who genuinely thinks the world is fascinating.
