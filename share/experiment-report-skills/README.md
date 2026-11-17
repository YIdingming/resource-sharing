# 实验报告双技能（experiment-report-skills）

## 这是什么

两份写给 AI 编程助手用的 skill，解决"课程实验 + 实验报告"这条链路上最容易翻车的两段：

| 技能 | 管什么 | 一句话 |
|---|---|---|
| `teaching-step-by-step` | 做实验的过程 | 先问需求 → 出计划文档 → 你批准才动手；之后每步「讲原理 → 写代码 → 你亲手验证 → 检查点提问」，答不上来先给定位不直接报答案 |
| `building-deliverable-documents` | 交报告的产出 | 先发 12 项问卷 → 读模板 → 清点真实截图 → 生成 docx → 导出 PDF 做结构与渲染双层校验 |

两者是接力的：教学阶段留下的**进度表、截图目录、踩坑记录**，报告阶段直接取用，不重复问你。

## 适用人群

主要面向**计算机专业在校大学生**：课程实验、课程设计、大作业、毕业设计前期都能用。凡是要边做编程实验边交实验报告的课程都适用，不限专业；示例取自 Java / Web 项目，换技术栈只需替换示例。

## 怎么用

**原生支持 skill 的工具**（Claude Code、Trae 等）：把 `teaching-step-by-step/` 和 `building-deliverable-documents/` 两个目录整个拷进工具的 skills 根目录，保持 `<名字>/SKILL.md` 这一层。

```
~/.claude/skills/            # 或 ~/.trae-cn/skills/、项目内 .claude/skills/
├── teaching-step-by-step/
│   ├── SKILL.md
│   └── references/checkpoint-question-bank.md
└── building-deliverable-documents/
    └── SKILL.md
```

**只有规则文件的工具**（Cursor、Copilot、Codex CLI、Gemini CLI、Cline、Windsurf）：去掉 frontmatter，正文贴进对应的规则文件。各工具的确切路径、转写要点和验证方法见 [ADAPTERS.md](ADAPTERS.md)。

**怎么触发**：不用记命令，正常说话即可——「带我把这个实验做一遍，别一次给完」触发教学技能，「根据已有成果生成实验报告」触发文档技能。

## 前提与限制

- **工具无关**：正文只假设 agent 能读写项目文件、能在回复末尾停下等人。工具名、专有目录（`.trae/`）、特定产品功能都已抽象成通用表述。
- **需要两个可选依赖**：写 docx 用 `python-docx`；导 PDF 在 Windows + Office 下用 Word COM，其他环境用 `soffice --headless --convert-to pdf`。都没有也能用，只是生成环节要换成你手头的方式。
- **截图环节依赖本机浏览器**：Playwright `channel="chrome"` 需要本机装 Chrome/Edge；无 GUI 环境请改为 headless + 固定 viewport。
- **`plain-speak` 是可选交叉引用**：没装不影响，技能正文自带通俗讲解规则。
- 题库 `references/checkpoint-question-bank.md` 里的示例是 Java/Web 项目；换技术栈时替换示例即可，题库结构不用动。

## 文件

```
experiment-report-skills/
├── README.md                          ← 本文件
├── ADAPTERS.md                        ← 各 agent 工具的放置位置与转写规则
├── teaching-step-by-step/
│   ├── SKILL.md
│   └── references/checkpoint-question-bank.md
└── building-deliverable-documents/
    └── SKILL.md
```
