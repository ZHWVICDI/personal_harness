# Hook 使用指引

> Cursor Agent 的 Hook 是运行时的拦截器，可用于约束危险操作、注入上下文等

---

## 1. 已注册的 Hook 事件

| 事件 | 时机 | 用途 |
|------|------|------|
| `PreToolUse` | 工具执行前 | 拦截危险命令、检查权限 |
| `PostToolUse` | 工具执行后 | 记录日志、发送通知 |
| `PostToolUseFailure` | 工具失败后 | 告警、分析失败原因 |
| `Notification` | 通知触发时 | 状态同步到外部（如 Tabby） |
| `Stop` | 对话停止时 | 清理会话、记录断点 |
| `UserPromptSubmit` | 用户提交输入时 | 预处理输入、注入上下文 |
| `PermissionRequest` | 请求权限时 | 统一权限管理 |
| `SessionStart` | 会话启动时 | 初始化上下文 |
| `SessionEnd` | 会话结束时 | 保存会话摘要 |

---

## 2. 当前配置

当前已配置 Tabby 状态同步 Hook（`tabby-claude-status-gse`），在以下事件触发：
- PreToolUse、PostToolUse、PostToolUseFailure
- Notification、Stop、UserPromptSubmit
- PermissionRequest、SessionStart、SessionEnd

---

## 3. 添加新 Hook

在 `settings.json` 的 `hooks` 节点下添加：

```json
"PreToolUse": [
  {
    "hooks": [
      {
        "type": "command",
        "command": "node /path/to/your-hook.js"
      }
    ]
  }
]
```

---

## 4. Hook 开发规范

- Hook 必须是**快速执行**的（< 1秒），慢操作会导致卡顿
- 返回非零退出码表示拦截，工具不会执行
- Hook 输出内容会被作为警告显示给用户
- 生产级 Hook 应有日志记录和错误处理
