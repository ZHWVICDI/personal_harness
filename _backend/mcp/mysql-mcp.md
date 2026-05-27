# MySQL MCP Server

## 概述

`mysql-mcp-server` 是 askdba 团队用 Go 编写的 MySQL Server MCP 实现，于 2025 年 11 月发布首个版本，支持 MySQL 8.0/8.4/9.0+ 和 MariaDB 10.x/11.x。设计为完全只读模式，仅允许 SELECT/SHOW/DESCRIBE/EXPLAIN 操作，确保数据库安全。

## 部署方式

### 基本配置

此 MCP Server 不支持 npx 安装，需要下载二进制文件或使用 Docker。

**二进制方式：**

```json
{
  "mcpServers": {
    "mysql": {
      "command": "mysql-mcp-server",
      "env": {
        "MYSQL_DSN": "user:password@tcp(127.0.0.1:3306)/mydb?parseTime=true",
        "MYSQL_MAX_ROWS": "200",
        "MYSQL_MCP_EXTENDED": "1"
      }
    }
  }
}

成功实例
    "mysql": {
      "command": "mysql-mcp-server",
      "env": {
        "MYSQL_DSN": "mcp:Kte2021at@tcp(192.168.180.12:3306)/?parseTime=true",
        "MYSQL_MAX_ROWS": "200",
        "MYSQL_MCP_EXTENDED": "1"
      }
    }
```

PS:不要带@等符号负责会解析失败

**Docker 方式：**

```json
{
  "mcpServers": {
    "mysql": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-e", "MYSQL_DSN=user:password@tcp(host.docker.internal:3306)/mydb?parseTime=true",
        "-e", "MYSQL_MCP_EXTENDED=1",
        "ghcr.io/askdba/mysql-mcp-server:latest"
      ]
    }
  }
}
```

### Windows 安装步骤

1. 下载 Windows amd64 二进制文件：https://github.com/askdba/mysql-mcp-server/releases
2. 将 `mysql-mcp-server.exe` 放入 PATH 环境变量中的目录（如 `C:\Windows\System32` 或项目目录）
3. 在 `mcp.json` 中配置 `command` 为可执行文件路径

### 参数说明

| 参数 | 环境变量 | 必填 | 默认值 | 说明 |
|------|----------|------|--------|------|
| 连接字符串 | `MYSQL_DSN` | 是 | - | MySQL DSN 格式 |
| 最大行数 | `MYSQL_MAX_ROWS` | 否 | 200 | 单次查询返回的最大行数 |
| 查询超时 | `MYSQL_QUERY_TIMEOUT_SECONDS` | 否 | 30 | 查询超时时间（秒） |
| 连接池大小 | `MYSQL_MAX_OPEN_CONNS` | 否 | 10 | 最大打开连接数 |
| 扩展工具 | `MYSQL_MCP_EXTENDED` | 否 | 0 | 设为 1 启用扩展工具 |
| SSL/TLS | `MYSQL_SSL` | 否 | - | `true`、`false`、`skip-verify`、`preferred` |
| 审计日志 | `MYSQL_MCP_AUDIT_LOG` | 否 | - | 审计日志文件路径 |
| 向量搜索 | `MYSQL_MCP_VECTOR` | 否 | 0 | 设为 1 启用向量工具（MySQL 9.0+） |
| 多数据库 | `MYSQL_ALLOWED_DATABASES` | 否 | 全部 | 逗号分隔的数据库白名单 |

### DSN 连接字符串格式

```json
// 本地 MySQL
"MYSQL_DSN": "root:password@tcp(127.0.0.1:3306)/mydb?parseTime=true"

// 带 SSL
"MYSQL_DSN": "root:password@tcp(127.0.0.1:3306)/mydb?parseTime=true&tls=skip-verify"

// 多数据源（使用数字后缀）
"MYSQL_DSN_1": "user1:pass1@tcp(192.168.1.10:3306)/db1"
"MYSQL_DSN_2": "user2:pass2@tcp(192.168.1.20:3306)/db2"
```

## 支持的功能

| 类别 | 功能 | 说明 |
|------|------|------|
| **数据操作** | list_databases | 列出所有非系统数据库 |
| **数据操作** | list_tables | 列出指定数据库的表 |
| **数据操作** | describe_table | 查看表结构 |
| **数据操作** | run_query | 执行只读 SQL 查询 |
| **数据操作** | explain_query | 查看查询执行计划 |
| **多数据源** | list_connections | 列出所有已配置的连接 |
| **多数据源** | use_connection | 切换数据库连接 |
| **多数据源** | add_connection | 运行时添加新连接（需 EXTENDED=1） |
| **向量搜索** | vector_search | 向量相似性搜索（MySQL 9.0+） |
| **向量搜索** | vector_info | 查看向量列信息（MySQL 9.0+） |
| **扩展工具** | process_list | 查看进程列表 |
| **扩展工具** | kill_query | 终止查询 |
| **扩展工具** | read_audit_log | 读取审计日志 |
| **扩展工具** | slow_query_log | 查看慢查询日志 |
| **健康检查** | ping | 检查数据库连接状态 |
| **健康检查** | server_info | 查看服务器信息 |

## 核心能力详解

### 1. 安全性设计

- **完全只读**：仅允许 SELECT/SHOW/DESCRIBE/EXPLAIN 语句
- **事务只读**：可设置 `transaction_read_only=ON`
- **数据库白名单**：`MYSQL_ALLOWED_DATABASES` 限制可访问的数据库
- **查询限制**：最大行数限制，防止大规模数据泄露

### 2. 多 DSN 支持

支持同时连接多个 MySQL 或 MariaDB 实例，通过 `use_connection` 工具动态切换。

### 3. 向量搜索

支持 MySQL 9.0+ 的向量列相似性搜索，适用于 AI/ML 应用场景。

### 4. 性能与监控

- 可配置的连接池大小和查询超时
- 审计日志记录所有查询操作
- Token 使用量跟踪（`/status` 端点）
- 慢查询日志分析

## 典型使用场景

### 数据库探索与调试
快速查看数据库结构、表关系、数据分布，无需记忆复杂命令。

### SQL 查询辅助
使用自然语言描述查询需求，AI 自动生成并执行安全的只读查询。

### Schema 文档生成
自动分析表结构，生成数据库文档。

### 多数据库管理
同时连接多个 MySQL 实例，统一管理和查询。

### 向量检索
利用 MySQL 9.0+ 的向量功能进行语义搜索。

## 注意事项

1. **安全性**：默认只读模式，但生产环境建议使用专用只读用户
2. **连接字符串**：敏感信息建议使用环境变量或密钥管理服务存储
3. **SSL 配置**：生产环境建议启用 `--ssl=skip-verify` 或配置正式证书
4. **Docker 网络**：Windows 上使用 Docker 时，MySQL 主机应使用 `host.docker.internal`
5. **二进制安装**：需要将 exe 文件所在目录加入 PATH，或使用绝对路径
6. **首次使用**：建议先用 `list_databases` 验证连接是否正常

## 故障排除

| 问题 | 解决方案 |
|------|----------|
| 命令未找到 | 确认 mysql-mcp-server 在 PATH 中，或使用绝对路径 |
| 连接失败 | 检查 DSN 格式、用户名密码、MySQL 服务是否运行 |
| 连接被拒绝 | 检查 MySQL 端口是否正确，防火墙是否开放 |
| SSL 错误 | 尝试设置 `MYSQL_SSL=skip-verify` |
| 查询超时 | 增加 `MYSQL_QUERY_TIMEOUT_SECONDS` 值 |
| 无权限 | 确认 MySQL 用户有正确的 SELECT 权限 |
| Docker 无法连接 | Windows 下使用 `host.docker.internal` 替代 `localhost` |
| 权限不足 | 检查用户角色，确保有 PROCESS 权限（扩展工具） |

## 资源链接

- GitHub 仓库：https://github.com/askdba/mysql-mcp-server
- Releases 下载：https://github.com/askdba/mysql-mcp-server/releases
- Homebrew 安装（macOS/Linux）：`brew install askdba/tap/mysql-mcp-server`
