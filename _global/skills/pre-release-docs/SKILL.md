---
name: pre-release-docs
description: Use when preparing release documentation, generating release notices, or before deployment. Triggered by keywords: 发版、发版通知、发版方案、release notice、预发版、版本对比、branch diff、版本变更说明。
---

# Pre-Release Documentation Skill

## Overview

生成标准格式的 KTE OPS 2.0 项目发版文档，包含分支对比、受影响模块（含传递依赖）、功能变更说明、发版通知正文。

## When to Use

- 发版前准备发版文档
- 生成发版通知正文（中午 / 晚上窗口）
- 对比两个分支的差异并整理变更清单
- 确认哪些 kte-ops-server 子模块需要连带发布

## Standard Release Document Format

每次发版文档必须包含以下部分：

### 1. 分支差异概览

```markdown
| 项 | 值 |
|---|---|
| 比较对象 | `{源分支}` → `{目标分支}` |
| 提交数 | N 个 commit |
| 文件变更 | N 个文件 |
| 代码行数 | +N / -N |
| 最近合并 | YYYY-MM-DD HH:mm:ss（合并的分支 + 描述） |
```

### 2. 提交列表

列出所有 commit：短 hash + 提交信息（按时间倒序）。

### 3. 变更模块（4 层架构）

按 4 层架构排序：`kte-ops-common` → `kte-ops-platform-core` → `kte-ops-platform-extra` → `kte-ops-server`。

列出格式：**`模块路径`（提交人1，提交人2）**

示例：
- `kte-ops-platform-core`（zx，zhw）
- `kte-ops-platform-extra/kte-ops-platform-amazon`（zx）

**提交人获取命令（按模块）**：

```bash
# 获取某模块的所有提交人（按邮箱），去重后用逗号连接
git log {源分支}..{目标分支} --format="%ae" -- "kte-ops-platform-core/" | sort -u | paste -sd "," -
```

**提交人去重规则**：
- 同一作者的多封邮箱（如 `zx@xxx.com` 与 `zhangsan@xxx.com`）归为同一作者时，需手动映射别名
- 按提交次数降序排列作者，便于优先显示主负责人
- 仅显示作者邮箱前缀（去除 `@` 及后续域名），例如 `zx@company.com` → `zx`

### 4. 受影响的 kte-ops-server 子模块（完整列表）

**判定原则**：任何直接依赖变更上游模块的 kte-ops-server 子模块都必须重建发布，即便 source 无 diff。

列出格式：**`kte-ops-server-{platform}-{api|task}`（提交人1，提交人2）**

示例：
- `kte-ops-server-amazon-api`（zx，zhw）
- `kte-ops-server-amazon-task`（zx）（依赖传递，需重建）
- `kte-ops-server-public-api`（无 source diff，依赖传递）
- `kte-ops-server-public-task`（无 source diff，依赖传递）

**传递依赖判定规则**：
- `kte-ops-platform-amazon` 变更 → 影响 `kte-ops-server-amazon-api`、`kte-ops-server-amazon-task`
- `kte-ops-platform-public` 变更 → 影响 `kte-ops-server-public-api`、`kte-ops-server-public-task`、`kte-ops-server-amazon-api`、`kte-ops-server-amazon-task`
- `kte-ops-platform-price` 变更 → 影响依赖 price 模块的所有 server 子模块
- `kte-ops-platform-elasticsearch` 变更 → 影响依赖 elasticsearch 模块的所有 server 子模块
- `kte-ops-platform-core` 变更 → 影响所有 server 子模块

**注**：传递依赖的 server 子模块即便无 source diff，仍需列出提交人（取其依赖上游模块的提交人，便于追溯）。

### 5. 功能变更说明

每条变更包含：
- 变更标题（简洁描述）
- 关键文件路径（使用 markdown 链接格式）
- 变更内容简述（1-3 句话）
- 提交人标注（在变更标题后追加）

格式：
```markdown
N. **变更标题**（提交人：提交人1，提交人2）
   - [文件名.java](完整路径) 变更内容简述
```

**提交人获取**：
- 该条变更涉及的所有文件，对应提交人去重后的合并
- 命令示例：`git log {源分支}..{目标分支} --format="%ae" -- "变更文件路径" | sort -u`
- 若一条变更涉及多个文件且由不同作者提交，需列出全部作者

### 6. 关键变更影响分析

| 影响项 | 值 |
|---|---|
| DB 变更 | ☑ 有 / ☐ 无（如有，注明具体表和变更内容） |
| 索引变更 | ☑ 有 / ☐ 无（如有，注明 ES 索引和字段） |
| 配置变更 | ☑ 有 / ☐ 无（如有，注明配置文件和变更内容） |
| MQ 队列变更 | ☑ 有 / ☐ 无（如有，注明队列名和变更类型） |
| 影响平台 | 平台列表 |
| 影响接口 | 接口路径列表 |

### 7. 发版通知正文模板

```markdown
【发版通知】YYYY-MM-DD
项目：{受影响的服务子模块列表，每项格式为 模块名(提交人1，提交人2)，逗号分隔}
涉及：{涉及的上游模块列表，每项格式为 模块名(提交人1，提交人2)，逗号分隔}
类型：单平台发版（{平台名}）/ 多平台发版
时间：{发版窗口时间}
负责人：{负责人姓名}
分支：{源分支}
变更：
1. {变更1标题}
2. {变更2标题}
3. ...
DB变更：☐ 无
索引变更：☐ 无 / ☑ 有（{索引名} 需运维同步）
配置变更：☐ 无 / ☑ 有（{配置文件}）
影响平台：{平台列表}
影响接口：{接口路径列表}
```

**示例**：

```markdown
【发版通知】2026-09-17
项目：kte-opsv2-common(zx, zhw), kte-opsv2-service(zx), kte-opsv2-task(zhw)
涉及：kte-ops-platform-core(zx), kte-ops-platform-amazon(zx)
类型：单平台发版（amazon）
时间：中午 12:00-13:30
负责人：zhw
分支：release/20260917
变更：
1. A+ 内容创建失败重试机制
2. Amazon 库存同步适配器优化
DB变更：☐ 无
索引变更：☐ 无
配置变更：☐ 无
影响平台：amazon
影响接口：/amazon/aplus/create
```

**模块提交人获取命令**：

```bash
# 按模块获取提交人列表，格式化为 模块名(提交人1，提交人2)
git log {源分支}..{目标分支} --format="%ae" -- "kte-ops-platform-core/" | sort -u | paste -sd "," -
# 输出: zx,zhw
# 拼接后: kte-ops-platform-core(zx, zhw)
```

### 8. 发版流程

```mermaid
graph TD
    A[各开发分支] --> B[合并到 release 分支]
    B --> C[本地验证受影响模块编译通过]
    C --> D[群内发版通知]
    D --> E{确认反馈}
    E -->|有疑问| F[@对应人确认]
    F --> E
    E -->|无异议| G[提 PR / 合版]
    G --> H[运维发布]
    H --> I{发布后验证}
    I -->|正常| J[完成]
    I -->|异常| K[回滚]
```

## How to Generate

### Step 1: 获取分支对比

```bash
# 查看分支差异概览
git log {源分支}..{目标分支} --oneline
git diff --stat {源分支}..{目标分支}

# 查看变更文件列表
git diff --name-only {源分支}..{目标分支}

# 查看具体变更内容
git diff {源分支}..{目标分支} -- "*.java"

# 获取每个模块的提交人信息（用于第3部分表格）
git log {源分支}..{目标分支} --format="%ae" -- "kte-ops-platform-core/" | sort -u | paste -sd "," -
git log {源分支}..{目标分支} --format="%ae" -- "kte-ops-platform-extra/kte-ops-platform-amazon/" | sort -u | paste -sd "," -
```

### Step 2: 确定变更模块

按以下规则分类变更文件：

```
kte-ops-platform-core/         → 核心层
kte-ops-platform-extra/*/platform-{platform}/ → 平台扩展层
kte-ops-server/{module}/       → 服务层
```

### Step 3: 判定受影响的服务子模块

根据变更的上游模块，列出所有需要连带发布的 kte-ops-server 子模块。

**常用传递依赖规则**（供快速参考）：

| 变更模块 | 必须连带发布的 server 子模块 |
|---|---|
| `kte-ops-platform-amazon` | amazon-api, amazon-task |
| `kte-ops-platform-public` | public-api, public-task, amazon-api, amazon-task |
| `kte-ops-platform-price` | 所有依赖 price 的 server 子模块 |
| `kte-ops-platform-elasticsearch` | 所有依赖 elasticsearch 的 server 子模块 |
| `kte-ops-platform-core` | 所有 server 子模块 |
| `kte-ops-platform-temu` | temu-api, temu-task |
| `kte-ops-platform-ebay` | ebay-api, ebay-task |
| `kte-ops-platform-shein` | shein-api, shein-task |
| `kte-ops-platform-ali` / `aliexpress` | ali-api, ali-task |
| `kte-ops-platform-walmart` | walmart-api, walmart-task |

### Step 3.5: 统计模块提交人

对每个变更模块，统计涉及该模块的提交人：

```bash
# 获取某模块的提交人列表（去重）
git log {源分支}..{目标分支} --format="%ae" -- "kte-ops-platform-core/" | sort -u

# 合并成逗号分隔字符串
git log {源分支}..{目标分支} --format="%ae" -- "kte-ops-platform-core/" | sort -u | paste -sd "," -

# 按提交数降序（主负责人排前）
git log {源分支}..{目标分支} --format="%ae" -- "kte-ops-platform-core/" | sort | uniq -c | sort -rn | awk '{print $2}' | paste -sd "," -
```

**处理规则**：
- 合并同一模块多次提交的作者，按提交数降序排列
- 别名归一：将不同邮箱但属于同一作者的账号手工映射（例：`zx@old.com` 与 `zx@new.com` 均归为 `zx`）
- 邮箱显示优化：仅保留 `@` 前缀作为用户名展示

### Step 4: 生成变更说明

按变更的重要性和影响范围排序：
1. 核心功能变更（调通平台 API、修复阻塞 bug）
2. 新增字段 / 接口
3. 结构性调整（枚举重命名、架构变更）
4. 测试 / 文档类变更

### Step 5: 询问用户确认

生成文档后，必须询问用户以下信息：

1. 发版时间窗口（中午 12:00-13:30 还是晚上 18:15）
2. 负责人姓名（默认取 commit 作者）
3. ES mapping 是否需要运维手动同步
4. 发版顺序是否有特殊要求

### Step 6: 输出最终发版通知

合并确认信息后，输出可直接复制使用的发版通知正文。

## Common Mistakes

1. **遗漏传递依赖**：只列了 source 有 diff 的 server 子模块，遗漏了因上游变更需重建的子模块
2. **变更描述过于简略**：只写"修改了 XX"而不说明影响范围和目的
3. **遗漏索引 / 配置变更**：ES mapping 变更容易被忽略
4. **变更顺序混乱**：未按 4 层架构排序或未按重要性排序
5. **未询问用户关键信息**：直接输出未经确认的发版通知
6. **遗漏提交人信息**：未在变更模块表和功能变更说明中标注提交人，导致发版时无法确认主责任人

## Real-World Example

参见 release/20260914 发版方案：
- 源分支：`release/20260914`
- 目标分支：`master`
- 变更模块：kte-ops-platform-core (2 文件) + kte-ops-platform-amazon (12 文件) + kte-ops-platform-public (25 文件)
- 受影响 server 子模块：amazon-api (有 diff) + amazon-task (传递) + public-api (传递) + public-task (传递)
- 用户确认：中午窗口、负责人 zhw、ES mapping 自动更新、无特殊顺序要求
