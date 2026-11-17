# 多 Agent 工具适配说明

两份 skill 的正文都是**工具无关**的：只假设 agent 能读写项目文件、能在回复末尾停下等人。差异只出现在三处——**放在哪、怎么被判为可调用、frontmatter 认不认**。下表按这三处列。

## 一、原生支持 SKILL.md 的工具（推荐，直接整个目录拷过去）

| 工具 | 放置位置 | 触发机制 | 备注 |
|---|---|---|---|
| Claude Code | 个人：`~/.claude/skills/<name>/SKILL.md`<br>项目：`.claude/skills/<name>/SKILL.md` | 按 frontmatter 的 `description` 自动判断是否调用 | `references/` 相对路径可直接读，无需改动 |
| Trae / TraeCode | 个人：`~/.trae-cn/skills/<name>/SKILL.md`（Windows 即 `C:\Users\<你>\.trae-cn\skills\`）<br>项目：`.trae/skills/<name>/` | 同上；也可用 Skill 工具显式点名 | 国际版目录为 `~/.trae/skills/` |
| 其他兼容 Agent Skills 规范的 CLI | `~/.<tool>/skills/<name>/` | 同 Claude Code | 若工具不认 `references/`，把题库内容内联进 SKILL.md |

拷贝方式（两个目录都要在 `<name>/SKILL.md` 这一层，不要多套一层）：

```
<skills 根目录>/
├── teaching-step-by-step/
│   ├── SKILL.md
│   └── references/checkpoint-question-bank.md
└── building-deliverable-documents/
    └── SKILL.md
```

## 二、只有"规则文件"机制的工具（需要转写）

这些工具没有 skill 目录，规则是**常驻注入**的。做法统一：**去掉 YAML frontmatter，正文原样贴进去**，用一级标题隔开两个技能。

| 工具 | 文件位置 | 转写要点 |
|---|---|---|
| Cursor | `.cursor/rules/<name>.mdc`（项目级） | frontmatter 换成 Cursor 的写法：`description` + `globs:` + `alwaysApply: false`；两份各存一个 `.mdc`，第二个用 `@文件名` 引用 |
| GitHub Copilot / VS Code | `.github/copilot-instructions.md` | 两份按 `## 技能一：…` / `## 技能二：…` 顺序拼成一个文件；题库内容放最后作附录 |
| Codex CLI | 项目 `AGENTS.md` 或全局 `~/.codex/AGENTS.md` | 同上拼接；文件会整份进上下文，建议只留 `核心原则 + Quick Reference + Red Flags`，长表格拆到同目录 `docs/` 下用"需要时再读"的方式引用 |
| Gemini CLI | 项目 `GEMINI.md` | 同 Codex；可用 `@./docs/checkpoint-question-bank.md` 做文件引用 |
| Cline | `.clinerules/`（可放多个 .md） | 一个技能一个文件，天然隔离 |
| Windsurf | `.windsurf/rules/<name>.md` | frontmatter 用 `trigger: manual` 或 `trigger: model_decision`，否则常驻会挤占上下文 |
| 任意自建 agent | 直接拼进 system prompt | 常驻型工具只留精简版，别把 20KB 全塞进系统提示 |

## 三、转写时必改的三类描述

| 原文里的写法 | 换成 | 原因 |
|---|---|---|
| `.trae/documents/<标题>.md` | `docs/plans/<标题>.md`（或该工具约定的计划目录） | 路径是 Trae 专有的 |
| 「TraeCode 的 Plan Mode」「Trae 的 Skill 工具」 | 「运行环境自带的计划模式 / 技能机制」 | 点名具体产品别人用不了 |
| 「用 `plain-speak` 技能」 | 「用专门的大白话解释技能（如已装 `plain-speak`）」 | 交叉引用不能当硬依赖 |

另外两处平台差异按需替换：

- **导 PDF**：Windows + Office 用 Word COM；Linux/macOS 或无 Office 用 `soffice --headless --convert-to pdf`。
- **截图**：Playwright `channel="chrome"` 依赖本机装了 Chrome/Edge；无 GUI 的容器环境改用 headless + 固定 viewport，并接受"截图不含窗口边框"。

## 四、装完怎么验

各工具的验证方式一致，**不需要写测试**，问一句话即可：

1. 输入：「带我把这个实验做一遍，别一次给完。」
2. 预期第一反应是**发实验前置问卷 / 问 3~5 个问题**，并且**不写任何代码**。
3. 若它直接开始写代码或一次性倒出全部内容 → 说明规则没被加载，检查路径层级（必须 `<name>/SKILL.md`）与 frontmatter 是否被吃掉。

第二个验证点：输入「根据已有成果生成实验报告」→ 预期先发 12 项报告前置问卷，而不是直接动笔。
