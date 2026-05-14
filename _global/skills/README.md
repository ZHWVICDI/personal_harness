# 全局通用 Skill

> 适用于所有项目类型的全局 Skill

此目录下存放跨项目类型可复用的 Skill。

当前为空，需要时按以下结构添加：

```
skills/
└── <skill-name>/
    ├── SKILL.md          ← 主入口文件（必需）
    ├── phases/           ← 可选：分阶段说明
    │   ├── plan.md
    │   └── execute.md
    ├── templates/        ← 可选：模板文件
    │   └── output.md
    └── scripts/          ← 可选：脚本文件
        └── run.sh
```

SKILL.md 格式：

```markdown
---
name: "skill-name"
description: "简短描述，说明何时使用此 Skill"
---

# Skill 名称

详细说明...

## 使用方法

1. ...
2. ...

## 注意事项

...
```
