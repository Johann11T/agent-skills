# agent-skills

Personal collection of reusable [Agent Skills](https://agentskills.io) compatible with **Claude Code**, **Claude Desktop / claude.ai**, **OpenAI Codex**, and **Antigravity**.

## Available Skills

| Skill | Description |
| --- | --- |
| [`web-research`](./skills/web-research/SKILL.md) | Hybrid web search and page extraction strategy across native web search, SearXNG MCP, and Firecrawl MCP. |

> **Note on `web-research`:** This skill is written primarily for a personal setup running **self-hosted SearXNG and Firecrawl MCP servers with no credit limits**. If you use Firecrawl Cloud (credit-based) or only a subset of these tools, keep your own API quotas in mind or adjust the Firecrawl scraping/crawling rules accordingly.

## Repository Layout

```text
agent-skills/
├── .agents/plugins/
│   └── marketplace.json        # OpenAI Codex marketplace catalog
├── .antigravity-plugin/
│   └── plugin.json             # Antigravity plugin manifest (1-command install)
├── .claude-plugin/
│   └── marketplace.json        # Multi-skill Claude Code marketplace catalog
├── .codex-plugin/
│   └── plugin.json             # OpenAI Codex plugin manifest
├── skills/
│   └── <skill-name>/
│       └── SKILL.md            # Standard Agent Skill definition (+ optional scripts/references/assets)
├── LICENSE
└── README.md
```

## Installation

### Claude Code

Add this repository as a marketplace once, then install individual skills:

```bash
claude plugin marketplace add Johann11T/agent-skills
claude plugin install web-research@johann-skills
```

Or in a single command (Claude Code v2.1.292+):

```bash
claude plugin install web-research --marketplace Johann11T/agent-skills
```

### Claude Desktop / claude.ai

1. Compress `skills/<skill-name>/` into a `.zip` file containing the `<skill-name>/` folder (with `SKILL.md` inside).
2. Enable **Code Execution** under **Settings > Capabilities**.
3. Upload the `.zip` under **Customize > Skills**.

### OpenAI Codex (CLI & Desktop)

**As a plugin marketplace:**

```bash
codex plugin marketplace add Johann11T/agent-skills
# To pull updates later:
codex plugin marketplace upgrade johann-skills
```

Then enable/install `johann-agent-skills` from the Plugins Directory in Codex / ChatGPT Desktop.

**As an individual skill:**

```text
$skill-installer install https://github.com/Johann11T/agent-skills/tree/main/skills/web-research
```

Or copy `skills/<skill-name>/` manually into:
- Global: `~/.codex/skills/<skill-name>/`
- Project: `.codex/skills/<skill-name>/`

### Antigravity

Install as a plugin in one command:

```bash
agy plugin install https://github.com/Johann11T/agent-skills
```

Or install as a skill (copy/symlink `skills/<skill-name>/` into `~/.gemini/config/skills/` or `.agents/skills/`, or point `~/.gemini/config/skills.json` at a local clone of `skills/`).

## License

MIT — see [LICENSE](./LICENSE).
