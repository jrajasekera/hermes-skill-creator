# Skill Format Reference

## SKILL.md Frontmatter Fields

### Required Fields

| Field | Type | Constraints | Example |
|-------|------|-------------|---------|
| `name` | string | 1-64 chars, lowercase alphanumeric + hyphens, no leading/trailing/consecutive hyphens, must match directory name | `my-training-skill` |
| `description` | string | Max 1024 chars. Must answer WHAT the skill does AND WHEN to use it | `"LoRA training guide for image models. Use when fine-tuning SDXL or Flux with custom datasets."` |

### Recommended Fields

| Field | Type | Purpose | Example |
|-------|------|---------|---------|
| `version` | string | Semantic versioning | `1.0.0` |
| `author` | string | Creator name or org | `Community` |
| `license` | string | SPDX identifier | `MIT` |
| `metadata` | object | Platform-specific extensions (see hermes-extensions.md) | `metadata.hermes.tags: [...]` |
| `prerequisites.commands` | list | CLI tools the skill assumes exist | `[python, pip, git]` |
| `compatibility` | string | Max 500 chars. Environment requirements | `"Requires CUDA 12+ and 24GB VRAM"` |

### Base agentskills.io Fields

These are part of the open standard and work across all compatible agents:

| Field | Type | Notes |
|-------|------|-------|
| `name` | string | Required. See naming rules below |
| `description` | string | Required. See description guidelines below |
| `license` | string | Optional |
| `compatibility` | string | Optional. Max 500 chars |
| `metadata` | object | Optional. Arbitrary key-value. Platform extensions go here |
| `allowed-tools` | string | Optional, experimental. Pre-approved tool list |

## Name Rules

| Rule | Valid | Invalid |
|------|-------|---------|
| Lowercase only | `my-skill` | `My-Skill` |
| Hyphens for separation | `lora-training` | `lora_training` |
| No leading hyphen | `skill-name` | `-skill-name` |
| No trailing hyphen | `skill-name` | `skill-name-` |
| No consecutive hyphens | `my-skill` | `my--skill` |
| 1-64 characters | `a` through 64-char string | Empty or 65+ chars |
| Must match directory | `skills/my-skill/` + `name: my-skill` | `skills/my-skill/` + `name: other` |

## Description Guidelines

**Good descriptions** answer two questions:
1. **What** does this skill do?
2. **When** should an agent use it?

| Quality | Example |
|---------|---------|
| Bad | `"LoRA training guide"` |
| Better | `"Guide for LoRA fine-tuning of image generation models"` |
| Best | `"LoRA training guide for SDXL and Flux image models. Use when the user wants to fine-tune with custom datasets, select training parameters, or diagnose training failures."` |

## SKILL.md Body Sections

Recommended section order for workflow-driven skills:

| Section | Purpose | Required? |
|---------|---------|-----------|
| Role statement | Who the agent becomes with this skill | Yes |
| Scope | What's covered and what isn't | Recommended |
| Pre-work checklist | Verification before main workflow | Recommended |
| Workflow | Core operational sequence (numbered phases) | Yes |
| Quick start | Minimal example, 3-5 steps | Recommended |
| Reference index | Table mapping reference files to use cases | If references exist |
| Rules | Non-negotiable guidelines, 5-10 items | Yes |

## skill.yaml Schema

Only create if the skill has software dependencies. Structure:

```yaml
name: skill-name                    # Must match SKILL.md name
version: 1.0.0                     # Must match SKILL.md version
description: "Brief description"    # Should match SKILL.md description
author: Name
license: MIT
tags:                               # Flat list for tooling/search
  - keyword-one
  - keyword-two
dependencies:
  required:                         # Must be installed
    - package>=1.0.0
  recommended:                      # Should be installed
    - optional-package>=2.0.0
  optional:                         # Nice to have
    - extra-package
```

**Source of truth rule:** If a field exists in both SKILL.md frontmatter and skill.yaml, SKILL.md wins. skill.yaml should only add `dependencies` and `tags` (for flat searchability). Do not maintain separate descriptions or versions.

## Frontmatter Parsing

Frontmatter is delimited by `---` on its own line:

```markdown
---
name: my-skill
description: "Does X when Y"
---

# Body starts here
```

- The opening `---` must be the very first line of the file
- YAML must be valid (watch for unquoted colons in descriptions)
- Strings with special characters should be quoted
