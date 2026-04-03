# Quality Checklist

Run through every item before publishing. A broken skill wastes more time than a late one.

## Pre-Publish Checklist

### Naming & Metadata

- [ ] `name` field is lowercase, hyphens only, 1-64 chars
- [ ] `name` field matches the parent directory name exactly
- [ ] `description` answers both WHAT the skill does and WHEN to use it
- [ ] `description` is under 1024 characters
- [ ] `version` follows semver (e.g., `1.0.0`)
- [ ] SKILL.md frontmatter parses as valid YAML (test with `python -c "import yaml; yaml.safe_load(open('SKILL.md').read().split('---')[1])"`)

### Metadata Consistency (if skill.yaml exists)

- [ ] `name` matches between SKILL.md and skill.yaml
- [ ] `version` matches between SKILL.md and skill.yaml
- [ ] `description` is not contradictory (ideally identical or skill.yaml omits it)
- [ ] No metadata in skill.yaml that conflicts with SKILL.md frontmatter
- [ ] skill.yaml parses as valid YAML

### Content Quality

- [ ] SKILL.md body is under 5000 tokens
- [ ] SKILL.md has a clear role statement (first paragraph after heading)
- [ ] SKILL.md contains an actionable workflow (not just a reference dump)
- [ ] SKILL.md has a rules section with 5-10 guidelines
- [ ] Quick start section gets a result in 5 or fewer steps

### Reference Files

- [ ] Each reference covers one focused topic
- [ ] References are lean: tables, examples, code blocks — no prose duplication of SKILL.md
- [ ] All cross-references between files resolve (no "see X" pointing to nonexistent files)
- [ ] Reference file names are lowercase-with-hyphens

### Repo Structure

- [ ] `skills/` directory is at repo root
- [ ] Skill directory is inside `skills/`
- [ ] README.md exists at repo root with install command
- [ ] Install command path is correct: `owner/repo/skills/skill-name`

### Installation Test

- [ ] `hermes skills install owner/repo/skills/skill-name` succeeds
- [ ] New Hermes session shows the skill as available
- [ ] Skill activates on expected trigger scenarios
- [ ] Agent can read reference files when needed during execution

## Common Mistakes

| Mistake | Consequence | Fix |
|---------|------------|-----|
| `name` doesn't match directory | Hermes can't find the skill | Rename directory or update `name` field |
| Description says only WHAT, not WHEN | Agent doesn't know when to activate | Add trigger conditions to description |
| SKILL.md over 5000 tokens | Consumes excessive context on activation | Move deep content to reference files |
| Metadata duplicated in SKILL.md and skill.yaml | Values drift over time | Keep metadata in SKILL.md only; skill.yaml for dependencies |
| Reference file duplicates SKILL.md prose | Maintenance burden, contradictions | References should extend, not repeat |
| Frontmatter has unquoted special chars | YAML parse failure | Quote strings with colons, brackets, etc. |
| Missing `---` delimiters | Frontmatter not recognized | Ensure `---` on first line and after YAML block |
| skill.yaml has different version than SKILL.md | Confusing for users and tooling | Update both or remove version from skill.yaml |
| README install path wrong | Users can't install | Verify path matches: `owner/repo/skills/skill-name` |
| Workflow is a flat list of facts | Agent doesn't know the sequence | Restructure as numbered phases with clear order |

## Token Counting

Quick estimate: ~4 characters per token for English text. For precise counting:

```bash
# Using tiktoken (Python)
python -c "
import tiktoken
enc = tiktoken.get_encoding('cl100k_base')
with open('SKILL.md') as f:
    content = f.read().split('---', 2)[2]  # Skip frontmatter
print(f'Body tokens: {len(enc.encode(content))}')
"
```

If tiktoken is unavailable, divide character count by 4 for a rough estimate.
