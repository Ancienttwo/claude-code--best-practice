# Claude Code 最佳实践

> Claude Code CLI 和 Agent SDK 的生产级配置模式

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[English](README.md) | 简体中文

## 目标用户

| 用户类型 | 从这里开始 |
|---------|-----------|
| 🚀 **Claude Code CLI 新手？** | [快速开始](#快速开始claude-code-cli) - 3 步上手 |
| 🔧 **使用 Agent SDK 构建？** | [高级架构](#agent-sdk-开发者) - 生产级模式 |

---

## 快速开始（Claude Code CLI）

3 步获取完整的 Claude Code 配置：

```bash
# 1. 复制入门套件到你的 Claude 配置目录
cp -r ~/.claude/skills/claude-code-best-practices/assets/starter-kit/* ~/.claude/

# 2. 复制项目 CLAUDE.md 模板到你的项目
cp ~/.claude/skills/claude-code-best-practices/assets/examples/CLAUDE.md ./CLAUDE.md

# 3. 根据你的技术栈自定义（编辑 CLAUDE.md，删除不需要的配置）
```

完成！你现在拥有了 agents、rules、commands、hooks 和 contexts，可以开始使用了。

---

## Agent SDK 开发者

正在构建生产级 Agent？请查看[高级架构模式](references/advanced-architecture.md)，包含经过实战验证的模式：

- **Source/MCP 集成** - 简洁的服务器配置构建
- **凭证管理器** - 多后端密钥存储
- **权限模式系统** - safe/ask/allow-all 三级权限
- **无头执行** - 非交互式自动化
- **会话作用域工具** - 与 UI 集成的工具模式

---

## 包含内容

### 入门套件 (`assets/starter-kit/`)

| 类型 | 数量 | 包含 |
|-----|------|-----|
| **Agents** | 9 | `planner`（规划师）, `architect`（架构师）, `code-reviewer`（代码审查）, `tdd-guide`（TDD 指导）, `security-reviewer`（安全审查）, `build-error-resolver`（构建错误修复）, `e2e-runner`（端到端测试）, `refactor-cleaner`（重构清理）, `doc-updater`（文档更新） |
| **Rules** | 8 | `security`（安全）, `coding-style`（代码风格）, `agents`（代理规则）, `git-workflow`（Git 工作流）, `hooks`（钩子）, `patterns`（模式）, `performance`（性能）, `testing`（测试） |
| **Commands** | 10 | `/plan`, `/tdd`, `/code-review`, `/build-fix`, `/e2e`, `/learn`, `/refactor-clean`, `/test-coverage`, `/update-codemaps`, `/update-docs` |
| **Hooks** | 3 | `hooks.json`, `memory-persistence/`（内存持久化）, `strategic-compact/`（策略性压缩） |
| **Contexts** | 3 | `dev`（开发）, `research`（研究）, `review`（审查） |
| **Skills** | 8 | `backend-patterns`（后端模式）, `frontend-patterns`（前端模式）, `coding-standards`（编码标准）, `clickhouse-io`, `project-guidelines-example`, `lsp-integration`（LSP 集成）, `tdd-workflow/`, `security-review/` |

### 高级架构（Agent SDK）

来自 [Craft Agents](https://github.com/lukilabs/craft-agents-oss) 的生产级模式：

| 模式 | 用途 |
|-----|------|
| **SourceServerBuilder** | 从源构建 MCP/API 服务器配置 |
| **动态 API 工具工厂** | 每个 API 一个灵活工具，支持自动认证 |
| **CredentialManager** | 多后端密钥存储，优先级解析 |
| **权限模式系统** | 会话作用域的 safe/ask/allow-all 权限 |
| **无头运行器** | CI/自动化的非交互式执行 |
| **会话作用域工具** | 支持 UI 回调和执行暂停的工具 |

---

## 核心模式

### 1. Agent 优先委派

复杂任务委派给专门的 Agent，而不是主会话：

```
用户: 实现用户认证
Claude: 我会先使用 planner agent 创建实现计划。
[委派给 planner agent，获得专注的上下文]
```

### 2. 上下文窗口管理

**200k 问题**：你的 200k 上下文窗口在启用过多 MCP/工具时可能缩减到 70k。

**规则**：
- 每个项目启用的 MCP 不超过 10 个
- 活跃工具总数不超过 80 个
- 在项目 `.claude.json` 中使用 `disabledMcpServers`
- 在逻辑断点处策略性地压缩

### 3. TDD 工作流

通过 `/tdd` 命令先写测试再实现：

1. 首先定义接口
2. 编写失败的测试（红）
3. 实现最小代码（绿）
4. 重构（改进）
5. 验证覆盖率

### 4. Hook 自动化

自动化质量检查：
- 阻止在 tmux 外运行开发服务器
- 警告 `console.log` 语句
- 编辑后自动格式化
- `.ts` 文件编辑后进行 TypeScript 检查

---

## 项目结构

```
claude-code-best-practices/
├── SKILL.md                    # 主技能定义
├── README.md                   # 英文文档
├── README_CN.md                # 本文件（中文文档）
├── CONTRIBUTING.md             # 贡献指南
├── LICENSE                     # MIT 许可证
├── assets/
│   ├── starter-kit/            # 开箱即用的配置
│   │   ├── agents/             # 9 个专门代理
│   │   ├── rules/              # 8 条规则
│   │   ├── commands/           # 10 个斜杠命令
│   │   ├── hooks/              # Hook 配置
│   │   ├── contexts/           # 模式上下文
│   │   └── skills/             # 领域知识
│   ├── templates/              # 配置文件模板
│   ├── examples/               # 示例配置
│   └── mcp-servers.json        # MCP 服务器配置
└── references/                 # 深入文档
    ├── config-types.md         # 配置类型详解
    ├── context-management.md   # 上下文窗口策略
    ├── advanced-architecture.md # Agent SDK 模式
    ├── all-configs.md          # 完整配置目录
    └── plugins.md              # 插件生态系统
```

---

## 文档

| 文档 | 描述 |
|-----|------|
| [配置类型](references/config-types.md) | 每种配置类型的深入讲解和完整示例 |
| [上下文管理](references/context-management.md) | MCP 限制、工具管理、压缩策略 |
| [高级架构](references/advanced-architecture.md) | 来自 Craft Agents 的生产级模式 |
| [所有配置目录](references/all-configs.md) | 所有可用配置的完整目录 |
| [插件](references/plugins.md) | 插件生态系统和安装指南 |

---

## 致谢

本项目基于以下工作构建：

- **[everything-claude-code](https://github.com/affaan-m/everything-claude-code)** by [@affaanmustafa](https://x.com/affaanmustafa) - 核心配置模式和入门套件结构。Anthropic 黑客松获奖者。

- **[Craft Agents](https://github.com/lukilabs/craft-agents-oss)** by Luki Labs - Agent SDK 的高级架构模式。一个完全使用 AI 辅助构建的开源 Agent 原生桌面应用。

- **个人经验** - 来自实际 Claude Code 使用的额外模式、优化和文档。

---

## 贡献

欢迎贡献！请阅读我们的[贡献指南](CONTRIBUTING.md)了解：

- 添加新的 agents、rules、commands 或 hooks
- 更新文档（英文 + 中文）
- Pull request 流程和代码风格指南

---

## 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件。

---

## 相关资源

### 内置 Skills（推荐）

- **[feature-dev](~/.claude/skills/feature-dev/SKILL.md)** - 基于代码库理解的引导式功能开发
- **[code-simplifier](~/.claude/skills/code-simplifier/SKILL.md)** - 简化和优化代码以提高清晰度和可维护性

### 第三方 Skills（Marketplace）

使用 `/marketplace` 安装以下推荐 Skills：

**Vercel Skills:**
- **[frontend-design](https://github.com/vercel/claude-code-skills)** - 高设计质量的生产级前端界面
- **[react-best-practices](https://github.com/vercel/claude-code-skills)** - React 和 Next.js 性能优化指南
- **[agent-browser](https://github.com/vercel/claude-code-skills)** - 浏览器自动化，用于网页测试和数据提取

**Anthropic Skills:**
- **[ralph-loop](https://github.com/anthropics/ralph-loop)** - 用于迭代开发的 Agent 编码循环
- **[hookify](https://github.com/anthropics/hookify)** - Hook 管理和自动化工具

### 官方资源

- [Claude Code 文档](https://docs.anthropic.com/claude-code)
- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk)
- [MCP 协议](https://modelcontextprotocol.io/)
