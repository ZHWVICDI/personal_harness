# MongoDB MCP Server

## 概述

`mongodb-mcp-server` 是 MongoDB 官方提供的 MCP (Model Context Protocol) 服务器，于 2025 年 9 月正式 GA（Generally Available）。使 AI 助手能够直接与 MongoDB 数据库进行交互，支持数据操作、数据库探索、Atlas 管理等功能，并可根据 schema 自动生成查询代码。

## 部署方式

### 基本配置

```json
{
  "mcpServers": {
    "mongodb": {
      "command": "npx",
      "args": [
        "-y",
        "mongodb-mcp-server",
        "mongodb://<user>:<password>@<host>:27017/?authSource=admin"
      ],
      "env": {
        "MDB_MCP_CONNECTION_STRING": "mongodb://<user>:<password>@<host>:27017/?authSource=admin"
      }
    }
  }
}
```

### 参数说明

| 参数 | 说明 | 可选值 |
|------|------|--------|
| `--connectionString` | MongoDB 连接字符串（已废弃） | 标准 URI 格式 |
| `--readOnly` | 只读模式，限制写入操作（建议） | - |
| `--limit` | 查询结果数量限制 | 默认 100 |
| `--timeout` | 连接超时时间（毫秒） | 默认 30000 |

### 连接字符串格式

```json
// Atlas 云数据库
"--connectionString", "mongodb+srv://<user>:<password>@cluster.mongodb.net/<db>"

// 本地数据库
"--connectionString", "mongodb://localhost:27017/<db>"

// 带认证的本地数据库
"--connectionString", "mongodb://<user>:<password>@localhost:27017/<db>"
```

## 支持的功能

| 类别 | 功能 | 说明 |
|------|------|------|
| **数据操作** | CRUD 操作 | 插入、查询、更新、删除文档 |
| **数据操作** | 聚合管道 | 复杂的文档转换和分析 |
| **数据操作** | 索引管理 | 创建、查看索引信息 |
| **数据库探索** | Schema 分析 | 分析集合结构，解释数据结构 |
| **数据库探索** | 列出资源 | 列出数据库、集合、集群等 |
| **Atlas 管理** | 集群管理 | 列出集群、项目信息 |
| **Atlas 管理** | 用户管理 | 创建和管理数据库用户 |
| **Atlas 管理** | 访问控制 | 管理 IP 白名单/访问列表 |
| **代码生成** | 查询代码生成 | 根据 schema 生成 MongoDB 查询代码 |

## 核心能力详解

### 1. 数据操作（CRUD）

- **创建（Create）**：插入单个或多个文档
- **读取（Read）**：条件查询、投影、排序、分页
- **更新（Update）**：单文档更新、批量更新、原子操作
- **删除（Delete）**：单文档删除、批量删除

### 2. 聚合管道

- `$match`、`$group`、`$project` 等阶段操作
- 数据转换和统计分析
- 多集合关联查询（`$lookup`）

### 3. Schema 分析

- 自动分析集合文档结构
- 识别字段类型和嵌套深度
- 生成可视化数据结构报告

### 4. Atlas 管理

- 查看集群状态和配置
- 管理数据库用户和权限
- 配置网络访问策略

### 5. 智能代码生成

- 根据自然语言描述生成查询
- 支持多种编程语言（JavaScript、Python 等）
- 自动应用最佳实践

## 支持的环境

### IDE 支持

Cursor、Claude Code、Codex、VS Code、GitHub Copilot、Windsurf、Gemini 等主流 AI 编程工具都支持。

### MongoDB 部署支持

| 类型 | 支持情况 |
|------|----------|
| MongoDB Atlas（付费/免费） | ✅ 完全支持 |
| Atlas Local | ✅ 支持 |
| Community Edition | ✅ 支持 |
| Enterprise Advanced | ✅ 支持 |

## 典型使用场景

### 数据库探索与调试
快速查看集合结构、分析数据分布、验证数据完整性。

### 数据查询与导出
使用自然语言查询数据，无需记忆复杂的 MongoDB 语法。

### 代码辅助开发
生成 CRUD 操作代码、聚合管道、索引创建语句。

### Atlas 运维管理
通过对话方式管理集群、用户和访问策略。

### 数据分析与报表
利用聚合管道进行复杂的数据统计和分析。

## 注意事项

1. **安全性**：`--readOnly` 参数建议保留，只读模式限制删除和更新操作
2. **连接字符串**：生产环境建议使用环境变量或密钥管理服务存储，避免明文配置
3. **权限控制**：确保连接用户权限最小化，避免使用 root/admin 账户
4. **超时设置**：大数据量查询时适当调整超时时间
5. **数据备份**：执行写入操作前建议备份数据

## 故障排除

| 问题 | 解决方案 |
|------|----------|
| 连接失败 | 检查连接字符串格式，确保网络可达 |
| 认证失败 | 验证用户名密码，或检查 Atlas 白名单设置 |
| 超时错误 | 增加 `--timeout` 参数值，或优化查询条件 |
| 权限不足 | 检查用户角色权限，确保有必要的数据库权限 |
| 查询无结果 | 确认集合名称和查询条件正确，使用 schema 分析确认数据结构 |

## 资源链接

- GitHub 仓库：https://github.com/mongodb/agent-skills
- 官方文档：https://www.mongodb.com/docs/atlas/atlas-mcp/
