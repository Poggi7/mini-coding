# 技能模块

存放可复用的 Agent 技能（Skills），类似于 Claude Code 的 SKILL.md 或 Cursor 的 .cursorrules。

## 使用方式

1. 在 `skills/` 下创建技能目录，包含 `SKILL.md`
2. AI 编码工具启动时读取对应的技能文件
3. 技能应该是独立、可组合的模块

## 示例技能

```
skills/
├── java-crud/
│   └── SKILL.md          # Java CRUD 代码生成技能
├── api-doc/
│   └── SKILL.md          # API 文档生成技能
└── test-gen/
    └── SKILL.md          # 测试代码生成技能
```
