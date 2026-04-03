# Repo Structure & Publishing

## GitHub Repo Layout

```
repo-name/
├── README.md                       # Repo-level overview and install instructions
└── skills/
    └── skill-name/                 # Directory name = skill name
        ├── SKILL.md                # Required — metadata + instructions
        ├── skill.yaml              # Optional — dependencies only
        └── references/             # Optional — modular deep-dive docs
            ├── topic-a.md
            ├── topic-b.md
            └── ...
```

**Key conventions:**
- The `skills/` directory is at the repo root
- One skill per repo (typical) or multiple skills per repo (monorepo)
- Skill directory name must exactly match the `name` field in SKILL.md
- README.md lives at repo root, not inside the skill directory

## Install Command Format

```bash
hermes skills install <github-user>/<repo-name>/skills/<skill-name>
```

Example:
```bash
hermes skills install jrajasekera/peft-lora-training/skills/peft-lora-training
```

For multi-skill repos:
```bash
hermes skills install myorg/skills-collection/skills/skill-one
hermes skills install myorg/skills-collection/skills/skill-two
```

## README Template

```markdown
# Skill Display Name

Brief description of what this skill provides (1-2 sentences).

## What This Skill Covers

- Bullet point list of key capabilities
- Each point is concrete and specific
- 5-8 items typical

## Installation

### Hermes Agent

\`\`\`bash
hermes skills install owner/repo-name/skills/skill-name
\`\`\`

### Manual

Copy the `skills/skill-name/` directory into your agent's skills directory:

\`\`\`
your-project/
  .claude/skills/skill-name/
    SKILL.md
    skill.yaml
    references/
      ...
\`\`\`

> **Note:** This skill follows the agentskills.io open standard and is
> compatible with Claude Code and other agents that support the format.

## Structure

\`\`\`
skills/skill-name/
  SKILL.md                # Main skill instructions
  skill.yaml              # Metadata
  references/
    file-a.md             # Brief description
    file-b.md             # Brief description
\`\`\`

## License

MIT
```

## Publishing Steps

1. **Create the GitHub repo**
   ```bash
   cd /path/to/skill-repo
   git init
   git add -A
   git commit -m "Initial skill: skill-name"
   ```

2. **Create the remote** (GitHub CLI)
   ```bash
   gh repo create owner/repo-name --public --source=. --push
   ```

   Or via GitHub web UI, then:
   ```bash
   git remote add origin git@github.com:owner/repo-name.git
   git push -u origin main
   ```

3. **Test installation**
   ```bash
   hermes skills install owner/repo-name/skills/skill-name
   ```

4. **Verify** — start a new Hermes session and confirm the skill appears and activates correctly.

## Updating a Published Skill

1. Make changes locally
2. Bump version in SKILL.md frontmatter (and skill.yaml if it exists)
3. Commit and push
4. Users update via:
   ```bash
   hermes skills update skill-name
   ```

## Multi-Skill Repos

If hosting multiple related skills in one repo:

```
skills-collection/
├── README.md                  # Overview of all skills
└── skills/
    ├── skill-one/
    │   ├── SKILL.md
    │   └── references/
    ├── skill-two/
    │   ├── SKILL.md
    │   └── references/
    └── skill-three/
        └── SKILL.md
```

Each skill is independently installable. The repo README should list all available skills with one-line descriptions and install commands.
