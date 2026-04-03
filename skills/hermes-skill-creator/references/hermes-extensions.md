# Hermes-Specific Extensions

Hermes Agent extends the base agentskills.io spec with additional frontmatter fields under `metadata.hermes` and at the top level. This reference separates verified fields (demonstrated in working skills) from advanced fields (documented but not locally verified).

## Verified Fields

These fields are used in production Hermes skills and confirmed to work:

```yaml
metadata:
  hermes:
    tags: [keyword-one, keyword-two]      # Discovery and categorization
    related_skills: [other-skill-name]    # Cross-references to companion skills
prerequisites:
  commands: [python, pip, git]            # CLI tools the skill expects
```

| Field | Purpose | Format |
|-------|---------|--------|
| `metadata.hermes.tags` | Keywords for search and categorization | List of strings |
| `metadata.hermes.related_skills` | Skills that complement this one | List of skill names |
| `prerequisites.commands` | CLI tools that must be available | List of command names |

### Tags

Tags help Hermes discover and categorize skills. Use lowercase, specific terms:

| Good Tags | Bad Tags |
|-----------|----------|
| `machine-learning`, `lora`, `fine-tuning` | `ML`, `ai`, `cool` |
| `kubernetes`, `helm`, `deployment` | `devops`, `cloud`, `stuff` |
| `react`, `typescript`, `testing` | `frontend`, `code`, `web` |

### Related Skills

Point to skills that work well alongside this one. Users installing your skill may want these too:

```yaml
metadata:
  hermes:
    related_skills: [peft-lora-training, dataset-preparation]
```

## Advanced Fields (Not Locally Verified)

The following fields are documented in Hermes Agent's extended spec but have not been verified in the local codebase. Use them if they fit your needs, but test that Hermes handles them correctly.

### Conditional Activation

Control when a skill appears based on available tools:

```yaml
metadata:
  hermes:
    requires_toolsets: [web]              # Show ONLY when these toolsets are available
    requires_tools: [web_search]          # Show ONLY when these specific tools are available
    fallback_for_toolsets: [browser]      # Show ONLY when these toolsets are UNavailable
    fallback_for_tools: [browser_navigate] # Show ONLY when these tools are UNavailable
```

### Platform Filtering

Restrict skill visibility by operating system:

```yaml
platforms: [macos, linux]                 # Hide on unlisted platforms
```

Valid values: `macos`, `linux`, `windows`

### Environment Variables

Declare environment variables the skill needs:

```yaml
required_environment_variables:
  - name: MY_API_KEY
    prompt: "Enter your API key"
    help: "Get one at https://example.com"
    required_for: "API access"
```

### Credential Files

Declare credential files the skill needs:

```yaml
required_credential_files:
  - path: token.json
    description: "OAuth2 token file"
```

## Claude Code Compatibility Note

Skills following the base agentskills.io spec (just `name` + `description` frontmatter + Markdown body) work in both Hermes Agent and Claude Code. Hermes-specific fields in `metadata.hermes` are safely ignored by Claude Code. Claude Code has its own extensions (`context: fork`, `agent`, `paths`, `model`, etc.) that are likewise ignored by Hermes.

For cross-platform skills, stick to the base spec plus `metadata.hermes` fields. Platform-specific extensions are isolated in the `metadata` namespace and don't conflict.
