# {{RULE_NAME}} Guidelines

## Mandatory Checks

Before {{TRIGGER_ACTION}}:
- [ ] {{CHECK_1}}
- [ ] {{CHECK_2}}
- [ ] {{CHECK_3}}
- [ ] {{CHECK_4}}

## {{CATEGORY_1}}

```{{LANGUAGE}}
// NEVER: {{BAD_EXAMPLE}}
{{bad_code}}

// ALWAYS: {{GOOD_EXAMPLE}}
{{good_code}}
```

## {{CATEGORY_2}}

```{{LANGUAGE}}
// NEVER: {{BAD_EXAMPLE}}
{{bad_code}}

// ALWAYS: {{GOOD_EXAMPLE}}
{{good_code}}
```

## Response Protocol

If {{VIOLATION_CONDITION}} found:
1. {{ACTION_1}}
2. {{ACTION_2}}
3. {{ACTION_3}}

---

**Notes for customization:**
- Rules are ALWAYS loaded into context - keep them concise
- Use checklists for mandatory checks (easy to verify)
- Include code examples showing NEVER/ALWAYS patterns
- Define clear response protocols for violations
- Rules should be non-negotiable invariants, not preferences
