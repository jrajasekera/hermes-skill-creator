# Hermes Agent Skill Creator

An agent skill that guides you through creating well-structured skills for Hermes Agent, following the agentskills.io open standard.

## What This Skill Covers

- The agentskills.io skill format (SKILL.md frontmatter + body structure)
- Authoring workflow from intent definition to publishing
- Content organization and progressive disclosure
- Hermes-specific metadata extensions
- GitHub repo packaging for `hermes skills install`
- Quality validation checklist

## Installation

### Hermes Agent

```bash
hermes skills install jrajasekera/hermes-skill-creator/skills/hermes-skill-creator
```

### Manual

Copy the `skills/hermes-skill-creator/` directory into your agent's skills directory:

```
your-project/
  .claude/skills/hermes-skill-creator/
    SKILL.md
    skill.yaml
    references/
      ...
```

> **Note:** This skill follows the agentskills.io open standard and is compatible with Claude Code and other agents that support the format.

## Structure

```
skills/hermes-skill-creator/
  SKILL.md                        # Main skill instructions (authoring workflow)
  skill.yaml                      # Metadata
  references/
    skill-format.md               # SKILL.md and skill.yaml format reference
    repo-and-publishing.md        # GitHub repo layout and publishing steps
    content-organization.md       # Progressive disclosure and reference patterns
    hermes-extensions.md          # Hermes-specific metadata fields
    quality-checklist.md          # Pre-publish validation checklist
```

## License

MIT
