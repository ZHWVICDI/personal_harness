# MCP 配置复用

> 按模块分类的 MCP Server 配置基准，可直接复制到项目的 `settings.json` 并修改路径参数

---

## 模块说明

| 文件 | 用途 |
|------|------|
| `base.json` | 所有项目通用（文件系统、Git、基础协议） |
| `browser.json` | 浏览器自动化相关（playwright、ide-browser） |
| `jarp.json` | Java 反编译相关（jarp-mcp） |

---

## 复用方式

1. 选择需要的模块
2. 合并到项目的 `settings.json` 中
3. 修改路径参数（`D:\IPJ\PJ` 等机器相关路径）

---

## 添加新模块

新增模块时：

1. 在本目录创建 `<module-name>.json`
2. 在本 README 的模块说明表中添加一行
3. 在 `_global/CLAUDE.md` 的索引中同步更新
