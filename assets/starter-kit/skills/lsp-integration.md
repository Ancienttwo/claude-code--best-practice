---
name: lsp-integration
description: |
  Language Server Protocol (LSP) integration patterns for Claude Code.
  Use when: (1) Configuring LSP for better code intelligence, (2) Understanding diagnostics,
  (3) Setting up language-specific tooling, (4) Troubleshooting LSP issues.
  Triggers: "LSP", "language server", "diagnostics", "code intelligence", "autocomplete",
  "go to definition", "find references", "code actions"
---

# LSP Integration for Claude Code

Language Server Protocol integration patterns to enhance Claude Code's code intelligence capabilities.

## What is LSP?

LSP (Language Server Protocol) provides:
- **Diagnostics** - Errors, warnings, hints in real-time
- **Go to Definition** - Navigate to symbol definitions
- **Find References** - Find all usages of a symbol
- **Autocomplete** - Intelligent code completion
- **Hover Info** - Type information on hover
- **Code Actions** - Quick fixes and refactoring

## Supported Languages & Servers

### TypeScript/JavaScript

**Server**: `typescript-language-server`

```bash
# Install
npm install -g typescript-language-server typescript

# Verify
typescript-language-server --version
```

**Configuration** (`tsconfig.json`):
```json
{
  "compilerOptions": {
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

### Python

**Server**: `pyright` or `pylsp`

```bash
# Pyright (recommended)
npm install -g pyright

# Or Python Language Server
pip install python-lsp-server
```

**Configuration** (`pyrightconfig.json`):
```json
{
  "typeCheckingMode": "standard",
  "reportMissingImports": true,
  "reportMissingTypeStubs": false,
  "pythonVersion": "3.11"
}
```

### Rust

**Server**: `rust-analyzer`

```bash
# Install via rustup
rustup component add rust-analyzer
```

**Configuration** (`.cargo/config.toml` or VS Code settings):
```toml
[rust-analyzer]
checkOnSave.command = "clippy"
inlayHints.enable = true
```

### Go

**Server**: `gopls`

```bash
# Install
go install golang.org/x/tools/gopls@latest
```

**Configuration**:
```json
{
  "gopls": {
    "staticcheck": true,
    "analyses": {
      "unusedparams": true,
      "shadow": true
    }
  }
}
```

### JSON/YAML

**Server**: `vscode-json-languageserver`, `yaml-language-server`

```bash
npm install -g vscode-json-languageserver yaml-language-server
```

### Markdown

**Server**: `markdownlint-cli2`

```bash
npm install -g markdownlint-cli2
```

**Configuration** (`.markdownlint.json`):
```json
{
  "MD013": false,
  "MD033": false,
  "MD041": false
}
```

## Claude Code LSP Integration

### Reading Diagnostics

Claude Code can read LSP diagnostics through the IDE integration:

```typescript
// Use mcp__ide__getDiagnostics to fetch current issues
// Example response:
{
  "file:///path/to/file.ts": [
    {
      "range": { "start": { "line": 10, "character": 5 } },
      "message": "Type 'string' is not assignable to type 'number'",
      "severity": 1,  // 1=Error, 2=Warning, 3=Info, 4=Hint
      "source": "typescript"
    }
  ]
}
```

### Diagnostic Severity Levels

| Level | Meaning | Action Required |
|-------|---------|-----------------|
| 1 (Error) | Code won't compile/run | Must fix |
| 2 (Warning) | Potential issues | Should fix |
| 3 (Info) | Suggestions | Consider fixing |
| 4 (Hint) | Style hints | Optional |

### Common Diagnostic Patterns

#### TypeScript

```typescript
// TS2322: Type 'X' is not assignable to type 'Y'
// Fix: Check type compatibility, add type assertion, or fix the type

// TS2339: Property 'X' does not exist on type 'Y'
// Fix: Add property to type, use type guard, or fix typo

// TS7006: Parameter 'X' implicitly has an 'any' type
// Fix: Add explicit type annotation
```

#### ESLint

```typescript
// no-unused-vars: 'X' is defined but never used
// Fix: Remove unused variable or use it

// @typescript-eslint/no-explicit-any: Unexpected any
// Fix: Replace 'any' with proper type
```

#### Python (Pyright)

```python
# reportMissingImports: Import "X" could not be resolved
# Fix: Install package or fix import path

# reportGeneralTypeIssues: Type "X" cannot be assigned to type "Y"
# Fix: Check type compatibility
```

## IDE-Specific Setup

### VS Code

Already has built-in LSP support for most languages. Extensions add more:

```json
// Recommended extensions
{
  "recommendations": [
    "ms-python.python",
    "rust-lang.rust-analyzer",
    "golang.go",
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode"
  ]
}
```

### Cursor

Uses VS Code's LSP infrastructure. Same extensions work.

### Neovim

```lua
-- Using nvim-lspconfig
require('lspconfig').tsserver.setup{}
require('lspconfig').pyright.setup{}
require('lspconfig').rust_analyzer.setup{}
```

### JetBrains IDEs

Built-in language support. No additional LSP setup needed for most languages.

## Troubleshooting

### LSP Not Working

1. **Check server installation**:
   ```bash
   which typescript-language-server
   which pyright
   which rust-analyzer
   ```

2. **Check project configuration**:
   - `tsconfig.json` for TypeScript
   - `pyrightconfig.json` for Python
   - `Cargo.toml` for Rust

3. **Restart language server**:
   - VS Code: `Cmd+Shift+P` → "Restart Language Server"
   - Neovim: `:LspRestart`

### Diagnostics Not Showing

1. **Check file is in project scope**
2. **Verify configuration file syntax**
3. **Check for conflicting extensions**
4. **Review output/logs for errors**

### Slow Performance

1. **Exclude large directories** (`node_modules`, `.git`, `dist`)
2. **Limit workspace size**
3. **Disable unused features** (inlay hints, code lens)

## Integration with Claude Code Hooks

Create a hook to run LSP checks after file edits:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "tool == 'Write' || tool == 'Edit'",
        "hooks": [
          {
            "type": "command",
            "command": "#!/bin/bash\necho 'Check IDE for LSP diagnostics after edit'"
          }
        ],
        "description": "Remind to check LSP diagnostics after code changes"
      }
    ]
  }
}
```

## Best Practices

### 1. Enable Strict Mode

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true
  }
}
```

### 2. Use Consistent Formatting

```json
// .prettierrc
{
  "semi": false,
  "singleQuote": true,
  "trailingComma": "es5"
}
```

### 3. Enable All Recommended Rules

```json
// .eslintrc
{
  "extends": [
    "eslint:recommended",
    "@typescript-eslint/recommended"
  ]
}
```

### 4. Fix Diagnostics Before Committing

Add pre-commit hooks:

```bash
# .husky/pre-commit
npx tsc --noEmit
npx eslint .
```

## Related Resources

- [LSP Specification](https://microsoft.github.io/language-server-protocol/)
- [TypeScript Language Server](https://github.com/typescript-language-server/typescript-language-server)
- [Pyright](https://github.com/microsoft/pyright)
- [rust-analyzer](https://rust-analyzer.github.io/)
