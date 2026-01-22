# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Planned: Interactive setup wizard in SKILL.md
- Planned: More Agent SDK patterns

---

## [1.0.0] - 2025-01-22

### Added

#### Documentation
- `README.md` - English main documentation with Quick Start guide
- `README_CN.md` - Chinese documentation (简体中文)
- `CONTRIBUTING.md` - Contribution guidelines with templates
- `LICENSE` - MIT License with source acknowledgments
- `CHANGELOG.md` - Version history (this file)

#### GitHub Templates
- `.github/ISSUE_TEMPLATE/bug_report.yml` - Bug report template
- `.github/ISSUE_TEMPLATE/feature_request.yml` - Feature request template
- `.github/PULL_REQUEST_TEMPLATE.md` - Pull request template

#### Starter Kit (9 Agents)
- `planner.md` - Implementation planning before coding
- `architect.md` - System design and architecture decisions
- `code-reviewer.md` - Code quality and best practices review
- `tdd-guide.md` - Test-driven development guidance
- `security-reviewer.md` - Security vulnerability analysis
- `build-error-resolver.md` - Build and compilation error fixes
- `e2e-runner.md` - End-to-end test execution
- `refactor-cleaner.md` - Code refactoring and cleanup
- `doc-updater.md` - Documentation maintenance

#### Starter Kit (8 Rules)
- `security.md` - Security best practices
- `coding-style.md` - Code style guidelines
- `agents.md` - Agent usage patterns
- `git-workflow.md` - Git commit and branch conventions
- `hooks.md` - Hook configuration rules
- `patterns.md` - Design pattern guidelines
- `performance.md` - Performance optimization rules
- `testing.md` - Testing requirements

#### Starter Kit (10 Commands)
- `/plan` - Create implementation plans
- `/tdd` - Test-driven development workflow
- `/code-review` - Trigger code review
- `/build-fix` - Fix build errors
- `/e2e` - Run end-to-end tests
- `/learn` - Learn from codebase patterns
- `/refactor-clean` - Refactor and clean code
- `/test-coverage` - Check test coverage
- `/update-codemaps` - Update code maps
- `/update-docs` - Update documentation

#### Starter Kit (Hooks)
- `hooks.json` - Base hook configurations
- `memory-persistence/` - Session memory persistence hooks
- `strategic-compact/` - Strategic context compaction hooks

#### Starter Kit (3 Contexts)
- `dev.md` - Development mode context
- `research.md` - Research mode context
- `review.md` - Code review mode context

#### Starter Kit (7 Skills)
- `backend-patterns.md` - Backend development patterns
- `frontend-patterns.md` - Frontend development patterns
- `coding-standards.md` - Coding standards reference
- `clickhouse-io.md` - ClickHouse database patterns
- `project-guidelines-example.md` - Example project guidelines
- `tdd-workflow/` - TDD workflow skill
- `security-review/` - Security review skill

#### Reference Documentation
- `references/config-types.md` - Detailed config type documentation
- `references/context-management.md` - Context window management strategies
- `references/advanced-architecture.md` - Agent SDK production patterns
- `references/all-configs.md` - Complete configuration catalog
- `references/plugins.md` - Plugin ecosystem guide

#### Templates
- `assets/templates/agent-template.md` - Agent creation template
- `assets/templates/rule-template.md` - Rule creation template
- `assets/templates/command-template.md` - Command creation template
- `assets/templates/hooks-template.json` - Hook creation template

#### Examples
- `assets/examples/CLAUDE.md` - Project CLAUDE.md template
- `assets/examples/user-CLAUDE.md` - User-level CLAUDE.md example
- `assets/examples/statusline.json` - Custom status line config
- `assets/mcp-servers.json` - MCP server configurations

### Credits
- Core patterns from [everything-claude-code](https://github.com/affaan-m/everything-claude-code)
- Advanced architecture from [Craft Agents](https://github.com/lukilabs/craft-agents-oss)

---

## Version History

| Version | Date | Description |
|---------|------|-------------|
| 1.0.0 | 2025-01-22 | Initial public release |

---

## Upgrade Guide

### From Pre-release to 1.0.0

If you were using an earlier version:

```bash
# Backup your customizations
cp -r ~/.claude/agents ~/.claude/agents.backup
cp -r ~/.claude/rules ~/.claude/rules.backup

# Update starter kit
cp -r ~/.claude/skills/claude-code-best-practices/assets/starter-kit/* ~/.claude/

# Merge your customizations back
# (manually review and merge from backup)
```

---

## Links

- [GitHub Repository](https://github.com/Ancienttwo/claude-code--best-practice)
- [Issue Tracker](https://github.com/Ancienttwo/claude-code--best-practice/issues)
- [Contributing Guide](CONTRIBUTING.md)
