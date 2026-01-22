# Contributing to Claude Code Best Practices

Thank you for your interest in contributing! This document provides guidelines for contributing to the project.

## How to Contribute

### Reporting Issues

- Use the [GitHub Issues](https://github.com/Ancienttwo/claude-code--best-practice/issues) to report bugs or request features
- Check existing issues before creating a new one
- Provide clear reproduction steps for bugs
- Include Claude Code version and OS information

### Suggesting Enhancements

- Open an issue with the `enhancement` label
- Describe the use case and expected behavior
- Include examples if possible

### Contributing Code

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Make your changes
4. Test your changes locally
5. Commit with clear messages
6. Push to your fork
7. Open a Pull Request

---

## Contribution Types

### Adding a New Agent

Location: `assets/starter-kit/agents/`

Use the template at `assets/templates/agent-template.md`:

```markdown
---
name: agent-name
description: What this agent does. When to use it.
tools: Read, Grep, Glob, Bash  # Limit tools!
model: opus  # or sonnet
---

You are a [role] specialist...

## Your Role
- Specific responsibility 1
- Specific responsibility 2

## Process
1. Step 1
2. Step 2
```

### Adding a New Rule

Location: `assets/starter-kit/rules/`

Use the template at `assets/templates/rule-template.md`:

```markdown
# Rule Name

## Mandatory Checks
- [ ] Check 1
- [ ] Check 2

## Examples

### Good
[Good example]

### Bad
[Bad example]
```

### Adding a New Command

Location: `assets/starter-kit/commands/`

Use the template at `assets/templates/command-template.md`:

```markdown
---
description: What this command does in one line.
---

# Command Name

## What This Command Does
[Explanation]

## When to Use
[Triggers]

## Process
[Steps]
```

### Adding a New Hook

Location: `assets/starter-kit/hooks/`

Use the template at `assets/templates/hooks-template.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "tool == \"Bash\" && tool_input.command matches \"pattern\"",
        "hooks": [{ "type": "command", "command": "#!/bin/bash\n..." }],
        "description": "What this hook does"
      }
    ]
  }
}
```

### Updating Documentation

When updating documentation:

1. Update both English and Chinese versions
2. Keep the structure consistent between languages
3. Update table of contents if adding new sections
4. Verify all links are valid

---

## Pull Request Process

### Title Format

Use conventional commit format:

```text
type(scope): description
```

Types:
- `feat`: New feature (agent, rule, command, hook)
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `chore`: Maintenance tasks

Examples:
- `feat(agents): add database-migration agent`
- `docs(readme): update quick start instructions`
- `fix(hooks): correct matcher pattern for TypeScript check`

### Checklist

Before submitting:

- [ ] Tested changes locally with Claude Code
- [ ] Updated both English and Chinese documentation (if applicable)
- [ ] Followed existing file naming conventions
- [ ] Added description comments in configs
- [ ] No sensitive information (API keys, credentials) included

### Review Process

1. Maintainers will review within 3-5 business days
2. Address any requested changes
3. Once approved, your PR will be merged

---

## Style Guidelines

### Markdown Formatting

- Use ATX-style headers (`#`, `##`, `###`)
- Add blank lines before and after code blocks
- Use fenced code blocks with language specifiers
- Keep line length reasonable (80-120 characters for prose)

### File Naming

- Use lowercase with hyphens: `my-agent-name.md`
- Be descriptive but concise
- Match the agent/rule/command name

### Code Examples

- Include practical, working examples
- Add comments explaining non-obvious parts
- Keep examples minimal but complete

### Language

- English documentation: Use clear, professional language
- Chinese documentation: Use simplified Chinese (简体中文)
- Avoid jargon when possible; explain technical terms

---

## Questions?

If you have questions about contributing:

1. Check the [README](README.md) and [documentation](references/)
2. Search existing [issues](https://github.com/Ancienttwo/claude-code--best-practice/issues)
3. Open a new issue with the `question` label

Thank you for contributing!
