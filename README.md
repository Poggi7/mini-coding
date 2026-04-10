# Mini Coding 🦞

> 基于 Vibe Coding 方法论的 AI 结对编程通用脚手架

一个开箱即用的项目模板，帮助你用结构化的方式与 AI 协作开发。fork 或 clone 后，填充项目上下文即可开始。

## 快速开始

```bash
# 1. Clone 本模板
git clone https://github.com/Poggi7/mini-coding.git my-project
cd my-project

# 2. 编辑项目上下文
#    修改 CLAUDE.md — 填写项目概述、技术栈、架构
#    修改 PLAN.md — 填写当前迭代计划

# 3. 开始 Vibe Coding
#    用 Cursor / Claude Code / Codex 打开项目，AI 会自动读取 CLAUDE.md 作为上下文
```

## 核心原则

| 原则 | 说明 |
|------|------|
| 规划驱动 | 先写文档再写代码，架构定好再动手 |
| 上下文为王 | 垃圾进垃圾出，CLAUDE.md 就是 AI 的"记忆" |
| 小步迭代 | 一次只改一个模块，改完测完再下一个 |
| 文档即代码 | 文档和代码一样重要，不是事后补的 |

## 目录结构

```
.
├── CLAUDE.md              # 📋 项目上下文（AI 的第一入口，必填）
├── PLAN.md                # 📌 当前迭代计划 + 进度
├── ARCHITECTURE.md        # 🏗️ 架构设计文档
├── PROGRESS.md            # 📊 开发进度记录
│
├── prompts/               # 💬 提示词库
│   ├── system/            #   系统级提示词（约束 AI 行为）
│   ├── coding/            #   编程提示词（需求、计划、执行）
│   ├── assistant/         #   辅助提示词
│   └── user/              #   用户自定义提示词
│
├── skills/                # 🧩 技能模块（可复用的 Agent 技能）
│
├── documents/             # 📚 知识库
│   ├── methodology/       #   方法论与原则
│   ├── templates/         #   项目模板
│   └── tutorials/         #   教程与指南
│
├── libs/                  # 🔧 通用库代码
│   └── common/            #   公共模块
│
├── scripts/               # ⚡ 自动化脚本
├── backups/               # 💾 备份脚本
│
└── src/                   # 🚀 项目源代码（实际开发目录）
```

## 工作流程

```
需求 → CLAUDE.md 上下文 → ARCHITECTURE.md 架构 → PLAN.md 计划 → 分步实现 → 测试 → PROGRESS.md 记录
```

### 具体步骤

1. **写需求**：一句话目标 + 非目标，写入 PLAN.md
2. **写架构**：让 AI 根据 CLAUDE.md 生成架构，人审后写入 ARCHITECTURE.md
3. **拆计划**：把架构拆成小任务，写入 PLAN.md
4. **分步执行**：每次只做一个小任务，做完测完再下一个
5. **记录进度**：每完成一个任务，更新 PROGRESS.md
6. **定期回顾**：代码多了就切会话，带上 CLAUDE.md 重新开始

## 工具推荐

| 工具 | 用途 |
|------|------|
| Cursor | AI 编码 IDE（推荐） |
| Claude Code | 终端 AI 编码 |
| Codex CLI | OpenAI 编码 Agent |
| tmux | 终端复用 |

## 许可证

MIT
