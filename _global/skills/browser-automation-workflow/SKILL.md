---
name: "browser-automation-workflow"
description: "浏览器自动化工作流。用于网页导航、表单填写、截图、UI 测试等场景。使用前先阅读 cursor-ide-browser MCP 的 INSTRUCTIONS。"
---

# 浏览器自动化工作流

基于 cursor-ide-browser MCP 的浏览器自动化操作规范。

## 核心工作流

```
1. 理解目标 → 2. 页面快照 → 3. 元素定位 → 4. 交互操作 → 5. 结果验证
```

## 操作清单

### 开始前

- 理解用户目标，明确"成功"是什么样子
- 使用 `browser_tabs` 查看已有标签页
- 使用 `browser_snapshot` 获取页面结构

### 执行中

- 使用 `browser_navigate` 直接导航到目标 URL
- 使用 `browser_search` 定位文本，避免盲目滚动
- 使用 `browser_hover` 展开下拉菜单或工具提示
- 使用 `browser_fill` 替换输入框内容，使用 `browser_type` 追加
- 每次可能改变页面的操作后，再次 `browser_snapshot` 验证

### 完成后

- 关键结果截图 `browser_take_screenshot`
- 坐标点击须基于当前截图计算坐标

## Lock / Unlock 机制

```
browser_navigate → browser_lock(lock) → 操作 → browser_lock(unlock)
```

重要：lock 必须在有浏览器标签页后才能调用。

## 等待策略

```
等待 1-3 秒 → snapshot → 检查是否就绪
未就绪 → 再等 1-3 秒 → snapshot → 再检查
4 次后仍不就绪 → 停止，报告观察到的状态
```

不要一次性等待 10 秒。宁可多次短等，也不要盲目等待。

## 失败处理

- **4 次重试后失败** → 停止，记录观察到的页面状态，报告阻塞原因
- **遇到登录、验证码、权限** → 停止，要求人工介入
- **iframe 内容** → 无法访问，报告并跳过

## 参考

完整的 cursor-ide-browser 使用说明见 MCP Server 的 INSTRUCTIONS 文件。
