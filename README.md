# my-skills

Claude Code skills by [@Must-be-Ash](https://github.com/Must-be-Ash).

## Skills

| Skill | Command | What it does | Needs API keys? |
|---|---|---|---|
| 🔧 **tools-pulse** | `/tools-pulse` | New open-source tools, MCPs, Claude Code skills ⭐, CLIs, GitHub repos | X/Twitter auth recommended |
| 📡 **tech-pulse** | `/tech-pulse` | Weekly builder Zeitgeist — trending tools, YC launches, funding. Audio briefing. | X/Twitter auth recommended |
| 🌍 **world-pulse** | `/world-pulse` | Science, space, health breakthroughs + economy. No politics. Audio briefing. | EXA_API_KEY optional |
| 📰 **headlines** | `/headlines` | Global TV-style news from BBC, Reuters, FT, NYT, AP. Free, no keys needed. | None required |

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

### tools-pulse + tech-pulse — X/Twitter needed for best results

Create `~/.config/tools-pulse/.env` (or `~/.config/tech-pulse/.env`):

```bash
# X/Twitter — pick one:
AUTH_TOKEN=xxx   # From x.com cookies (F12 → Application → Cookies → auth_token)
CT0=xxx          # Required alongside AUTH_TOKEN
# OR easier:
XAI_API_KEY=xxx  # From console.x.ai — no browser cookies needed

# Web search (recommended — 1,000 free searches/month at exa.ai):
EXA_API_KEY=xxx

# Optional:
GITHUB_TOKEN=xxx    # Better GitHub API rate limits
BRAVE_API_KEY=xxx   # Alternative web search
```

### world-pulse + headlines — minimal or no setup

```bash
# Optional — both skills work without this via RSS feeds:
EXA_API_KEY=xxx
```

`world-pulse` audio uses ElevenLabs (~$0.026/run via agentcash wallet). Falls back to macOS `say` (free) if no wallet balance.

### Already have last30days-crypto installed?

No extra setup needed — skills automatically read from `~/.config/last30days-crypto/.env` as a fallback.

## Privacy

API keys live in `~/.config/{skill-name}/.env` on your local machine. This repo contains only instruction files, never key values.
