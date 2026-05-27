# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目定位

这是 AI Agent 的可复用配置资产库（Harness），不是可执行软件项目。没有 build/test/lint 命令。

## 两层目录架构

- `_global/` — 所有项目类型共享的配置，复制到新项目的 `.claude/` 即可复用
- `_backend/` — Java 后端项目类型专用模板（当前仅有此一种项目类型）

新项目使用方式：整体复制 `_global/` 或 `_<type>/` 内容到目标项目的 `.claude/` 目录，再改项目名和路径。

## 资产类别与存放规则

| 类型 | 位置 | 复用方式 |
|------|------|---------|
| 规则 | `_global/rules/` | 复制到 `.claude/rules/` |
| Hooks | `_global/hooks/` | 参照实现 |
| Subagent 模板 | `_global/agents/` | 复制后填充角色内容 |
| Skill | `_global/skills/<name>/` | 复制整个目录 |
| MCP 配置 | `_global/mcp/` | 选模块合并到 `settings.json` |
| 项目模板 | `_<type>/` | 整体复制到新项目 |

Skill 目录结构标准：`<name>/SKILL.md` 为主入口，可选 `phases/`、`templates/`、`scripts/` 子目录。

## 沉淀改进流程

问题解决后立刻编辑 harness 对应文件，在对应目录 `CHANGELOG.md` 加一行记录（日期 + 改了什么 + 原因）。不需要专门复盘。

## 关键约束

- MCP 配置中的路径（如 `D:\IPJ\PJ`）是机器相关的，复用时必须修改
- Hook 必须在 < 1秒内执行完成，非零退出码表示拦截
- 所有文档和规则使用中文编写
- `.cursor/` 目录在 `.gitignore` 中被排除

## _backend 项目类型特定规则

- JDK 8，日期时间用 `java.time`，SLF4J 日志含业务追踪 ID
- 中文注释，CRLF 换行，4空格缩进
- Lombok：`@Slf4j`、`@Getter/@Setter` 优先，`@Data` 谨慎用于实体
- 返回值避免 NULL，用 Optional 或空集合
- 方法超 30 行需做函数抽象
- MCP 合并配置在 `_backend/mcp/mcp.json`（含 filesystem、playwright、mongodb、elasticsearch、jarp-mcp）