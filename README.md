# Claude Skills by Tatul

Practical [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for **n8n automation, AI agents, vibe coding and selling automation services**.

Every skill here started as a talk or lecture worth learning from (Stanford, Y Combinator, n8n, practitioners). I distilled each one into a step-by-step procedure that Claude can follow while you work. The original source is credited and linked at the bottom of every SKILL.md.

Curated and maintained by **Tatul**, an automation and AI-dev freelancer.
LinkedIn [ai-tatul](https://www.linkedin.com/in/ai-tatul/) · GitHub [@TatulAi](https://github.com/TatulAi) · Instagram [@_tatul_gh](https://instagram.com/_tatul_gh)

---

## Skills

### Automation & AI agents

| Skill | Use it when | Based on |
|---|---|---|
| [n8n-agent-human-approval-gates](skills/n8n-agent-human-approval-gates/SKILL.md) | An n8n AI agent can send email, create events or act outside the system and needs a human to approve first | n8n talk, AI Engineer Europe 2026 |
| [n8n-agent-evaluation-loop](skills/n8n-agent-evaluation-loop/SKILL.md) | You need numbers, not manual chat tests, to prove an n8n agent / RAG bot works | FuturMinds tutorial |
| [agent-tool-calling-review](skills/agent-tool-calling-review/SKILL.md) | Designing or debugging an agent's tools (n8n tools, MCP, function calling) | Stanford CS329Z, Lecture 4 |
| [multi-agent-architecture-decision](skills/multi-agent-architecture-decision/SKILL.md) | Deciding between one agent and several, and how to orchestrate them | Stanford CS329Z, Lecture 8 |
| [spec-first-vibe-build](skills/spec-first-vibe-build/SKILL.md) | Before vibe-coding a site, app or feature with a coding agent | Stanford CS193T, Lecture 6 |

### Freelancing & selling automation

| Skill | Use it when | Based on |
|---|---|---|
| [first-clients-outbound-funnel](skills/first-clients-outbound-funnel/SKILL.md) | Landing the first paying clients with manual outreach | Y Combinator Startup School |
| [automation-client-bottleneck-discovery](skills/automation-client-bottleneck-discovery/SKILL.md) | Preparing a first call with a small-business client and scoping what to build | Nick Saraev |
| [value-based-b2b-pricing](skills/value-based-b2b-pricing/SKILL.md) | Putting a price on an automation, AI build or retainer | Y Combinator Startup School |

---

## Install

**Claude Code (plugin marketplace)**

```
/plugin marketplace add TatulAi/claude-skills
/plugin install automation-agent-skills@tatulai-skills
/plugin install automation-freelance-skills@tatulai-skills
```

**skills CLI (Claude Code and other agents)**

```
npx skills add TatulAi/claude-skills
```

**Claude.ai / Claude app**

Download a skill folder, zip it, and upload it under Settings → Capabilities → Skills.

**Manual**

Copy any folder from `skills/` into `~/.claude/skills/`.

---

## How these are made

1. A weekly agent finds strong talks and lectures on my topics.
2. I read the transcript or slides and keep only what is actionable.
3. Each skill says when to use it, gives the procedure, lists common mistakes, and links to the source.
4. Where the source was unclear or incomplete, the skill says so instead of guessing.

The methods belong to their original authors. The skills are my summaries and adaptations, not transcripts.

## Contributing

Found a mistake or have a better step? Open an issue or a pull request.

## License

MIT for the skill text in this repository. See [LICENSE](LICENSE). The talks and lectures referenced belong to their respective authors.
