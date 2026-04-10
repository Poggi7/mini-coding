# 系统提示词

用于约束 AI 的行为边界和输出格式。放在项目的 `.clinerules`、`.cursorrules` 或作为会话初始 prompt 使用。

## 使用方式

1. 根据项目需要，选择合适的提示词文件
2. 复制到项目根目录，或合并到 `CLAUDE.md` 中
3. 在 AI 编码工具中引用

## 可用提示词

| 文件 | 用途 |
|------|------|
| `coding-standard.md` | 编码规范约束 |
| `review-checklist.md` | 代码审查清单 |
| `debug-helper.md` | Debug 辅助 |

---

> 💡 提示：你可以在 `prompts/system/` 下添加更多系统提示词。
