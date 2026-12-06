# Agency Crew

An AI marketing agency that runs inside Claude: **15 specialists** coordinated by **the Architect**.
It was built from scratch around the publicly described idea of "Agency Machine": role-based Claude assistants with one coordinator. None of that product's prompts or materials were used.

| Phase | Specialists |
|---|---|
| Discover | market-researcher, audience-analyst |
| Strategy | brand-strategist, offer-strategist |
| Words | copywriter, ad-copywriter, content-writer, email-marketer |
| Build | landing-page-builder, creative-director, video-editor |
| Grow | traffic-manager, seo-specialist |
| Measure / Client | analytics-analyst, client-success |

## Option A: Claude Code plugin (real subagents)

```
/plugin marketplace add zorrobem/agency-crew
/plugin install agency-crew@agency-crew-marketplace
```

Then, in any project folder:

```
/agency-crew:agency-brief                      # fill in the client brief
/agency-crew:agency launch my online course to busy nurses
```

You can also call a specialist directly: "use the ad-copywriter agent to write 10 hooks for…".
The work is saved to `.agency/`: `brief.md`, `plan.md`, `outputs/`, `site/` (HTML pages), `data/` (your CSVs), and `reports/`.

To use it without the plugin system, copy `agents/*.md` to `~/.claude/agents/` and `skills/architect` to `~/.claude/skills/`.

## Option B: Claude.ai (web or desktop app) Project

1. Create a Project named "Agency Crew".
2. Paste `claude-ai-project/project-instructions.md` into the project instructions.
3. Upload `claude-ai-project/crew-roles.md` and a filled-in `templates/brief.md` (one brief per client) to project knowledge.
4. Chat: "Launch plan for …", or tag a role: "@email-marketer 5-email welcome sequence".

## Customising
Each agent is a single Markdown file. Edit its instructions, its `tools:` list, or add a `model:` line (e.g. `model: haiku` for cheaper roles).
To add a role, add a new file under `agents/` and a row to the Architect's table in `skills/architect/SKILL.md`.
