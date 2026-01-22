# Context Window Management

Critical guide for managing Claude's context window effectively.

## The 200k Problem

**Your 200k context window can shrink to 70k** with too many MCPs and tools enabled.

### What Consumes Context

| Component | Token Cost | Notes |
|-----------|------------|-------|
| System prompt | ~5-10k | Base Claude Code prompt |
| MCP tool definitions | ~100-500 per tool | Accumulates quickly |
| Conversation history | Variable | Grows with each turn |
| File contents | Variable | Code files can be large |
| Skill definitions | ~100-2000 | Loaded when triggered |

### Warning Signs

- Claude forgetting earlier conversation
- Repeated questions about already-discussed topics
- Slower responses
- "Context limit" errors

---

## MCP Management

### Rule of Thumb

- **Configure 20-30 MCPs** total in `~/.claude.json`
- **Enable under 10** per project
- **Keep under 80 tools** active

### Disable Unused MCPs

In your project's `.claude.json`:

```json
{
  "disabledMcpServers": [
    "mcp-that-i-dont-need",
    "another-unused-mcp"
  ]
}
```

### Common MCP Token Costs

| MCP | Approximate Tools | Token Cost |
|-----|-------------------|------------|
| GitHub | 15+ | ~3-5k |
| Filesystem | 10+ | ~2-3k |
| Database (Supabase) | 20+ | ~5-7k |
| Playwright | 30+ | ~7-10k |

**Tip**: Disable MCPs you're not actively using for the current task.

---

## Strategic Compaction

### When to Compact

- At logical breakpoints (feature complete, moving to new area)
- When context feels "full" (Claude forgetting things)
- Before starting a new major task
- After completing a multi-file refactor

### Pre-Compaction Hook

Set up a hook to save state before compaction:

```json
{
  "PreCompact": [
    {
      "matcher": "*",
      "hooks": [
        {
          "type": "command",
          "command": "~/.claude/hooks/memory-persistence/pre-compact.sh"
        }
      ],
      "description": "Save state before context compaction"
    }
  ]
}
```

### Manual Compaction

Use `/compact` when you want to:
- Clear conversation history while keeping essential context
- Reset after a long debugging session
- Start fresh on a new feature

---

## Agent Delegation Benefits

### Why Agents Help Context

1. **Isolated Context**: Agents have their own context window
2. **Tool Limiting**: Agents only load tools they need
3. **Focused Work**: Less context pollution from unrelated code

### Context-Efficient Pattern

```markdown
# Instead of doing everything in main session:

# GOOD: Delegate to focused agent
Task(agent="security-reviewer", prompt="Review auth.ts for vulnerabilities")
Task(agent="architect", prompt="Design caching layer")

# BAD: Do everything in main session
[security review] + [architecture] + [implementation] = context bloat
```

---

## File Reading Strategies

### Selective Reading

Don't read entire files unnecessarily:

```bash
# BAD: Read entire file
Read(file="large-component.tsx")

# GOOD: Read specific lines
Read(file="large-component.tsx", start_line=50, end_line=100)
```

### Use Grep First

Search before reading:

```bash
# GOOD: Find relevant sections first
Grep(pattern="handleSubmit", include="*.tsx")
# Then read only matching files
```

### Glob for Discovery

```bash
# Find files without reading content
Glob(pattern="**/components/**/*.tsx")
```

---

## Conversation Hygiene

### Keep Messages Focused

- One topic per message when possible
- Don't paste huge error logs - summarize
- Reference file names instead of pasting content

### Clear Old Context

When switching tasks:
1. Complete current task fully
2. Consider `/compact` if context is heavy
3. Start new task with fresh context

### Use Todos for State

Instead of relying on conversation memory:
- Write todos for multi-step tasks
- Mark progress as you go
- Todos survive compaction better than conversation history

---

## Skill Design for Context Efficiency

### Progressive Disclosure

Structure skills to load content only when needed:

```
skill/
├── SKILL.md           # ~300 lines max, always loaded
└── references/        # Loaded only when needed
    ├── detailed-api.md
    └── examples.md
```

### Assets vs References

- **Assets**: Copy to project, don't read into context
- **References**: Read into context only when needed

---

## Monitoring Context Usage

### Signs You're Using Too Much Context

1. Claude starts forgetting things you said 5-10 messages ago
2. Responses become slower
3. Claude asks to re-read files it already read
4. Errors about context limits

### Recovery Steps

1. **Compact immediately**: `/compact`
2. **Disable unused MCPs**: Update `.claude.json`
3. **Delegate to agents**: Offload work to focused agents
4. **Break up tasks**: Smaller, focused sessions

---

## Best Practices Summary

| Practice | Why |
|----------|-----|
| Keep MCPs under 10 per project | Reduces tool definition overhead |
| Compact at logical breakpoints | Prevents context overflow |
| Delegate to agents | Isolated context windows |
| Use Grep before Read | Read only what you need |
| Keep SKILL.md concise | Always loaded, affects every session |
| Use todos for state | Survives compaction better |
| Disable unused MCPs | Immediate context savings |
