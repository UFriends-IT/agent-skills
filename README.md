# Ufriends IT — Official AI Agent Skills & IDE Rules

[![Docs](https://img.shields.io/badge/docs-ufriends.com.ng-004687)](https://www.ufriends.com.ng/docs/ai-integration)
[![MCP Server](https://img.shields.io/badge/MCP-npx_%40ufriends%2Fmcp-1E90FF)](https://github.com/UFriends-IT/mcp)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)

Official, battle-tested AI Agent Skills and IDE workspace rules for integrating **Ufriends Developer API v1** (Nigerian wholesale data, airtime, electricity, cable TV, exam PINs, official NIN & BVN verification/slips, and HMAC webhooks) with zero hallucinations and fintech-safe defaults.

## Supported AI Coding Agents

- **Google Antigravity** — `skills/ufriends-api/` + `rules/antigravity/ufriends-api.md`
- **Cursor** — `rules/cursor/ufriends.mdc`
- **Claude Code** — `skills/ufriends-api/SKILL.md` + `rules/claude/CLAUDE.md`
- **Windsurf** — `rules/windsurf/.windsurfrules`

## Quick Install

### Google Antigravity
Copy `skills/ufriends-api/` into your workspace `.agents/skills/ufriends-api/` or global `~/.agents/skills/ufriends-api/`, and drop `rules/antigravity/ufriends-api.md` into `.agents/rules/ufriends-api.md`:

```bash
mkdir -p .agents/skills .agents/rules
git clone --depth 1 https://github.com/UFriends-IT/agent-skills.git /tmp/ufriends-skills
cp -r /tmp/ufriends-skills/skills/ufriends-api .agents/skills/
cp /tmp/ufriends-skills/rules/antigravity/ufriends-api.md .agents/rules/
rm -rf /tmp/ufriends-skills
```

### Cursor
```bash
mkdir -p .cursor/rules
curl -fsSL https://raw.githubusercontent.com/UFriends-IT/agent-skills/main/rules/cursor/ufriends.mdc -o .cursor/rules/ufriends.mdc
```

### Claude Code
```bash
curl -fsSL https://raw.githubusercontent.com/UFriends-IT/agent-skills/main/rules/claude/CLAUDE.md >> CLAUDE.md
```

### Pair with the Official Ufriends MCP Server
- Local stdio: `npx -y @ufriends/mcp`
- Hosted Remote MCP: `https://www.ufriends.com.ng/mcp`
- Official SDKs: `npm install @ufriends/sdk` | `pip install ufriends` | `composer require ufriends/sdk`
