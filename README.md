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

## Install as a Plugin (Recommended)

### Claude Code (per skill or full collection)

Add this repository as a marketplace once, then install either a single skill or the full collection:

```bash
claude plugin marketplace add Johann11T/agent-skills

# Single skill
claude plugin install web-research@johann-skills

# Or full collection
claude plugin install all-skills@johann-skills
```

Or in a single command (Claude Code v2.1.292+):

```bash
# Single skill
claude plugin install web-research --marketplace Johann11T/agent-skills

# Or full collection
claude plugin install all-skills --marketplace Johann11T/agent-skills
```

Update later:

```bash
claude plugin update web-research@johann-skills
# or
claude plugin update all-skills@johann-skills
```

### OpenAI Codex (full collection)

> Installs all skills in this repository as one plugin bundle. To install only a single skill, see [Install as a Standalone Skill](#install-as-a-standalone-skill) below.

```bash
codex plugin marketplace add Johann11T/agent-skills
```

Then enable/install `johann-agent-skills` from the Plugins Directory in Codex / ChatGPT Desktop.

Update later:

```bash
codex plugin marketplace upgrade johann-skills
```

### Antigravity (full collection)

> Installs all skills in this repository as one plugin bundle. To install only a single skill, see [Install as a Standalone Skill](#install-as-a-standalone-skill) below.

```bash
agy plugin install https://github.com/Johann11T/agent-skills
```

Update later by re-running the same command.

---

## Install as a Standalone Skill

Use this if you only want a single skill.

### Claude Desktop / claude.ai

1. Compress `skills/<skill-name>/` into a `.zip` file containing the `<skill-name>/` folder (with `SKILL.md` inside).
2. Enable **Code Execution** under **Settings > Capabilities**.
3. Upload the `.zip` under **Customize > Skills**.

### OpenAI Codex

Using the built-in `$skill-installer`:

```text
$skill-installer install https://github.com/Johann11T/agent-skills/tree/main/skills/web-research
```

Or copy `skills/<skill-name>/` into `~/.codex/skills/<skill-name>/` (global) or `.codex/skills/<skill-name>/` (project).

### Antigravity

Copy `skills/<skill-name>/` into `~/.gemini/config/skills/<skill-name>/` (global) or `.agents/skills/<skill-name>/` (project).

### Claude Code

Copy `skills/<skill-name>/` into `~/.claude/skills/<skill-name>/` (global) or `.claude/skills/<skill-name>/` (project).

## License

MIT — see [LICENSE](./LICENSE).
