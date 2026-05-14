# my-skills

Claude Code skills by [@Must-be-Ash](https://github.com/Must-be-Ash).

## Skills

| Skill | Command | What it does | Required keys |
|---|---|---|---|
| 🔧 **tools-pulse** | `/tools-pulse` | New open-source tools, MCPs, Claude Code skills ⭐, CLIs, GitHub repos | `EXA_API_KEY` + `XAI_API_KEY` |
| 📡 **tech-pulse** | `/tech-pulse` | Weekly builder Zeitgeist — trending tools, YC launches, funding. Audio briefing. | `EXA_API_KEY` + `XAI_API_KEY` + `ELEVENLABS_API_KEY` |
| 🌍 **world-pulse** | `/world-pulse` | Science, space, health breakthroughs + economy. No politics. Audio briefing. | `EXA_API_KEY` + `ELEVENLABS_API_KEY` |
| 📰 **headlines** | `/headlines` | Global TV-style news from BBC, Reuters, FT, NYT, AP. Free, no keys needed. | None |

## Install

```bash
mkdir -p ~/.claude/skills/tools-pulse ~/.claude/skills/tech-pulse \
         ~/.claude/skills/world-pulse ~/.claude/skills/headlines

curl -fsSL https://raw.githubusercontent.com/Must-be-Ash/my-skills/main/tools-pulse/SKILL.md \
  -o ~/.claude/skills/tools-pulse/SKILL.md

curl -fsSL https://raw.githubusercontent.com/Must-be-Ash/my-skills/main/tech-pulse/SKILL.md \
  -o ~/.claude/skills/tech-pulse/SKILL.md

curl -fsSL https://raw.githubusercontent.com/Must-be-Ash/my-skills/main/world-pulse/SKILL.md \
  -o ~/.claude/skills/world-pulse/SKILL.md

curl -fsSL https://raw.githubusercontent.com/Must-be-Ash/my-skills/main/headlines/SKILL.md \
  -o ~/.claude/skills/headlines/SKILL.md
```

Restart Claude Code to pick up the new skills.

## API Key Setup

### tools-pulse + tech-pulse

Create `~/.config/tools-pulse/.env` and `~/.config/tech-pulse/.env`:

```bash
XAI_API_KEY=xxx          # From console.x.ai — powers Twitter/X search
EXA_API_KEY=xxx          # From exa.ai — 1,000 free searches/month
ELEVENLABS_API_KEY=xxx   # From elevenlabs.io — audio narration (tech-pulse only)
```

### world-pulse

Create `~/.config/world-pulse/.env`:

```bash
EXA_API_KEY=xxx          # From exa.ai — 1,000 free searches/month
ELEVENLABS_API_KEY=xxx   # From elevenlabs.io — audio narration
```

### headlines

No setup needed — uses free RSS feeds from BBC, Reuters, NYT, FT, Guardian.

## Privacy

API keys live in `~/.config/{skill-name}/.env` on your local machine. This repo contains only instruction files, never key values.
