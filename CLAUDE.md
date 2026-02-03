# Gemini CLI Guide Builder

Your job: Read the Gemini CLI documentation and create a complete set of skills that will teach an AI agent to use Gemini CLI like an expert user.

## Sources to Read

Read these thoroughly before creating anything:

### Official Documentation
- https://geminicli.com/docs/ - Main documentation site
- https://geminicli.com - Official homepage

### GitHub Repository
- https://github.com/google-gemini/gemini-cli - Source code and README

### Installation & Setup
- https://github.com/google-gemini/gemini-cli/blob/main/docs/get-started/installation.md
- https://github.com/google-gemini/gemini-cli/blob/main/docs/get-started/authentication.md
- https://github.com/google-gemini/gemini-cli/blob/main/docs/get-started/configuration.md

### Reference Documentation
- https://github.com/google-gemini/gemini-cli/tree/main/docs/cli - CLI command reference
- https://github.com/google-gemini/gemini-cli/tree/main/docs/tools - Built-in tools
- https://github.com/google-gemini/gemini-cli/tree/main/docs/extensions - MCP extensions
- https://github.com/google-gemini/gemini-cli/blob/main/docs/faq.md
- https://github.com/google-gemini/gemini-cli/blob/main/docs/troubleshooting.md

### Examples & Integration
- https://github.com/google-gemini/gemini-cli/tree/main/docs/examples
- https://github.com/google-gemini/gemini-cli/tree/main/docs/ide-integration
- https://github.com/google-github-actions/run-gemini-cli - GitHub Actions

## Output: Skills

Create skills in the `skills/` directory. Each skill is a folder following this structure:

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name + description)
│   └── Markdown instructions
└── Optional resources:
    ├── scripts/      - Executable code for deterministic tasks
    ├── references/   - Detailed docs to load as needed
    └── assets/       - Templates, examples, etc.
```

### SKILL.md Format

```markdown
---
name: skill-name
description: "What this skill does and WHEN to use it. This is the trigger — be specific about contexts where this skill applies."
---

# Skill Title

Instructions go here...
```

### Key Rules

1. **Description is the trigger** — Must clearly state what the skill does AND when to use it
2. **Keep SKILL.md under 500 lines** — Split details into `references/` files
3. **Progressive disclosure** — Core workflow in SKILL.md, detailed reference material in separate files
4. **Concise > verbose** — Include only what's needed, no fluff
5. **No extra docs** — No README.md, CHANGELOG.md, INSTALLATION.md, etc.
6. **Actionable content** — Real commands, real examples, decision trees for when to use what
7. **Link references from SKILL.md** — Always reference supporting files so they're discoverable

### Skill Organization

Determine the logical skill breakdown based on what you find in the documentation. Consider areas like:
- CLI fundamentals and flags
- Authentication options
- Configuration
- Built-in tools
- MCP extensions
- IDE integration
- Automation patterns

Organize based on what the documentation actually contains.

## Goal

The AI agent using these skills should be able to:
1. Run Gemini CLI interactively like a power user
2. Configure authentication properly
3. Use built-in tools effectively
4. Set up MCP extensions
5. Integrate with IDEs and CI/CD
6. Make informed decisions about when to use which features

## Quality Standards

- Every command/flag mentioned should be accurate (verify against docs)
- Include decision guidance: "Use X when... Use Y when..."
- Cover edge cases and gotchas
- Practical examples for common scenarios

## After Completion

Create a `quick-reference.md` in the root with the most common commands and patterns.
