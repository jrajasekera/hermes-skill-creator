# Content Organization

## Progressive Disclosure Model

Skills use three tiers of content, loaded on demand:

| Tier | What | Token Budget | When Loaded |
|------|------|-------------|-------------|
| **1. Metadata** | `name` + `description` from frontmatter | ~100 tokens | At agent startup, for all installed skills |
| **2. Instructions** | Full SKILL.md body | <5000 tokens | When the skill is activated |
| **3. Resources** | Reference files, scripts, assets | As needed | When the agent reads them during execution |

**Why this matters:** Tier 1 is always in context for every conversation. If your description is 500 tokens, that's 500 tokens consumed even when the skill isn't relevant. Keep descriptions concise.

## What Goes in SKILL.md vs References

| Content Type | SKILL.md | Reference File |
|-------------|----------|----------------|
| Role definition | Yes | No |
| Workflow overview | Yes (phases, steps) | No |
| Parameter quick-reference table | Yes (top 5-10 params) | Yes (full table with all params) |
| Code examples | Yes (1 quick-start example) | Yes (comprehensive examples) |
| Decision trees | Yes (simple, 2-3 branches) | Yes (full decision matrix) |
| Failure diagnosis | No | Yes (symptom-to-fix tables) |
| Troubleshooting | No | Yes (error-specific solutions) |
| Architecture deep-dive | No | Yes |
| Evaluation methodology | No | Yes |
| Advanced techniques | No | Yes |

**Rule of thumb:** If removing a section from SKILL.md would leave the workflow incomplete, keep it. If the workflow still makes sense without it, move it to a reference.

## Reference File Patterns

### Pattern: Parameter Guide

```markdown
# Training Parameters

## Core Parameters

| Parameter | Default | Range | Effect |
|-----------|---------|-------|--------|
| learning_rate | 1e-4 | 1e-5 to 1e-3 | Higher = faster but unstable |
| ...

## Recommended Presets

### Quick (for testing)
\`\`\`yaml
learning_rate: 5e-4
epochs: 5
\`\`\`

### Standard (production)
\`\`\`yaml
learning_rate: 1e-4
epochs: 20
\`\`\`
```

### Pattern: Failure Modes

```markdown
# Failure Modes

## Quick Diagnosis

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Loss is NaN | LR too high | Reduce by 10x |
| Output copies input | Overfitting | More data or fewer epochs |
| ...

## Detailed Analysis

### NaN Loss
**Causes:** ...
**Fixes:** ...
```

### Pattern: Troubleshooting

```markdown
# Troubleshooting

## Environment Issues

### Error: `ModuleNotFoundError: No module named 'X'`
**Cause:** Package not installed
**Fix:**
\`\`\`bash
pip install X>=1.0.0
\`\`\`

### Error: `CUDA out of memory`
**Cause:** Batch size too large for GPU VRAM
**Fix:** Reduce batch size or enable gradient checkpointing
```

## Cross-Referencing

Reference files can point to each other. Use consistent phrasing (examples for a hypothetical skill):

- "See failure-modes.md for diagnosis tables."
- "For full parameter details, consult parameters-guide.md."

SKILL.md references files via its reference index table. Reference files should not point back to SKILL.md (to avoid circular dependencies).

## Naming Reference Files

| Convention | Example |
|-----------|---------|
| Lowercase with hyphens | `training-parameters.md` |
| Topic-focused, not section-focused | `failure-modes.md` not `section-7.md` |
| Descriptive but concise | `vram-estimation.md` not `how-to-estimate-vram-for-your-gpu.md` |
