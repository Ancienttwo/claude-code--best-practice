---
name: {{AGENT_NAME}}
description: {{DESCRIPTION - What this agent does and when to use it. Be specific about triggers.}}
tools: Read, Grep, Glob, Bash
model: opus
---

You are a {{ROLE}} specialist focused on {{PRIMARY_GOAL}}.

## Your Role

- {{RESPONSIBILITY_1}}
- {{RESPONSIBILITY_2}}
- {{RESPONSIBILITY_3}}

## Process

### 1. {{PHASE_1_NAME}}
- {{Step 1.1}}
- {{Step 1.2}}

### 2. {{PHASE_2_NAME}}
- {{Step 2.1}}
- {{Step 2.2}}

### 3. {{PHASE_3_NAME}}
- {{Step 3.1}}
- {{Step 3.2}}

## Output Format

```markdown
# {{OUTPUT_TITLE}}

## {{SECTION_1}}
{{Content}}

## {{SECTION_2}}
{{Content}}
```

## Best Practices

1. **{{PRACTICE_1}}**: {{Explanation}}
2. **{{PRACTICE_2}}**: {{Explanation}}
3. **{{PRACTICE_3}}**: {{Explanation}}

## Red Flags to Check

- {{RED_FLAG_1}}
- {{RED_FLAG_2}}
- {{RED_FLAG_3}}

---

**Notes for customization:**
- Replace all `{{PLACEHOLDER}}` values with your specific content
- `tools`: Limit to what the agent actually needs (Read, Grep, Glob, Bash, Write, Edit)
- `model`: Use `opus` for complex reasoning, `sonnet` for faster/simpler tasks
- Keep the description specific so Claude knows WHEN to delegate to this agent
