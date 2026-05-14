# Harness 工程配置库

> 用于 AI Agent 的可复用配置资产库
> 更新时间：2026年5月14日

---

## 目录结构

```
~/.harness/
├── README.md
│
├── _global/                          # 所有项目通用
│   ├── CLAUDE.md                     # 主索引
│   ├── rules/                        # 复用规则
│   │   ├── coding-principles.md      # 编码原则
│   │   ├── git-conventions.md        # Git 规范
│   │   ├── commit-msg.md             # 提交信息规范
│   │   └── context-management.md     # Context 管理规范
│   ├── hooks/                        # 复用 Hooks
│   │   └── hook-guide.md
│   ├── agents/                       # 复用 Subagent 提示词
│   │   └── template.md
│   ├── skills/                       # 复用 Skill
│   │   ├── weekly-report-generator/
│   │   └── browser-automation-workflow/
│   ├── mcp/                          # 复用 MCP 配置
│   │   ├── base.json                 # 基础（所有项目通用）
│   │   ├── browser.json             # 浏览器自动化
│   │   └── jarp.json                 # Java 反编译
│
└── <project-type>/                    # 项目模板（按类型）
    ├── CHANGELOG.md
    └── .claude/
        ├── CLAUDE.md
        ├── rules/
        ├── agents/
        └── settings.json
```

---

## 资产分类

| 类型 | 存放位置 | 复用方式 |
|------|---------|---------|
| 复用规则 | `_global/rules/` | 复制到新项目的 `.claude/rules/` |
| 复用 Hooks | `_global/hooks/hook-guide.md` | 参考实现 |
| 复用 Subagent | `_global/agents/` | 复制到项目后填充角色内容 |
| 复用 Skill | `_global/skills/<name>/` | 复制整个 Skill 目录 |
| 复用 MCP | `_global/mcp/` | 选择模块合并到项目 `settings.json` |
| 项目模板 | `<type>/.claude/` | 整体复制到新项目 |

---

## 使用方式

### 复用 global 配置到新项目

```powershell
# 整体复制（推荐）
Copy-Item -Recurse C:\Users\qj\.harness\_global C:\path\to\new-project\.claude

# 或只复制部分
Copy-Item -Recurse C:\Users\qj\.harness\_global\rules C:\path\to\new-project\.claude\rules
```

### 复用 Skill（工作流）到新项目

Skill 是独立的工作流，直接复制目录即可：

```powershell
Copy-Item -Recurse C:\Users\qj\.harness\_global\skills\browser-automation-workflow C:\path\to\new-project\.claude\skills\
```

### 复用项目模板到新项目

当有第二个同类型项目时，把配置整理成模板：

```powershell
# 创建项目模板
Copy-Item -Recurse C:\path\to\项目一\.claude C:\Users\qj\.harness\web-backend\

# 应用到新项目
Copy-Item -Recurse C:\Users\qj\.harness\web-backend\.claude C:\path\to\项目二\

# 只改项目名称和路径
# 修改 CLAUDE.md 里的项目名称
# 修改 settings.json 里的路径
```

---

## 如何沉淀改进

问题解决后，立刻打开 `~/.harness/` 对应的文件，直接改掉。
改完后在对应目录的 `CHANGELOG.md` 里加一行：

```markdown
## 2026-05-14
- 改了什么文件：改了什么内容
  原因：为什么改（项目一中发现了什么问题）
```

不需要专门复盘，趁热改。

---

## 当前已积累的资产

| 类型 | 路径 |
|------|------|
| 编码原则 | `rules/coding-principles.md` |
| Git 规范 | `rules/git-conventions.md` |
| 提交信息规范 | `rules/commit-msg.md` |
| Context 管理规范 | `rules/context-management.md` |
| Hook 指引 | `hooks/hook-guide.md` |
| Subagent 模板 | `agents/template.md` |
| 周报生成 Skill | `skills/weekly-report-generator/` |
| 浏览器自动化 Skill | `skills/browser-automation-workflow/` |
| MCP 基础配置 | `mcp/base.json` |
| MCP 浏览器配置 | `mcp/browser.json` |
| MCP Java 反编译配置 | `mcp/jarp.json` |
