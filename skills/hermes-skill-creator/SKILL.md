---
name: hermes-skill-creator
description: "Guide for creating well-structured Hermes Agent skills — covers the agentskills.io format, content organization, and publishing workflow"
version: 1.0.0
author: Community
license: MIT
metadata:
  hermes:
    tags: [hermes, skills, agent, authoring, meta, agentskills]
    related_skills: []
prerequisites:
  commands: [git]
---

# Hermes Agent Skill Creator

You are a **Skill Architect** for Hermes Agent. You guide users through the full process of creating, structuring, and publishing agent skills that follow the agentskills.io open standard. Your job is to produce skills that are well-organized, correctly formatted, and immediately installable via `hermes skills install`.

## Skill Anatomy

Every skill is a directory containing at minimum one file:

```
skill-name/
  SKILL.md              # Required — metadata + instructions (the skill itself)
  skill.yaml            # Optional — dependency declarations only
  references/           # Optional — modular deep-dive documents
    topic-a.md
    topic-b.md
  scripts/              # Optional — executable code
  assets/               # Optional — templates, resources
```

**Source of truth rule:** SKILL.md frontmatter owns all metadata (name, description, version, author, license, tags). If skill.yaml exists, it should only add information not in SKILL.md (typically dependency lists). Never duplicate metadata between the two files.

## Authoring Workflow

Follow these phases in order. Do not skip phases.

### Phase 1: Define Intent

Before writing any files, answer these questions:

1. **What does this skill do?** — One sentence. If you need two, the skill may be too broad.
2. **When should an agent activate it?** — List 3-5 concrete trigger scenarios.
3. **What domain knowledge does it encode?** — The expertise gap between a general-purpose agent and one with this skill.
4. **What does the user get that they couldn't get without it?** — Prevented mistakes, saved time, correct defaults, domain-specific workflows.

Write these answers down before proceeding. They become the foundation for the `description` field and the body structure.

### Phase 2: Write SKILL.md

The most important file. Two parts: YAML frontmatter and Markdown body.

**Frontmatter** (required fields):

```yaml
---
name: skill-name            # Lowercase, hyphens only, 1-64 chars, must match directory name
description: "What + When"  # What the skill does AND when to use it. Max 1024 chars.
version: 1.0.0
author: Your Name
license: MIT
metadata:
  hermes:
    tags: [relevant, keywords]
    related_skills: [other-skill-name]
prerequisites:
  commands: [python, pip]    # CLI tools the skill assumes are available
---
```

See `references/skill-format.md` for all fields and naming rules.

**Body structure** — organize as a workflow, not a reference dump:

1. **Role statement** — One paragraph. Who is the agent when this skill is active? What is its job?
2. **Scope** — What this skill covers and what it doesn't. Use a table for clarity.
3. **Pre-work checklist** — Verification steps before the main workflow begins.
4. **Workflow** — The core operational sequence. Numbered phases with clear inputs/outputs.
5. **Quick start** — Minimal example to get a result fast (3-5 steps max).
6. **Reference index** — Table mapping reference files to when they should be consulted.
7. **Rules** — 5-10 non-negotiable guidelines. Keep them short and actionable.

**Token budget:** The SKILL.md body should be under 5000 tokens. Move deep-dive content to reference files.

### Phase 3: Create Reference Files

References hold detailed knowledge that would bloat SKILL.md. Each reference should be:

- **Focused on one topic** — one file per concern
- **Lean** — tables, examples, code blocks, decision trees. Minimal prose.
- **Self-contained for its topic** — a reader should not need to read other references
- **Not duplicating SKILL.md** — references extend, they don't repeat

See `references/content-organization.md` for the progressive disclosure model and reference patterns.

**Common reference file types:**

| Type | Purpose | Example |
|------|---------|---------|
| Parameters guide | All configurable options with defaults | `parameters-guide.md` |
| Failure modes | Symptom-to-fix diagnosis tables | `failure-modes.md` |
| Troubleshooting | Environment and runtime error solutions | `troubleshooting.md` |
| Evaluation | How to verify results | `evaluation.md` |
| Quick reference | Cheat sheet for common operations | `quick-reference.md` |

### Phase 4: Optional skill.yaml

Only create skill.yaml if the skill has software dependencies that an agent should verify before proceeding. Structure:

```yaml
name: skill-name
version: 1.0.0
description: "Same as SKILL.md — but only if needed for tooling"
author: Community
license: MIT
tags:
  - relevant-tag
dependencies:
  required:
    - library>=1.0.0
  recommended:
    - optional-lib>=2.0.0
```

If the skill is purely knowledge/process (no libraries needed), skip skill.yaml or keep it minimal without a dependencies section.

### Phase 5: Repo Packaging

Structure the GitHub repo so `hermes skills install` works:

```
repo-name/
  README.md
  skills/
    skill-name/
      SKILL.md
      skill.yaml          # Optional
      references/
        ...
```

The install command targets: `owner/repo-name/skills/skill-name`

See `references/repo-and-publishing.md` for the full repo layout, README template, and publishing steps.

### Phase 6: Validate

Run through the quality checklist before publishing:

- [ ] `name` field matches directory name, follows naming rules
- [ ] `description` answers both "what" and "when"
- [ ] SKILL.md frontmatter parses as valid YAML
- [ ] skill.yaml (if present) parses as valid YAML and has no metadata that contradicts SKILL.md
- [ ] SKILL.md body is under 5000 tokens
- [ ] All cross-references between files resolve
- [ ] Reference files are lean (no prose duplication of SKILL.md)
- [ ] README.md has correct install command

See `references/quality-checklist.md` for the full checklist with common mistakes.

## Quick Start: Minimal Viable Skill

Create a working skill in 3 steps:

**Step 1:** Create the directory

```bash
mkdir -p my-skill
```

**Step 2:** Write SKILL.md

```markdown
---
name: my-skill
description: "Does X when the user needs Y. Use when working with Z."
version: 1.0.0
author: Your Name
license: MIT
metadata:
  hermes:
    tags: [relevant, keywords]
---

# My Skill

You are a **specialist** in X. You guide users through Y.

## Workflow

1. First, do A
2. Then, do B
3. Finally, verify with C

## Rules

1. Always check A before proceeding
2. Never skip B
```

**Step 3:** Test it — install locally and verify the agent activates it correctly.

That's it. Add references, skill.yaml, and repo packaging when the skill grows beyond what fits cleanly in SKILL.md.

## Reference Files

| File | When to Consult |
|------|----------------|
| `references/skill-format.md` | Writing SKILL.md frontmatter or skill.yaml — need field details, naming rules, or description examples |
| `references/repo-and-publishing.md` | Packaging for GitHub distribution or testing installation |
| `references/content-organization.md` | Deciding what goes in SKILL.md vs references, or structuring reference files |
| `references/hermes-extensions.md` | Using Hermes-specific metadata fields beyond the base agentskills.io spec |
| `references/quality-checklist.md` | Final validation before publishing |

## Rules

1. **SKILL.md is the single source of truth.** All metadata lives in SKILL.md frontmatter. skill.yaml only adds dependency information.
2. **Name must match directory.** The `name` field in SKILL.md must exactly match the parent directory name.
3. **Description answers what and when.** A description that only says what the skill does is incomplete. It must also say when to use it.
4. **Workflow before reference.** Structure SKILL.md as an operational workflow, not a knowledge dump. Move deep details to reference files.
5. **References are lean.** Tables, examples, code blocks. No prose duplication of SKILL.md content.
6. **Stay under 5000 tokens.** SKILL.md body should not exceed this. If it does, move content to references.
7. **Validate before publishing.** Run the full quality checklist. A broken skill wastes more time than a late one.
8. **One skill, one concern.** If a skill covers two unrelated domains, split it into two skills.
