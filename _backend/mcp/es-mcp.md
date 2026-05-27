# Elasticsearch MCP Server

## 概述

Elasticsearch MCP Server 提供了 AI 助手与 Elasticsearch/OpenSearch 集群交互的能力。根据不同的 ES 版本和使用场景，有两种主要方案可选。

## 方案对比

| 特性 | Elastic Agent Builder（官方） | cr7258/elasticsearch-mcp-server（社区） |
|------|------------------------------|------------------------------------------|
| 最低 ES 版本 | 9.2.0（预览）/ 9.3+（GA） | 7.x / 8.x / 9.x |
| 安装方式 | npx + mcp-remote | uvx / Docker / 本地 |
| 功能范围 | Agent Builder 工具集 | 索引/文档/集群/别名管理 |
| 适用场景 | ES 9.x + Kibana 集成 | ES 7.x/8.x 独立使用 |

---

## 方案一：Elastic Agent Builder MCP（官方，推荐 ES 9.x）

### 概述

Elastic Agent Builder 是 Elastic 官方提供的 MCP 服务，通过 Kibana 端点暴露 AI 工具集。支持 Claude Desktop、Cursor、VS Code 等主流 MCP 客户端。

- 适用于 Elasticsearch 9.x + Kibana 9.2+ 环境
- Kibana 9.2 预览版，9.3+ 正式可用
- 截至 2026 年 1 月已 GA（正式发布）

### 部署方式

#### 基本配置

```json
{
  "mcpServers": {
    "elastic-agent-builder": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "${KIBANA_URL}/api/agent_builder/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "KIBANA_URL": "https://your-kibana.example.com",
        "AUTH_HEADER": "ApiKey your_api_key_here"
      }
    }
  }
}
```

#### 多 Space 配置

如使用 Kibana 自定义 Space：

```json
{
  "mcpServers": {
    "elastic-agent-builder": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "${KIBANA_URL}/s/{SPACE_NAME}/api/agent_builder/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "KIBANA_URL": "https://your-kibana.example.com",
        "AUTH_HEADER": "ApiKey your_api_key_here"
      }
    }
  }
}
```

### API Key 权限要求

API Key 需要具备以下权限：

| 权限类型 | 权限名称 | 说明 |
|----------|----------|------|
| Kibana 功能 | `feature_agentBuilder.read` | 必需，缺失会导致 403 |
| Kibana 功能 | `feature_actions.read` | 用于 actions 功能 |
| 集群级别 | `monitor_inference` | AI 查询生成所需 |
| 索引级别 | `read`、`view_index_metadata` | 数据访问所需 |

**最佳实践：**
- 开发环境设置 1-7 天过期，生产环境 30-90 天
- 定期轮换 Key
- 生产环境按最小权限原则限制索引范围

### 支持的功能

Agent Builder 提供的能力包括：

- **搜索与查询**：自然语言搜索、数据探索
- **AI 查询生成**：AI 辅助生成 ES 查询语法
- **Actions 集成**：与 Kibana Actions 功能联动
- **索引操作**：通过 Agent Builder 工具管理索引

### 注意事项

1. **版本要求**：此方案最低需要 Elasticsearch 9.2.0，你的 ES 版本是 7.17.13，**不适用**
2. **Kibana 依赖**：需要部署 Kibana 并启用 Agent Builder
3. **网络可达**：MCP 客户端需要能访问 Kibana 端点
4. **API Key 安全**：生产环境建议使用密钥管理服务存储

---

## 方案二：cr7258/elasticsearch-mcp-server（社区，推荐 ES 7.x）

### 概述

`cr7258/elasticsearch-mcp-server` 是目前最活跃的 Elasticsearch MCP 社区实现，Python 编写，支持 Elasticsearch 和 OpenSearch。

- GitHub ⭐ 277，9 位贡献者维护
- 2026 年 2 月刚发布 v2.0.19，持续更新
- 支持 ES 7.x / 8.x / 9.x 和 OpenSearch 1.x / 2.x / 3.x
- **推荐用于 ES 7.17.13**

### 依赖前提

#### 安装 uv / uvx

`uvx` 是 `uv` 工具链的一部分，用于直接运行 Python 包。Windows / macOS / Linux 均支持。

**方式一：pip 安装（推荐）**

```bash
# 标准安装
pip install uv

# 权限不足时，安装到用户目录
pip install --user uv
```

**方式二：pipx 隔离安装**

```bash
pip install pipx && pipx install uv
```

**方式三：Scoop / Chocolatey**

```bash
# Scoop
scoop install uv

# Chocolatey
choco install uv
```

**方式四：PowerShell 管理员模式**

```powershell
irm https://astral.sh/uv/install.ps1 | iex
```

**验证安装成功**

```bash
# 检查版本
uv --version

# 验证 uvx 可用
uvx --help
```

> 如果 `pip install uv` 报权限错误，优先尝试 `pip install --user uv`，而非使用管理员权限。

#### 基本配置（uvx 方式，推荐）

```json
{
  "mcpServers": {
    "elasticsearch-mcp-server": {
      "command": "uvx",
      "args": [
        "elasticsearch-mcp-server-es7"
      ],
      "env": {
        "ELASTICSEARCH_HOSTS": "https://localhost:9200",
        "ELASTICSEARCH_USERNAME": "elastic",
        "ELASTICSEARCH_PASSWORD": "your_password",
        "VERIFY_CERTS": "false",
        "REQUEST_TIMEOUT": "30"
      }
    }
  }
}


成功示例：
    "elasticsearch": {
      "command": "uvx",
      "args": ["--python", "D:\\app\\python\\python.exe", "elasticsearch-mcp-server-es7"],
      "env": {
        "ELASTICSEARCH_HOSTS": "https://192.168.180.17:9200",
        "ELASTICSEARCH_USERNAME": "elastic",
        "ELASTICSEARCH_PASSWORD": "xxx.",
        "VERIFY_CERTS": "false"
      }
    }
```

#### API Key 认证方式

```json
{
  "mcpServers": {
    "elasticsearch-mcp-server": {
      "command": "uvx",
      "args": [
        "elasticsearch-mcp-server-es7"
      ],
      "env": {
        "ELASTICSEARCH_HOSTS": "https://localhost:9200",
        "ELASTICSEARCH_API_KEY": "your_api_key_here",
        "VERIFY_CERTS": "false"
      }
    }
  }
}
```

#### 多节点配置

```json
{
  "mcpServers": {
    "elasticsearch-mcp-server": {
      "command": "uvx",
      "args": [
        "elasticsearch-mcp-server-es7"
      ],
      "env": {
        "ELASTICSEARCH_HOSTS": "https://es-node1:9200,https://es-node2:9200,https://es-node3:9200",
        "ELASTICSEARCH_USERNAME": "elastic",
        "ELASTICSEARCH_PASSWORD": "your_password"
      }
    }
  }
}
```

#### 只读安全配置（推荐生产使用）

```json
{
  "mcpServers": {
    "elasticsearch-mcp-server": {
      "command": "uvx",
      "args": [
        "elasticsearch-mcp-server-es7"
      ],
      "env": {
        "ELASTICSEARCH_HOSTS": "https://localhost:9200",
        "ELASTICSEARCH_USERNAME": "elastic",
        "ELASTICSEARCH_PASSWORD": "your_password",
        "DISABLE_HIGH_RISK_OPERATIONS": "true",
        "VERIFY_CERTS": "false"
      }
    }
  }
}
```

### 参数说明

| 参数 | 环境变量 | 必填 | 默认值 | 说明 |
|------|----------|------|--------|------|
| 连接地址 | `ELASTICSEARCH_HOSTS` | 是 | https://localhost:9200 | 逗号分隔的集群地址 |
| 用户名 | `ELASTICSEARCH_USERNAME` | 否 | - | Basic Auth 用户名 |
| 密码 | `ELASTICSEARCH_PASSWORD` | 否 | - | Basic Auth 密码 |
| API Key | `ELASTICSEARCH_API_KEY` | 否 | - | 推荐使用 API Key 认证 |
| 证书验证 | `VERIFY_CERTS` | 否 | false | 是否验证 SSL 证书 |
| 请求超时 | `REQUEST_TIMEOUT` | 否 | - | 请求超时秒数 |
| 只读模式 | `DISABLE_HIGH_RISK_OPERATIONS` | 否 | false | 禁用所有写入操作 |
| 指定禁用 | `DISABLE_OPERATIONS` | 否 | - | 逗号分隔的禁用操作列表 |
| MCP 认证 | `MCP_API_KEY` | 否 | - | HTTP 传输时的 Bearer Token |

### 支持的功能

| 类别 | 功能 | 说明 |
|------|------|------|
| **通用操作** | general_api_request | 通用 HTTP API 请求，调用任意 ES API |
| **索引操作** | list_indices | 列出所有索引 |
| **索引操作** | get_index | 获取索引信息（mappings、settings、aliases） |
| **索引操作** | create_index | 创建新索引 |
| **索引操作** | delete_index | 删除索引 |
| **索引操作** | create_data_stream | 创建数据流 |
| **索引操作** | get_data_stream | 获取数据流信息 |
| **索引操作** | delete_data_stream | 删除数据流及其 backing indices |
| **文档操作** | search_documents | 搜索文档 |
| **文档操作** | index_document | 创建或更新文档 |
| **文档操作** | get_document | 根据 ID 获取文档 |
| **文档操作** | delete_document | 根据 ID 删除文档 |
| **文档操作** | delete_by_query | 按条件删除文档 |
| **集群操作** | get_cluster_health | 获取集群健康状态 |
| **集群操作** | get_cluster_stats | 获取集群统计概览 |
| **别名操作** | list_aliases | 列出所有别名 |
| **别名操作** | get_alias | 获取指定索引的别名信息 |
| **别名操作** | put_alias | 创建或更新别名 |
| **别名操作** | delete_alias | 删除别名 |
| **分析操作** | analyze_text | 使用指定分析器分析文本 |
| **健康检查** | ping | 检查连接状态 |

### 只读安全配置详解

启用 `DISABLE_HIGH_RISK_OPERATIONS=true` 后，以下写入操作将被完全隐藏：

| 操作类型 | 被禁用的工具 |
|----------|-------------|
| 索引操作 | create_index、delete_index |
| 文档操作 | index_document、delete_document、delete_by_query |
| 数据流操作 | create_data_stream、delete_data_stream |
| 别名操作 | put_alias、delete_alias |
| 通用 API | general_api_request |

也可通过 `DISABLE_OPERATIONS` 指定精确禁用的操作：

```bash
export DISABLE_OPERATIONS="delete_index,delete_document,delete_by_query"
```

### ES 版本与客户端对应

| 命令 | 对应 ES 版本 |
|------|-------------|
| `uvx elasticsearch-mcp-server-es7` | Elasticsearch 7.x |
| `uvx elasticsearch-mcp-server` | Elasticsearch 8.x |
| `uvx elasticsearch-mcp-server-es9` | Elasticsearch 9.x |
| `uvx opensearch-mcp-server` | OpenSearch 1.x / 2.x / 3.x |

### 其他部署方式

#### Docker 部署

```bash
docker run -d \
  -e ELASTICSEARCH_HOSTS="https://localhost:9200" \
  -e ELASTICSEARCH_USERNAME="elastic" \
  -e ELASTICSEARCH_PASSWORD="your_password" \
  -e DISABLE_HIGH_RISK_OPERATIONS="true" \
  ghcr.io/cr7258/elasticsearch-mcp-server:latest
```

#### SSE 传输模式

```bash
export ELASTICSEARCH_HOSTS="https://localhost:9200"
export ELASTICSEARCH_USERNAME="elastic"
export ELASTICSEARCH_PASSWORD="your_password"

uvx elasticsearch-mcp-server-es7 --transport sse --host 0.0.0.0 --port 8000 --path /sse
```

#### Streamable HTTP 传输模式

```bash
export ELASTICSEARCH_HOSTS="https://localhost:9200"
export ELASTICSEARCH_API_KEY="your_api_key"
export MCP_API_KEY="your_mcp_auth_key"

uvx elasticsearch-mcp-server-es7 --transport streamable-http --host 0.0.0.0 --port 8000 --path /mcp
```

## 典型使用场景

### 索引探索与调试
快速查看索引列表、分析索引结构（mappings、settings）、检查集群健康状态。

### 数据搜索与导出
使用自然语言描述搜索需求，AI 自动生成 ES 查询语法并执行。

### 文档管理
创建、更新、删除文档，批量操作，按条件清理数据。

### 集群监控
查看集群健康状态、节点统计、索引分布等信息。

### 别名管理
零停机切换索引，通过别名进行蓝绿部署。

### 安全审计
利用只读模式限制写入操作，作为 ES 数据的只读查询接口。

## 注意事项

1. **版本匹配**：ES 7.17.13 请务必使用 `elasticsearch-mcp-server-es7` 变体
2. **认证方式**：推荐使用 API Key 认证，避免明文密码
3. **只读模式**：生产环境建议启用 `DISABLE_HIGH_RISK_OPERATIONS=true`
4. **证书验证**：测试环境可设 `VERIFY_CERTS=false`，生产环境建议启用
5. **网络可达**：确保 MCP 客户端能访问 ES 集群端口（默认 9200）
6. **用户权限**：连接用户建议使用只读角色，避免使用 `elastic` 超级用户
7. **HTTP 传输认证**：使用 SSE/Streamable HTTP 传输时，建议设置 `MCP_API_KEY`

## 故障排除

| 问题 | 解决方案 |
|------|----------|
| 连接失败 | 检查 `ELASTICSEARCH_HOSTS` 地址和端口，确认 ES 服务运行中 |
| 认证失败 | 验证用户名密码，或检查 API Key 是否有效 |
| SSL 证书错误 | 设置 `VERIFY_CERTS=false`（测试环境）或正确配置 CA 证书 |
| 权限不足 | 检查 ES 用户角色，确保有必要的索引读取权限 |
| uvx 命令未找到 | 安装 uv：`pip install uv`，或使用 Docker 方式 |
| 403 Forbidden | 检查 API Key 权限，确认有 `read` 和 `view_index_metadata` |
| Cursor 连接超时（stdio 模式） | Cursor 报 `MCP error -32001: Request timed out`，但服务日志显示启动成功。这是 uvx 冷启动 Python 进程较慢，Cursor 默认超时过短所致。在 `.cursor/settings.json` 中添加全局配置 `"mcp.serverTimeout": 60000`（毫秒），然后重启 Cursor 使其生效。该值为全局配置，影响所有 MCP 服务器，但对 Node.js 等快速启动的服务无副作用。 |

## 资源链接

| 资源 | 链接 |
|------|------|
| GitHub（社区方案） | https://github.com/cr7258/elasticsearch-mcp-server |
| Docker 镜像 | ghcr.io/cr7258/elasticsearch-mcp-server |
| Helm Chart | oci://ghcr.io/cr7258/charts/elasticsearch-mcp-server |
| Elastic Agent Builder 文档 | https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/mcp-server |
| ES API Key 文档 | https://www.elastic.co/docs/deploy-manage/api-keys/elasticsearch-api-keys |
