# Playwright MCP

## 概述

`@playwright/mcp` 是 Playwright 官方提供的 MCP (Model Context Protocol) 服务器，使 AI 助手能够通过浏览器自动化能力与网页进行交互。支持 Chromium、Firefox 和 WebKit 三大浏览器引擎。

## 部署方式

### 基本配置

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "@playwright/mcp@latest",
        "--caps=network",
        "--browser=chromium",
        "--isolated"
      ]
    }
  }
}
```

### 参数说明

| 参数 | 说明 | 可选值 |
|------|------|--------|
| `--caps` | 启用能力 | `network`, `storage`, `clipboard`, `download` |
| `--browser` | 指定浏览器 | `chromium`（默认）, `firefox`, `webkit` |
| `--isolated` | 隔离模式，每次会话创建独立浏览器上下文 | - |
| `--timeout` | 超时时间（毫秒） | 默认 30000 |
| `--headless` | 无头模式运行 | - |

### 组合示例

```json
{
  "args": [
    "@playwright/mcp@latest",
    "--caps=network,storage,clipboard",
    "--browser=chromium",
    "--isolated",
    "--timeout=60000"
  ]
}
```

## 核心能力

### 1. 网页交互
- 打开网页、导航操作
- 元素点击、悬停、拖拽
- 表单填写、提交
- 页面截图

### 2. 元素定位与操作
- CSS 选择器定位
- XPath 定位
- 文本内容定位
- 可见性/可交互状态检测

### 3. 网络能力
- 捕获 HTTP/HTTPS 请求
- 监听响应数据
- 网络拦截与模拟
- 请求/响应日志

### 4. 存储能力
- LocalStorage 读写
- SessionStorage 读写
- Cookie 管理

## 典型使用场景

### E2E 测试自动化
自动执行用户操作流程，验证功能正确性。

### 网页数据采集
抓取动态渲染的 SPA 内容，绕过 JavaScript 渲染限制。

### 表单自动填写
批量数据录入、测试数据生成。

### 视觉回归测试
页面截图对比，检测 UI 变化。

### 网络请求分析
调试 API 接口，验证数据交互。

## 注意事项

1. **首次使用**：首次运行会提示安装浏览器，按提示操作即可
2. **隔离模式**：`--isolated` 建议保留，避免会话间状态污染
3. **权限提示**：浏览器可能提示权限确认，根据需要授权
4. **性能考虑**：大量操作时注意添加适当延时
5. **安全注意**：自动化操作可能触发网站反爬机制

## 故障排除

| 问题 | 解决方案 |
|------|----------|
| 浏览器未安装 | 运行 `npx playwright install` |
| 权限被拒绝 | 检查系统安全设置，允许自动化操作 |
| 元素定位失败 | 使用开发者工具确认选择器正确 |
| 超时错误 | 增加 `--timeout` 参数值 |
