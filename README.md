# KDPTop Agent Skills

Two [Agent Skills](https://agentskills.io) for Amazon KDP research, backed by live market data from
[KDPTop](https://kdptop.com/?utm_source=github&utm_medium=readme&utm_campaign=kdptop-skills). They work in Claude
(claude.ai, Claude Code, the API), Cursor, Codex and any agent that reads `SKILL.md`.

| Skill | Use it for |
| --- | --- |
| [kdp-niche-research](kdp-niche-research/) | "Is this niche worth writing in?" A verdict with the numbers: opportunity score, review barrier, what sells, new books breaking in, keywords |
| [kdp-competitor-analysis](kdp-competitor-analysis/) | "How does this book or author sell?" Rank, price and review history, estimated sales, an author's release pattern, authors side by side |

## Install

**Claude Code**

```bash
git clone https://github.com/KDPTOP/kdptop-skills ~/.claude/skills/kdptop-skills
```

**Cursor**

```bash
git clone https://github.com/KDPTOP/kdptop-skills ~/.cursor/skills/kdptop-skills
```

**Claude.ai**: download this repository as a zip, then Settings → Capabilities → Skills → Upload skill, once for
each skill folder.

**Any other agent**: copy a skill folder to wherever the agent reads skills from.

## Give the skills data

Either of these:

1. **Connect the KDPTop MCP server** (best: the skill calls the tools directly). Server URL
   `https://kdptop.com/api/mcp`, sign in with OAuth or an API key. Setup for each client:
   [KDPTOP/kdptop-mcp](https://github.com/KDPTOP/kdptop-mcp).
2. **Set an API key**: `export KDPTOP_API_KEY=kdp_your_key`. The skills fall back to the REST API through the small
   script in each skill's `scripts/` folder (Python standard library only).

A free key allows 10 calls a day, enough for one or two niches:
[kdptop.com/developer](https://kdptop.com/developer?utm_source=github&utm_medium=readme&utm_campaign=kdptop-skills).

## Try it

- "Is large print word search for seniors worth publishing? Use KDPTop."
- "Find coloring book categories where a new book can still get on the list."
- "Analyze B0CRQHRDK1: how does it sell and how did its rank move?"
- "Compare Freida McFadden and Colleen Hoover as publishers."

Sales, revenue and royalty figures are estimates from Amazon sales rank, not reported earnings.

MIT license. KDPTop is not affiliated with Amazon.
