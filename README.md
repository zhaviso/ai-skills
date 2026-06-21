# ai-skills

Personal collection of [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills) — reusable instructions that extend what Claude can do for specific tasks.

## Skills

| Skill | Description |
| :--- | :--- |
| [saas-ui-polish](skills/saas-ui-polish/SKILL.md) | Catches and fixes "vibe-coded" UI tells in SaaS dashboards, pricing pages, and landing pages (emoji icons, duplicated KPIs, oversized flyouts, confusing pricing tiers, generic charts). |

## Using a skill

Copy the skill's folder into `~/.claude/skills/` to make it available in Claude Code, or reference its path directly when invoking Claude.

```bash
cp -r skills/<skill-name> ~/.claude/skills/
```

## Adding a new skill

Each skill lives in its own folder under `skills/` with a `SKILL.md` containing YAML frontmatter (`name`, `description`) and the instructions Claude follows when the skill triggers. See the [skill-creator skill](https://github.com/anthropics/skills) for guidance on writing new ones.
